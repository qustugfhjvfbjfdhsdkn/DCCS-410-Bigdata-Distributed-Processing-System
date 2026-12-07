# DCCS-410-Bigdata-Distributed-Processing-System
# Large-Scale Log/CSV Data Analysis with Apache Spark

**Course:** DCCS 410 — Bigdata Distributed Processing System  
**Student:** SHI YUXUAN (2023270674)  

## Project Overview
This project demonstrates large-scale data processing using **PySpark** (`local[*]` mode on Google Colab) on the **MovieLens 25M** dataset (`25,000,095` ratings and `62,423` movies). It evaluates how columnar storage (**Parquet**), **partitioning**, and **in-memory caching (`cache()`)** impact query runtime compared to raw CSV and single-threaded `pandas`.

## Repository Contents
- `DCCS410_Spark_MovieLens_Analysis.ipynb` — Complete runnable PySpark notebook (data download, schema-enforced CSV ingest, Parquet conversion, Spark SQL queries, benchmarks, and chart generation).
- `results/` — Benchmark and insight charts:
  - `chart1_storage_and_partitions.png`
  - `chart2_cache_and_pandas_vs_spark.png`
  - `chart3_movielens_insights.png`

## Key Results
- **CSV → Parquet:** Reduced storage from **647 MB to 159 MB (4.1× smaller)** and cut full 25M-row GroupBy runtime from **28.06s to 2.92s (9.6× faster)**.
- **Partitioning (`repartition`):** On a 2-vCPU Colab VM, `1` partition (`12.33s`) outperformed `4/8/16` partitions (`20.37s–24.34s`) because `repartition()` triggers an expensive Wide Shuffle across 25M rows.
- **Caching & `pandas` Baseline:** Eager `cache()` incurred ~27s upfront materialization overhead on Query 1, while `pandas` remained faster up to 10M rows since the subset fits in RAM without JVM/shuffle overhead.

## How to Run
1. Open `DCCS410_Spark_MovieLens_Analysis.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run all cells (**Runtime → Run all**). The notebook automatically downloads `ml-25m.zip` from GroupLens (`https://files.grouplens.org/datasets/movielens/ml-25m.zip`), processes the data, and exports the charts to `results/`.
