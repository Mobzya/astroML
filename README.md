# AstroML

**Как пропуски в наблюдениях и неверная модель шума влияют на распознавание гравитационного микролинзирования?**

Исследовательский проект для секции «Системы обработки информации» (ИУ5) конкурса «Шаг в будущее». Сравниваем модели фотометрических кривых на **синтетических данных**. Измеряем, как меняются ложные тревоги и пропуски событий при неполном покрытии и коррелированном шуме.

[Рукопись](defense/manuscript.md) · [Научный отчёт](reports/research_handoff.md) · [Воспроизведение COV05](reports/covariance05/REPRODUCE.md) · [Статус исследований](research/STATUS.md)

## Главное в цифрах

| Эксперимент | Что проверяли | Что получилось |
|:--|:--|:--|
| [R2](reports/reconstruction_02.md) | Удаляем одинаковую долю точек случайно или около пика | AUC **0,9680 → 0,5757** при переходе от случайных пропусков к пропускам у пика |
| [COV05](reports/experiment_05.md) | Оцениваем ковариацию шума по наблюдениям | Ложных тревог меньше, но полнота **77,22% → 0,28%**. Совместный критерий пользы не выполнен |
| [COV06](research/cov06/RESUME.md) | Проверяем исправленный оптимизатор на новой выборке | Калибровка проверена; из 360 оценочных источников восстановлены 195. Итоговый результат пока не получен |

> [!NOTE]
> Это результаты конкретной симуляции, а не оценка качества на реальных кривых телескопных обзоров. Совпадение с моделью PSPL не доказывает наличие чёрной дыры.

## Быстрый старт

Python 3.12 · Linux/macOS. Короткий пример запускается на CPU:

```bash
git clone https://github.com/Mobzya/astroML.git
cd astroML
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-lock.txt
python -m pip install -e . --no-deps
python scripts/smoke.py --output artifacts/my-smoke
python scripts/verify_smoke.py artifacts/my-smoke
```

Этот запуск проверяет, что пайплайн работает. Для проверки научных результатов используй команды ниже.

## Как получены результаты

**R2: место пропуска важно.** При SNR 15 на 360 новых matched source pairs:

| Покрытие | Точек | AUC | FPR при одном frozen threshold | Recall |
|---|---:|---:|---:|---:|
| Полное | 96 | .9949 | 4.17% | 97.78% |
| Случайно удалены 40% | 58 | .9680 | 13.89% | 92.78% |
| Удалены40% около пика | 58 | .5757 | 1.94% | 10.00% |

Разность AUC peak−random = **−0,3923 [−0,4178; −0,3687]**, 95% paired source-bootstrap CI. Низкий FPR при потере пика сопровождается пропуском 90% положительных примеров. Это результат конкретного метода/генератора, не невозможность любого распознавания. [Отчёт](reports/reconstruction_02.md), [данные/hashes](reports/reconstruction02/artifacts.json).

![R2](reports/figures/reconstruction02_metrics.png)

**COV05: practical covariance-прототип не помог.** Новый опыт:240 источников для калибровки, 360 для оценки, 3 случайных сида; основной scenario — OU noise + заниженная sigma, complete, Gaussian negatives.

| Метод | FP/360; FPR | TP/360; recall | Coverage |
|---|---|---|---:|
| Reported diagonal | 23;6.39% | 278;77.22% | 100% |
| True covariance, **oracle** | 26;7.22% | 299;83.06% | 100% |
| Estimated covariance | 3;.83% | 1;.28% | 100% |

ΔFPR = −5,56 п. п. [−9.72;−2.78], Δrecall = −76,94 п. п. [−83.89;−70.56]; 95% bootstrap учитывает calibration и evaluation. **Совместный критерий пользы не выполнен.** Найдены converged local failures: у estimated correct Gaussian фитов 159 из 360 NLL хуже допустимой oracle-точки. Это ограничение реализации с тремя стартовыми точками; вывода о бесполезности всех GP нет.

[Полный отчёт/все scenarios](reports/experiment_05.md), [метрики/CI/все draws](reports/covariance05/evaluation_summary.json), [raw shards/SHA256](reports/covariance05/artifacts.json), [проверка 87 480 фитов](reports/checks/cov05_evaluation_verifier.json).

