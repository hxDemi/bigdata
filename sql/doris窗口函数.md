# Doris 窗口函数整理

> 说明：Doris 官方文档明确支持两类窗口能力：
> 1. **所有聚合函数**都可以配合 `OVER(...)` 使用；
> 2. 一组**特殊窗口函数**（如 `ROW_NUMBER`、`LAG`、`NTILE` 等）。
>
> 这份笔记按“**函数 + 使用场景 + 示例**”整理，适合日常写分析 SQL、做标签、做排行、做留存/序列分析时速查。

## 1. 窗口函数基础写法

```sql
函数名(...) OVER (
  PARTITION BY 分组字段
  ORDER BY 排序字段
  ROWS BETWEEN ...
)
```

### 关键点

- `PARTITION BY`：分区，类似“按组计算”。
- `ORDER BY`：窗口内排序，决定“前一行/后一行/第 N 行”等逻辑。
- `ROWS` / `RANGE`：窗口帧；做滚动统计、`LAST_VALUE`、`NTH_VALUE` 时尤其重要。
- **如果 `ORDER BY` 里有并列值，结果可能不稳定**，建议补一个唯一字段做排序兜底。
- **`LAST_VALUE` / `NTH_VALUE` 常常需要显式写窗口帧**，否则容易只在当前帧内取值，结果和预期不一致。

---

## 2. Doris 特殊窗口函数全量整理

> Doris 官方窗口函数文档中明确列出的特殊窗口函数包括：
> `ROW_NUMBER`、`RANK`、`DENSE_RANK`、`NTILE`、`LAG`、`LEAD`、`FIRST_VALUE`、`LAST_VALUE`、`NTH_VALUE`、`PERCENT_RANK`、`CUME_DIST`。
>
> 这一节只保留 **函数 + 用途 + 典型场景**，把示例放到后面的“场景速查”里，阅读会更清爽。

| 函数 | 核心用途 / 常见场景 |
| ---- | ---- |
| `ROW_NUMBER()` | 分区内连续编号，序号不重复；常用于取最新一条、去重、每组 TopN |
| `RANK()` | 并列排名，同名次会跳号；常用于榜单、排名并列展示 |
| `DENSE_RANK()` | 并列排名，同名次不跳号；常用于分层、档位划分 |
| `NTILE(n)` | 将排序后的数据尽量平均切成 n 份；常用于四分位、五分位、用户分层 |
| `LAG(col, offset, default)` | 取当前行前面的第 N 行；常用于环比、连续行为间隔、前后值比较 |
| `LEAD(col, offset, default)` | 取当前行后面的第 N 行；常用于下一次行为、序列分析、后续状态判断 |
| `FIRST_VALUE(col)` | 取窗口内第一条记录的值；常用于首次访问、首单时间、首次状态 |
| `LAST_VALUE(col)` | 取窗口内最后一条记录的值；常用于最近一次访问、末次状态、最新值标签 |
| `NTH_VALUE(col, n)` | 取窗口内第 N 条记录的值；常用于第 2 次行为、第 3 次消费、N 阶段状态 |
| `PERCENT_RANK()` | 百分比排名，值域接近 0~1；常用于相对位置分析、分位判断 |
| `CUME_DIST()` | 小于等于当前值的数据占比；常用于分布分层、百分位判断 |

### 几个容易踩坑的点

- `LAST_VALUE()` 和 `NTH_VALUE()` 往往需要显式写窗口帧，否则结果可能不是你想要的“整个分区最后值 / 第 N 条值”。
- 如果 `ORDER BY` 里存在并列值，结果可能不稳定，建议补一个唯一字段做排序兜底。
- 这些函数都必须配合 `OVER(...)` 使用。

---

## 3. 常见聚合窗口函数

> 官方说明：**所有聚合函数都可以和 `OVER(...)` 搭配使用**。这里按“累计、滑动、极值”三类来整理，阅读会更直观。

### 3.1 累计类

这类写法最常见，通常只需要 `PARTITION BY + ORDER BY`，用于“截至当前行”的累计统计。

