# Индекс цен и скидок на новостройки России / Russia New-Build Housing Price Index

[![Source](https://img.shields.io/badge/source-radar--novostroek.ru-2563eb)](https://www.radar-novostroek.ru)
[![Snapshot](https://img.shields.io/badge/snapshot-2026--12--31-10b981)](https://www.radar-novostroek.ru/analytics/price-dynamics)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Открытый агрегированный датасет первичного рынка жилой недвижимости России от сервиса ежедневного мониторинга **[«Радар новостроек»](https://www.radar-novostroek.ru)**.

Данные собраны напрямую с официальных витрин застройщиков (без дубликатов агрегаторов и объявлений посредников) и обновляются в открытом репозитории регулярными срезами.

> **Актуальный срез (2026-12-31):** **100** застройщиков · **1 148** ЖК · **253 250** активных квартир в продаже · средневзвешенная цена **317 580 ₽/м²** · доля квартир со скидкой **29,7%**.

---

## Состав датасета

| Файл | Описание | Записей |
|---|---|---:|
| [`data/cities_summary.csv`](data/cities_summary.csv) / [`.json`](data/cities_summary.json) | Сводка по 37 городам и регионам РФ: активные лоты, средняя цена м², динамика за 30 дней, доля и размер скидок | 37 |
| [`data/developers_summary.csv`](data/developers_summary.csv) / [`.json`](data/developers_summary.json) | Сводка по застройщикам РФ: количество ЖК и квартир, средняя цена м², динамика за 7 и 30 дней, скидки | 100 |
| [`data/monthly_market_index.csv`](data/monthly_market_index.csv) | Помесячный индекс цен м² по России (общий, студии, 1-, 2-, 3-комнатные) и средняя скидка | 9 |
| [`data/monthly_regions_index.csv`](data/monthly_regions_index.csv) | Помесячный индекс средней цены м² и скидок в разрезе регионов (`region_slug`) | 245 |
| [`datapackage.json`](datapackage.json) | Машиночитаемое описание схемы данных (Frictionless Data Package) | — |

---

## Топ-15 городов и регионов РФ по объёму витрины (2026-12-31)

| Город / регион | Застройщиков | ЖК | Квартир в продаже | Средняя цена м² | Динамика 30 дн. | Доля со скидкой |
|---|---:|---:|---:|---:|---:|---:|
| [Москва](https://www.radar-novostroek.ru/novostrojki/moskva) | 60 | 295 | 46 031 | 684 606 ₽ | +0,8% | 52,9% |
| [Санкт-Петербург](https://www.radar-novostroek.ru/novostrojki/spb) | 17 | 146 | 24 494 | 407 255 ₽ | +1,5% | 39,4% |
| [Московская область](https://www.radar-novostroek.ru/novostrojki/moskovskaya-oblast) | 25 | 105 | 23 746 | 265 453 ₽ | +2,1% | 40,6% |
| [Краснодар](https://www.radar-novostroek.ru/novostrojki/krasnodar) | 7 | 29 | 21 656 | 188 175 ₽ | +0,6% | 2,3% |
| [Ростов-на-Дону](https://www.radar-novostroek.ru/novostrojki/rostov-na-donu) | 4 | 6 | 14 804 | 129 895 ₽ | -1,5% | 0,7% |
| [Екатеринбург](https://www.radar-novostroek.ru/novostrojki/ekaterinburg) | 17 | 87 | 14 056 | 187 240 ₽ | +0,6% | 47,9% |
| [Ленинградская область](https://www.radar-novostroek.ru/novostrojki/leningradskaya-oblast) | 15 | 30 | 10 181 | 206 621 ₽ | -0,4% | 24,2% |
| [Тюмень](https://www.radar-novostroek.ru/novostrojki/tyumen) | 6 | 30 | 9 317 | 171 910 ₽ | -1,4% | 73,1% |
| [Рязань](https://www.radar-novostroek.ru/novostrojki/ryazan) | 3 | 30 | 6 234 | 137 752 ₽ | 0,0% | 30,5% |
| [Тула](https://www.radar-novostroek.ru/novostrojki/tula) | 4 | 31 | 5 573 | 166 517 ₽ | -0,8% | 35,0% |
| [Ижевск](https://www.radar-novostroek.ru/novostrojki/izhevsk) | 3 | 20 | 5 451 | 143 272 ₽ | +0,4% | 6,8% |
| [Самара](https://www.radar-novostroek.ru/novostrojki/samara) | 2 | 14 | 4 569 | 158 674 ₽ | 0,0% | 0,0% |
| [Казань](https://www.radar-novostroek.ru/novostrojki/kazan) | 7 | 30 | 4 281 | 254 451 ₽ | -2,8% | 17,7% |
| [Мытищи](https://www.radar-novostroek.ru/novostrojki/mytishchi) | 5 | 8 | 3 923 | 267 294 ₽ | +0,7% | 12,7% |
| [Пермь](https://www.radar-novostroek.ru/novostrojki/perm) | 6 | 15 | 3 814 | 187 630 ₽ | +0,3% | 7,1% |

Полная таблица по всем 37 городам — в [`data/cities_summary.csv`](data/cities_summary.csv) и в живом ежедневном режиме на [странице динамики цен](https://www.radar-novostroek.ru/analytics/price-dynamics).

---

## Помесячный индекс цен м² по России

| Месяц | Активных лотов | Все квартиры | Студии | 1-комн. | 2-комн. | 3-комн. | Ср. скидка |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-04 | 69 984 | 286 403 ₽ | 303 599 ₽ | 282 901 ₽ | 273 109 ₽ | 304 587 ₽ | — |
| 2026-05 | 118 650 | 288 774 ₽ | 306 386 ₽ | 284 064 ₽ | 274 758 ₽ | 307 487 ₽ | — |
| 2026-06 | 134 058 | 291 823 ₽ | 308 230 ₽ | 286 042 ₽ | 277 319 ₽ | 311 342 ₽ | — |
| 2026-07 | 131 689 | 293 053 ₽ | 308 779 ₽ | 287 649 ₽ | 278 832 ₽ | 312 935 ₽ | 14,5% |
| 2026-08 | 155 574 | 294 215 ₽ | 311 522 ₽ | 288 971 ₽ | 279 607 ₽ | 312 365 ₽ | 14,5% |
| 2026-09 | 169 606 | 296 808 ₽ | 315 434 ₽ | 291 333 ₽ | 281 547 ₽ | 314 451 ₽ | 14,4% |
| 2026-10 | 163 968 | 300 514 ₽ | 322 125 ₽ | 296 502 ₽ | 284 838 ₽ | 317 491 ₽ | 13,9% |
| 2026-11 | 168 998 | 300 837 ₽ | 322 331 ₽ | 296 339 ₽ | 285 756 ₽ | 317 854 ₽ | 15,4% |
| 2026-12 | 187 783 | 300 842 ₽ | 322 746 ₽ | 296 197 ₽ | 285 044 ₽ | 318 126 ₽ | 14,6% |

---

## Методология

- **Источник:** ежедневный автоматический мониторинг официальных сайтов застройщиков.
- **Средняя цена м²:** средневзвешенная по активным квартирам в продаже, без учёта снятых и проданных лотов.
- **Динамика за 7 и 30 дней:** изменение цены по сопоставимым квартирам, присутствовавшим в продаже на начало и конец периода (исключает искажение от выхода новых очередей или вымывания дешёвых лотов).
- **Скидки:** фиксируются базовая и акционная цены каждого лота. Подробная проверка честности скидок (отделение реальных снижений от предварительного роста базовой цены) — в разделе [«Скидки на новостройки»](https://www.radar-novostroek.ru/skidki).
- Полное описание расчётов: [radar-novostroek.ru/methodology](https://www.radar-novostroek.ru/methodology).

---

## Полезные ссылки и полный доступ

- **Динамика цен по рынку и регионам (обновляется ежедневно):** https://www.radar-novostroek.ru/analytics/price-dynamics
- **Проверка честности скидок застройщиков:** https://www.radar-novostroek.ru/skidki
- **Прайс-листы и каталоги застройщиков:** https://www.radar-novostroek.ru/pricelist
- **Проверка истории цены конкретной квартиры по ссылке:** https://www.radar-novostroek.ru/check
- **B2B REST API и ежедневные выгрузки по каждому лоту:** https://www.radar-novostroek.ru/b2b (примеры кода — в [`radar-novostroek/b2b-api-examples`](https://github.com/radar-novostroek/b2b-api-examples))
- **Telegram-бот уведомлений:** [@radar_kvartir_bot](https://t.me/radar_kvartir_bot) · **Канал:** [@radar_novostroek](https://t.me/radar_novostroek)

---

## English Summary

**Russia New-Build Housing Price Index** is an open, aggregated primary real estate dataset published by **[Radar Novostroek](https://www.radar-novostroek.ru)** (daily monitoring of official developer storefronts across Russia).

- **Coverage (2026-12-31):** 100 developers, 1 148 residential complexes, 253 250 active apartment listings across 37 Russian cities/regions.
- **Files:** city-level averages (`cities_summary.csv/json`), developer-level aggregates (`developers_summary.csv/json`), and monthly price-per-sqm time series (`monthly_market_index.csv`, `monthly_regions_index.csv`).
- **Scope:** aggregated market indicators only (no personal data, no individual listing scrapes). For unit-level historical feeds and REST API access, see [radar-novostroek.ru/b2b](https://www.radar-novostroek.ru/b2b).

---

## Лицензия и цитирование

Данные распространяются по лицензии **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**.
Вы можете свободно использовать датасет в исследованиях, журналистике, BI-дашбордах и ML-моделях с обязательным указанием источника:

> Источник: сервис мониторинга цен «Радар новостроек» (https://www.radar-novostroek.ru)
