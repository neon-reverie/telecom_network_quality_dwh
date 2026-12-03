# Telecom Network Quality DWH & KPI Methodology (RAN + Transport)

Прототип аналитического хранилища данных (DWH), пайплайна контроля качества данных (Data Quality) и методики расчета сетевых KPI для мультистандартной мобильной сети (2G/3G/4G) с учетом транспортной сети передачи данных (СПД / Backhaul) и шаринга инфраструктуры (MOCN).

> **Цель проекта:** продемонстрировать полный цикл работы Data Analyst / Data Engineer в телекоме — от проектирования модели данных и очистки сырых PM-счетчиков до документирования методик расчета KPI, выявления аномалий и автоматической диагностики первопричин деградации (Root Cause Analysis).


📊 **[Открыть управленческую презентацию с результатами и графиками (PDF)](docs/telecom_nqi_executive_dashboard.pdf)**

---

## Архитектура решения и поток данных (Data Lineage)

Пайплайн построен по классической многослойной архитектуре DWH на базе **Python (Pandas, NumPy)** и аналитической колоночной СУБД **DuckDB**:

```mermaid
%%{init: {'theme': 'base', 'themeCSS': 'svg { background-color: #ffffff; border-radius: 8px; padding: 12px; }', 'themeVariables': { 'primaryColor': '#e6f0ff', 'primaryTextColor': '#172B4D', 'primaryBorderColor': '#0052CC', 'lineColor': '#5e6c84', 'secondaryColor': '#f4f5f7', 'tertiaryColor': '#ffffff'}}}%%
graph LR
    A[OSS / PM Counters<br>RAN & Transport] -->|01_synth_data_gen| B[(Raw Parquet<br>Staging Layer)]
    B -->|02_dq_and_etl<br>DQ Checks & Deduplication| C[(ODS Layer<br>ods_ran_clean)]
    D[dim_sites & dim_maintenance] --> C
    C -->|03_kpi_and_rca_mart<br>Busy Hour, NQI, RCA| E[(Data Mart<br>dm_site_quality_kpi)]
    E --> F[Executive Dashboard<br>Plotly Analytics]
```


### Ключевые инженерные и методологические решения:
1. **Контроль качества данных (Data Quality Framework):**
   * Автоматическое выявление и устранение дубликатов повторной выгрузки OSS (`QUALIFY ROW_NUMBER()`).
   * Детекция сброса регистров БС (отрицательные счетчики трафика) с заменой на `NULL` без искажения агрегатов.
   * Поиск разрывов почасовых временных рядов (Time-Series Gap Detection) с помощью оконной функции `LEAD()`.
2. **Корректная агрегация телеком-метрик:**
   * Все относительные показатели (**CSSR**, **DCR**, **HoSR**, **User Throughput**) рассчитываются строго как отношение суммы числителей к сумме знаменателей за период, исключая ошибку «среднего от средних».
   * Расчет показателей производительности выполняется по **плавающему ЧНН (Busy Hour)** каждой базовой станции.
3. **Учет Network Sharing (MOCN):**
   * На шаринговых площадках разделяется утилизация частотно-временного ресурса радиоэфира (`prb_util_total_pct` vs `prb_util_partner_pct`) и трафик домашних/гостевых абонентов для корректной оценки емкости.
4. **Честный расчет SLA доступности (Availability Exclusions):**
   * Сравнение «сырой» доступности сети и очищенной от плановых работ (`dim_maintenance`).
5. **Стык радиосети и транспорта СПД (Root Cause Analysis):**
   * Алгоритм классифицирует каждую деградирующую БС, разделяя перегрузку радиоэфира (`PRB >= 80%`) и узкие места транспортной сети (`Packet Loss > 0.3%` на IP/MPLS и РРЛ-пролетах).

---

## Стек технологий
* **Языки и СУБД:** Python 3.12, SQL (DuckDB — колоночный аналитический движок)
* **Обработка данных:** Pandas, NumPy, PyArrow (Parquet)
* **Визуализация:** Plotly Express
* **Документация (Data Governance):** Markdown, Mermaid.js

---

## Модель данных (ER-диаграмма)

![Модель данных DWH](images/er-diagram-drawio.png)

---

## Примеры результатов и визуализации

### 1. Матрица качества сети (NQI) и диагностика первопричин (RCA)
Взвешивание интегрального индекса качества **NQI (0–100 баллов)** по числу активных абонентов в ЧНН позволяет выделить критичные площадки с максимальным влиянием на клиентский опыт.

![Матрица NQI и RCA](images/nqi_rca_matrix.png)

### 2. Влияние транспортной сети (Backhaul) и шаринга (MOCN) на скорость 4G
Анализ подтверждает, что при утилизации транспортного канала >85% рост потерь пакетов (Packet Loss) и джиттера ограничивает абонентскую скорость даже при свободном радиоэфире.

![Влияние транспорта и MOCN](images/mocn_transport_impact.png)

---

## Артефакты Data Governance
* [Методика расчета сетевых KPI, индекса NQI и правил RCA](docs/kpi_methodology.md)
* [Каталог данных и описание витрин (Data Dictionary)](docs/data_dictionary.md)

---

## Как запустить проект локально

1. Клонируйте репозиторий и создайте виртуальное окружение:
   ```bash
   git clone https://github.com/neon-reverie/telecom_network_quality_dwh.git
   cd telecom_network_quality_dwh
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Запустите Jupyter Notebook и выполните тетрадки по порядку:
   * `01_synth_data_gen.ipynb` — генерация датасета (300 БС, 30 дней, почасовая детализация).
   * `02_dq_and_etl.ipynb` — проверка качества данных (DQ Report) и сборка ODS-слоя.
   * `03_kpi_and_rca_mart.ipynb` — построение витрины KPI, расчет NQI, RCA-диагностика, отрисовка графиков и автоматическая генерация презентации для руководства (`.pptx`).