![COV05](reports/figures/covariance05_metrics.png)

## Что делает код

PSPL:

$$u(t)=\sqrt{u_0^2+((t-t_0)/t_E)^2},\quad A(u)=\frac{u^2+2}{u\sqrt{u^2+4}},\quad F(t)=F_sA(u(t))+F_b.$$

Сравниваются constant/PSPL/Gaussian means. В COV05 профилируются неотрицательные линейные коэффициенты и используется полный Gaussian likelihood с logdet. Практический вход — только `Observations(t, flux, sigma)`; generator truth хранится отдельно. Oracle получает true covariance только в явно выделенной ветви. BIC-score не вероятность класса; PSPL не доказывает чёрную дыру.

Классы, маски и noise variants одной latent source зависимы. Разбиение сделано до views; bootstrap идёт по sources. Policies и scientific fingerprints отправлены в GitHub до evaluation. Данные, все fits/starts/failures и проверяемые отрицательные результаты сохранены. [Информационный аудит](research/covariance_information_audit.md), [математика](research/covariance_math.md), [freeze audit](reports/checks/cov05_freeze_audit.json).

## Воспроизвести результаты

После установки зависимостей из быстрого старта:

```bash
python -m pytest -q
python -m ruff check src scripts tests
```

40 модульных тестов, включая независимую физическую сверку с MulensModel и новые COV06 numerical safeguards; CI проверяет код и numerical smoke. Научные verifier отдельно пересчитывают сохранённые результаты: 6 480 строк R2 и 87 480 строк COV05. Ошибка full-NLL пересчёта COV05 не более 6.37×10⁻¹²; это проверка вычислений, не global optimization или survey validity.

```bash
python scripts/restore_covariance05.py --phase evaluation --output artifacts/cov05-verify
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python scripts/verify_covariance05.py artifacts/cov05-verify --policy reports/covariance05/frozen_policy.json --summary reports/covariance05/evaluation_summary.json
```

**[Подробное восстановление, версии, повтор и resume](reports/covariance05/REPRODUCE.md).** ZIP shards лежат в Git; Releases asset upload вернул401. Проверено полное восстановление 360 источников и 90 файлов данных. Не нужны оставшийся `/workspace`, платные ресурсы или загрузка астрономического обзора. Старые evaluation закрыты для настройки новых методов.

Для короткой учебной иллюстрации, не benchmark: `python scripts/smoke.py --output artifacts/my-smoke`, затем `python scripts/verify_smoke.py artifacts/my-smoke`.

## Литература и границы

Прочитаны конкретные физические/likelihood/GP/ML разделы; [матрица с реальным охватом](research/literature_matrix.csv), [физика](research/reading_notes/L01_L02_physics.md), [GP](research/reading_notes/L03_L04_likelihood.md), [MicroLIA/Microlensify](research/prior_art_comparison.md). Чужие модели не переобучались; превосходство над SOTA и глобальная алгоритмическая новизна не заявлены.

Один nominal SNR, упрощённые априорные распределения и отрицательные примеры, 3 случайных сида, finite optimizer и heuristic BIC. Correlation/scale interventions не разделены полной ablation. Реальные survey performance, prevalence, parameter accuracy, все виды линзирования, RF/CNN и CV не проверены. Внешний pilot или новый optimizer требуют нового протокола и независимых данных.

[Исторические этапы 2–4](archive/handoff-2026-11-01/) остаются **REPORTED_ONLY**, старый Stage5 — **UNVERIFIED**: прежние исходники/raw не переданы. Новые R2/COV05 не подменяют старые результаты. [Аудит восстановления](reports/recovery_audit.md).

## Материалы проекта

- [Состояние и измерения COV06](research/STATUS.md) · [частичный отчёт](reports/week_2026-11-03_09_handoff.md) · [восстановление прогона](research/cov06/RESUME.md).
- [Аудит данных OGLE/ZTF](research/external_data_card.md): изучена документация, внешний классификационный эксперимент не запускался.
- [План исследования](research/research_plan.md) · [личный вклад и использование ИИ](research/contributions.md) · [материалы для защиты](defense/section_and_rules.md). Сведения о регистрации и сроках в материалах нужно сверять отдельно.

Лицензия на код пока не указана; у сторонних источников свои условия использования.