- `SUM(col)`：累计求和
- `COUNT(*)` / `COUNT(col)`：累计计数
- `MAX(col)` / `MIN(col)`：累计最大值 / 最小值

```sql
SELECT
  user_id,
  event_time,
  amount,
  SUM(amount) OVER(
    PARTITION BY user_id
    ORDER BY event_time
  ) AS acc_amount,
  COUNT(*) OVER(
    PARTITION BY user_id
    ORDER BY event_time
  ) AS action_cnt,
  MAX(amount) OVER(PARTITION BY user_id) AS max_single_pay,
  MIN(event_time) OVER(PARTITION BY user_id) AS first_time
FROM user_pay;
```

### 3.2 滑动类

这类写法需要明确窗口帧，常用于“最近 N 行 / 最近 N 次”的滚动统计。

- `AVG(col)`：滑动平均值
- `SUM(col)`：滑动求和
- `COUNT(*)`：滑动计数

```sql
SELECT
  user_id,
  event_time,
  amount,
  AVG(amount) OVER(
    PARTITION BY user_id
    ORDER BY event_time
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
  ) AS moving_avg,
  SUM(amount) OVER(
    PARTITION BY user_id
    ORDER BY event_time
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ) AS rolling_7_rows
FROM user_pay;
```

### 3.3 使用建议

- 做**累计统计**时，优先看 `SUM`、`COUNT`。
- 做**平均水平**时，优先看 `AVG`。
- 做**历史最高 / 最低**时，优先看 `MAX`、`MIN`。
- 做**最近 N 条**统计时，记得补 `ROWS BETWEEN ...`。

### 3.4 常见场景

- 用户累计消费、累计成交额
- 用户近 N 次行为均值
- 账户余额趋势
- 访问次数、活跃频次统计
- 历史最高分、历史最低时间

---

## 4. 典型使用场景速查

### 4.1 去重 / 取最新一条

**适用函数：** `ROW_NUMBER()`

```sql
WITH t AS (
  SELECT
    user_id,
    event_time,
    action,
    ROW_NUMBER() OVER(
      PARTITION BY user_id, action
      ORDER BY event_time DESC
    ) AS rn
  FROM user_event
)
SELECT *
FROM t
WHERE rn = 1;
```

**场景：**
- 同一用户同一事件保留最新一条
- 明细表去重
- 每组 Top1

---

### 4.2 排行榜 / 榜单展示

**适用函数：** `RANK()`、`DENSE_RANK()`、`ROW_NUMBER()`

```sql
SELECT
  user_id,
  pay_amount,
  RANK() OVER(ORDER BY pay_amount DESC) AS rk,
  DENSE_RANK() OVER(ORDER BY pay_amount DESC) AS drk,
  ROW_NUMBER() OVER(ORDER BY pay_amount DESC) AS rn
FROM user_pay;
```

**怎么选：**
- 要体现并列名次、允许跳号：`RANK()`
- 要体现并列名次、但不跳号：`DENSE_RANK()`
- 只关心顺序，不关心并列：`ROW_NUMBER()`

---

### 4.3 人群分层 / 四分位 / 桶分

**适用函数：** `NTILE(n)`、`PERCENT_RANK()`、`CUME_DIST()`

```sql
SELECT
  user_id,
  total_amount,
  NTILE(4) OVER(ORDER BY total_amount DESC) AS quartile,
  PERCENT_RANK() OVER(ORDER BY total_amount DESC) AS pr,
  CUME_DIST() OVER(ORDER BY total_amount DESC) AS cd
FROM user_summary;
```

**场景：**
- 用户价值分层
- 高/中/低价值划分
- 按分位数做运营策略

---

### 4.4 前后值对比 / 序列分析

**适用函数：** `LAG()`、`LEAD()`

```sql
SELECT
  user_id,
  event_time,
  action,
  LAG(event_time, 1) OVER(PARTITION BY user_id ORDER BY event_time) AS prev_time,
  LEAD(action, 1) OVER(PARTITION BY user_id ORDER BY event_time) AS next_action
FROM user_event;
```

**场景：**
- 计算两次行为的时间间隔
- 判断是否连续操作
- 看某次行为之后的下一步动作

