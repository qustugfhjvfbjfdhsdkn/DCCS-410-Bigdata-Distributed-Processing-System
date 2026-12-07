# DCCS 410 期末展示中英双语发言稿（简单口语 · 3.5–4 分钟版）

**演讲者：** SHI YUXUAN (2023270674)  
**时间限制：** 3–4 分钟（建议控制在 **3 分 30 秒** 左右，留出翻页余量）  
**优化说明：** 已把所有长难词（如 *benchmarked, materialize, mitigated, constrained, aggregation* 等）全部替换成简单好读的日常口语词汇，保留必要的课程关键词（PySpark, Parquet, Spark SQL, Shuffle, Cache）。

\---

## Slide 1 · 封面（约 15 秒）

**English:**  
Good morning everyone. I’m Shi Yuxuan. Today I will share my final project: *Large-Scale Data Analysis with Apache Spark*. In this project, I used PySpark to process 25 million rows of data and tested how file format, partitions, and caching change the speed.

**中文对照：**  
大家早上好，我是 Shi Yuxuan。今天我分享我的期末项目：《基于 Apache Spark 的大规模数据分析》。在这个项目中，我用 PySpark 处理了 2,500 万行数据，并测试了文件格式、分区和缓存对速度的影响。

\---

## Slide 2 · 项目概览与核心指标（约 25 秒）

**English:**  
My goal was to use Spark tools we learned in class on Google Colab. I chose the MovieLens 25M dataset. It has 25 million ratings and over 62,000 movies. When I changed the 647 MB CSV file into a 159 MB Parquet file, the file size became 4.1 times smaller, and queries ran 9.6 times faster.

**中文对照：**  
我的目标是在 Google Colab 上用课上学到的 Spark 工具做实战。我选了 MovieLens 25M 数据集，里面有 2,500 万条评分和 6.2 万多部电影。当我把 647 MB 的 CSV 文件转成 159 MB 的 Parquet 文件后，文件小了 4.1 倍，查询速度快了 9.6 倍。

\---

## Slide 3 · 四阶段 Pipeline 架构（约 25 秒）

**English:**  
Here are the four steps of my work. First, I loaded the CSV file with a fixed data schema so Spark did not have to guess column types. Second, I removed bad rows and got the year from the timestamp. Third, I saved the clean data as Parquet files. Fourth, I ran Spark SQL queries and four speed tests.

**中文对照：**  
这是我工作的四个步骤。第一步，用固定的数据格式读取 CSV，让 Spark 不用去猜每一列的类型；第二步，删掉无效行并从时间戳里提取年份；第三步，把清洗后的数据存成 Parquet 文件；第四步，运行 Spark SQL 查询以及四组速度测试。

\---

## Slide 4 · Spark SQL 分析结果（约 25 秒）

**English:**  
Using Spark SQL, I joined all 25 million ratings with the movie names and types. On the left chart, you can see that Drama, Comedy, and Action have the most ratings. On the right chart, user activity goes up and down over time, with big peaks in 2000, 2005, and 2016.

**中文对照：**  
用 Spark SQL，我把 2,500 万条评分和电影名称、类型关联到了一起。左图可以看到，剧情片、喜剧和动作片的评分最多；右图显示用户活跃度随时间变化，在 2000、2005 和 2016 年有三个明显高峰。

\---

## Slide 5 · 存储格式与分区数对比（约 35 秒）

**English:**  
Next, let’s look at the speed tests. Changing CSV to Parquet cut the run time from 28.06 seconds to 2.92 seconds. That is almost 10 times faster. However, when I used `repartition` with 4, 8, or 16 parts, it took 20 to 24 seconds. That was slower than 1 part at 12.33 seconds. This happened because `repartition` moves all 25 million rows across a 2-core machine, which adds heavy shuffle cost.

**中文对照：**  
接下来看速度测试。把 CSV 换成 Parquet，运行时间从 28.06 秒降到 2.92 秒，快了近 10 倍。但是，当我用 `repartition` 切成 4、8、16 个分区时，反而花了 20 到 24 秒，比 1 个分区的 12.33 秒更慢。这是因为 `repartition` 会在只有 2 个核心的机器上搬运全部 2,500 万行数据，产生了很大的 Shuffle 开销。

\---

## Slide 6 · 缓存效应与 pandas 基线对比（约 35 秒）

**English:**  
I also tested `cache()` and `pandas`. On the left, `cache()` took about 27 seconds on Query 1 because it had to load all 25 million rows into memory first. Without `cache()`, Parquet was already very fast. On the right, `pandas` was faster than PySpark for up to 10 million rows, because 10 million rows still fit in RAM. Spark helps most when data is too big for one machine’s memory.

**中文对照：**  
我还测试了 `cache()` 和 `pandas`。左图中，开启 `cache()` 后 Query 1 花了约 27 秒，因为它必须先把 2,500 万行全部读进内存；不开缓存时 Parquet 本身就已经很快。右图中，1,000 万行以内 `pandas` 比 PySpark 更快，因为这些数据还能塞进内存。当数据大到单机内存装不下时，Spark 的优势才会真正体现出来。

\---

## Slide 7 · 遇到的挑战与解决办法（约 35 秒）

**English:**  
I faced three main problems and fixed them. First, letting Spark guess CSV types was very slow, so I set the types by hand. Second, too many partitions caused slow shuffles on 2 CPU cores, so I reduced extra `repartition` calls. Third, caching everything slowed down the first query, so I only used Parquet for one-time SQL queries.

**中文对照：**  
我遇到了三个主要问题并解决了它们。第一，让 Spark 自动猜 CSV 类型很慢，所以我改为手动指定类型。第二，在 2 核 CPU 上分太多区会导致 Shuffle 很慢，所以我减少了多余的 `repartition`。第三，全部缓存会拖慢第一次查询，所以单次 SQL 查询我只依赖 Parquet。

\---

## Slide 8 · 总结与后续安排（约 20 秒）

**English:**  
To sum up, Parquet made the data 4.1 times smaller and 9.6 times faster to query. My tests also show that avoiding extra shuffles is very important on small machines. Thank you for listening, and I am ready for your questions.

**中文对照：**  
总结一下，Parquet 让数据体积缩小了 4.1 倍，查询快了 9.6 倍。我的测试也说明，在小机器上减少多余的 Shuffle 非常重要。谢谢大家，请问有什么问题？

