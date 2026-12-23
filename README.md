# RAYMARK: характеристики и стартовые режимы лазерной сварки SLS Fiber

> **Версия v0.1.0.** Правообладатель — ООО «РЕЙМАРК ФОТОНИКС», лицензия — CC BY 4.0.

Машиночитаемый справочник по оборудованию RAYMARK SLS: технические характеристики исполнений и стартовые режимы сварки SLS Fiber, собранные со страниц raymark.ru. Одна строка CSV — одна комбинация исполнения, материала и толщины с единицами измерения и ссылкой на источник.

Данные не заменяют карточку и пробный шов на своём металле. В первой версии есть только **стартовые режимы из руководства**, а не подтверждённые результаты испытаний.

## Что в репозитории

- `data/models.json` — 10 конфигураций: процесс, мощность, излучатель, охлаждение, питание, комплектация, назначение, гарантия, ссылка и дата проверки.
- `data/selection.csv` — 41 строка `manual_starting_mode` для SLS Fiber 1500, 2000 и 3000. У всех строк пустой `result`: подтверждённого испытанием результата в источнике нет.
- `docs/selection.md` — словарь обоих файлов, пример подбора, ограничения и FAQ.
- `LICENSE.md` — условия CC BY 4.0 и пример указания авторства.

## Оборудование