---

### 4.5 首次 / 最近一次状态

**适用函数：** `FIRST_VALUE()`、`LAST_VALUE()`、`NTH_VALUE()`

```sql
SELECT
  user_id,
  event_time,
  action,
  FIRST_VALUE(action) OVER(PARTITION BY user_id ORDER BY event_time) AS first_action,
  LAST_VALUE(action) OVER(
    PARTITION BY user_id
    ORDER BY event_time
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS last_action,
  NTH_VALUE(action, 2) OVER(
    PARTITION BY user_id
    ORDER BY event_time
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS second_action
FROM user_event;
```

**场景：**
- 用户首次访问时间 / 首单时间
- 用户最近一次状态
- 第 N 次行为标签

**注意：**
- `LAST_VALUE()`、`NTH_VALUE()` 很容易受窗口帧影响，通常建议显式写 `ROWS BETWEEN ...`。

---

### 4.6 累计值 / 滚动统计

**适用函数：** `SUM()`、`AVG()`、`COUNT()`、`MAX()`、`MIN()`

```sql
SELECT
  user_id,
  event_time,
  amount,
  SUM(amount) OVER(
    PARTITION BY user_id
    ORDER BY event_time
  ) AS acc_amount,
  AVG(amount) OVER(
    PARTITION BY user_id
    ORDER BY event_time
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
  ) AS moving_avg,
  COUNT(*) OVER(
    PARTITION BY user_id
    ORDER BY event_time
  ) AS action_cnt
FROM user_pay;
```

**场景：**
- 累计消费、累计交易额
- 最近 N 次均值
- 账户余额趋势
- 用户活跃频次

---

## 5. 常见写法模板

### 5.1 每组取最新一条

```sql
SELECT *
FROM (
  SELECT
    t.*,
    ROW_NUMBER() OVER(PARTITION BY biz_key ORDER BY update_time DESC) AS rn
  FROM your_table t
) x
WHERE rn = 1;
```

### 5.2 分组 TopN

```sql
SELECT *
FROM (
  SELECT
    t.*,
    ROW_NUMBER() OVER(PARTITION BY category ORDER BY score DESC) AS rn
  FROM your_table t
) x
WHERE rn <= 10;
```

### 5.3 求每行占组内总和的比例

```sql
SELECT
  user_id,
  amount,
  amount / SUM(amount) OVER(PARTITION BY user_id) AS amount_ratio
FROM user_pay;
```

---

## 6. 实战建议

1. **优先加 `PARTITION BY`**：能让窗口更明确，也更容易并行计算。
2. **排序字段尽量唯一**：例如 `ORDER BY event_time, id`，避免并列带来的不稳定。
3. **`LAST_VALUE` / `NTH_VALUE` 记得写窗口帧**：否则很容易得到“当前帧最后值”，不是“整个分区最后值”。
4. **滚动统计优先用 `ROWS`**：如 `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`。
5. **窗口函数和 `GROUP BY` 的区别**：
   - `GROUP BY` 会压缩成一行/组
   - 窗口函数保留原始明细行，只是额外计算列

---

## 7. 一句话速记

- **排行**：`ROW_NUMBER` / `RANK` / `DENSE_RANK`
- **分桶**：`NTILE`
- **前后对比**：`LAG` / `LEAD`
- **首尾值**：`FIRST_VALUE` / `LAST_VALUE` / `NTH_VALUE`
- **分布位置**：`PERCENT_RANK` / `CUME_DIST`
- **累计统计**：`SUM` / `AVG` / `COUNT` / `MAX` / `MIN`

---

## 8. 参考

- Apache Doris Window Functions Overview：<https://doris.apache.org/docs/4.x/sql-manual/sql-functions/window-functions/overview/>
- Apache Doris Analytic Functions：<https://doris.apache.org/docs/dev/key-features/analytic-functions/>
- Apache Doris 3.x Window Function Guide：<https://doris.apache.org/docs/3.x/query-data/window-function/>
- Doris LAST_VALUE 说明：<https://doris.apache.org/docs/dev/sql-manual/sql-functions/window-functions/last-value/>