| Исполнение | Процесс | Мощность | Излучатель | Охлаждение |
|---|---|---|---|---|
| [SLS Fiber 1500](https://raymark.ru/apparat-ruchnoj-lazernoj-svarki-raymark-sls-fiber?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-fiber-1500) | лазерная сварка | 1500 Вт | BWT, Raycus, Maxphotonics или JPT | водяное |
| [SLS Fiber 2000](https://raymark.ru/apparat-ruchnoj-lazernoj-svarki-raymark-sls-fiber?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-fiber-2000) | лазерная сварка | 2000 Вт | BWT, Raycus, Maxphotonics или JPT | водяное |
| [SLS Fiber 3000](https://raymark.ru/apparat-ruchnoj-lazernoj-svarki-raymark-sls-fiber?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-fiber-3000) | лазерная сварка | 3000 Вт | BWT, Raycus, Maxphotonics или JPT | водяное |
| [SLS Fiber 6 кВт](https://raymark.ru/stanok-ruchnoj-lazernoj-svarki-raymark-sls-fiber-6-kvt?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-fiber-6000) | лазерная сварка | 6000 Вт | BWT, Raycus, Maxphotonics или JPT | водяное |
| [SLS Fiber Z](https://raymark.ru/stanok-avtomaticheskoj-lazernoj-svarki-raymark-sls-fiber-z?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-fiber-z) | лазерная сварка | 1000–3000 Вт | иттербиевый волоконный | водяное |
| [SLS-Z 200](https://raymark.ru/stanok-lazernoy-svarki-metalla-raymark-sls-z?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-z-200) | лазерная сварка | 200 Вт | YAG | водяное |
| [SLS-Z 400](https://raymark.ru/stanok-lazernoy-svarki-metalla-raymark-sls-z?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-z-400) | лазерная сварка | 400 Вт | YAG | водяное |
| [SLS-Z 600](https://raymark.ru/stanok-lazernoy-svarki-metalla-raymark-sls-z-600?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-z-600) | лазерная сварка и лазерная пайка | 600 Вт | YAG | водяное |
| [SLS-Pro](https://raymark.ru/ustanovka-lazernoj-svarki-metalla-raymark-sls-pro?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-pro) | лазерная сварка | 50–200 Вт | YAG | водяное |
| [SLS-Standart](https://raymark.ru/apparat-lazernoj-pajki-raymark-sls-standart?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_sls-standart-200) | лазерная пайка | 200 Вт | YAG | водяное |

SLS-Standart — лазерная пайка, а не сварка: в `selection.csv` он не входит. У SLS-Z 600 тоже есть функция лазерной пайки (подтверждено RAYMARK 16.12.2026; карточка сайта называет его станком лазерной сварки). Полные характеристики и поле `source_section` — в `data/models.json`.

[Посмотреть аппараты лазерной сварки на сайте RAYMARK](https://raymark.ru/moskva/apparaty-lazernoj-svarki?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_catalog_top)

## Как открыть

```python
import csv, json

with open("data/models.json", encoding="utf-8") as f:
    models = json.load(f)

with open("data/selection.csv", encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))

row = next(r for r in rows if r["record_id"] == "sls-fiber-1500--stainless-carbon--1mm")
print(row["set_power_min_w"], row["speed_min_mm_s"], row["gas"])
# 450 14 азот или аргон
```

CSV — UTF-8, разделитель — запятая, десятичная точка. Пустое значение — «нет подтверждённых данных», не ноль. Диапазоны записаны парой `*_min_*` и `*_max_*`; среднее не считается. `null` в JSON — значение не указано на карточке; причина — в `notes` конфигурации и `docs/selection.md`.

## Как подобрать

1. Найдите нужное исполнение в таблице выше и возьмите его `configuration_id` (например, `sls-fiber-1500`).
2. В `data/selection.csv` отфильтруйте строки по `configuration_id`, `material` и `thickness_mm`.
3. Прочитайте `set_power_*`, `speed_*`, `wire_diameter_mm`, `wire_feed_*`, `gas`, `gas_flow_l_min`, `oscillation_width_*`.
4. Проверьте `evidence_type` и `result`. Сейчас везде `manual_starting_mode` и пустой `result` — это стартовый режим, его проверяют на образце.

Пример: `sls-fiber-1500--stainless-carbon--2mm` — нержавеющая и углеродистая сталь 2 мм, 1500 Вт: мощность настройки 900 Вт, колебания 2,6 мм, проволока 1,0 мм, подача и скорость 12–14 мм/с, азот или аргон, 20 л/мин. Подробно — в `docs/selection.md`.

## Ограничения

- Цены, наличие, сроки поставки, отзывы и клиентские данные в набор не входят. Актуальные цена и наличие — на карточке модели и в сводной таблице хаба: https://raymark.ru/moskva/apparaty-lazernoj-svarki?utm_source=github&utm_medium=referral&utm_campaign=sls_data&utm_content=readme_catalog_details.
- Режимы SLS Fiber 1500/2000/3000 нельзя переносить на другую мощность без подтверждения. Для SLS Fiber 6 кВт, SLS Fiber Z, SLS-Z, SLS-Pro, SLS-Standart таблиц режимов на карточках нет; выдумывать или интерполировать их нельзя.
- `thickness_mm` — толщина материала, не глубина провара. `weld_depth_max_mm` в `models.json` — отдельное значение из характеристик.
- В источнике есть расхождение по частоте импульсов SLS Fiber: 5000 Гц в таблице характеристик и 2000 Гц в тексте под таблицей режимов. До ответа инженера не считайте одно значение окончательным.
- В таблице режимов на странице есть колонка 1000 Вт; отдельного исполнения 1000 Вт в характеристиках нет — в v0.1.0 не включено.

## Источники и дата

Все значения взяты со страниц raymark.ru, указанных в `source_url` каждой конфигурации и строки. Дата проверки — `2026-12-15`. Плановая сверка — раз в месяц; сомнительную строку убираем из текущей версии, а не исправляем догадкой.

## Ошибки и лицензия

Об ошибке можно сообщить в Issues этого репозитория. Лицензия — CC BY 4.0, правообладатель — ООО «РЕЙМАРК ФОТОНИКС»; условия и пример атрибуции — в `LICENSE.md`. Товарные знаки RAYMARK, названия BWT, Raycus, Maxphotonics, JPT, Raytools и логотипы в лицензию не входят.
