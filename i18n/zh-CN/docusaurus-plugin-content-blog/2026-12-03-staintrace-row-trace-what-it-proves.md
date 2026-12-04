---
slug: staintrace-row-trace-what-it-proves
title: "CDC 同步慢，SeaTunnel 的行级追踪能证明什么？"
description: "用 SeaTunnel 的 StainTrace 查看采样记录在引擎各阶段的耗时，区分写入调用返回、数据库提交与应用可见。"
tags: [SeaTunnel, StainTrace, CDC, Zeta, Performance]
---

<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

MySQL 里一笔订单从 `unpaid` 变成了 `paid`，SeaTunnel 的 CDC 同步任务还在运行，应用却仍显示未支付。排查时可以分开问。记录在**引擎内部**的哪个环节花了时间？新值在**目标端**已经可见了吗？SeaTunnel 的染色追踪模块 StainTrace 可以帮助回答第一个问题。第二个问题需要查询目标数据库，或沿着应用实际使用的读取链路核实。

StainTrace 是 SeaTunnel 内置的**端到端性能追踪模块**。被采样的记录会携带一个标记，经过 Source、队列、Transform 和 Sink 时，在各阶段边界记录时间戳，最后生成一条 span。它提供的是引擎内部的采样耗时证据。完整的数据审计和交付确认需要其他证据。

<!-- truncate -->

## 六个追踪阶段的边界

在 [SeaTunnel 3.1.0 的阶段说明](https://seatunnel.apache.org/zh-CN/docs/3.1.0/engines/zeta/stain-trace/)中，实际埋点覆盖六个基础阶段。相邻事件的时间差是管道中对应区段的耗时，数据库提交时间需要单独观测。

| 阶段（编码） | 埋点位置 | 与上一阶段的时间差 |
| --- | --- | --- |
| `SOURCE_EMIT`（1） | Source 发出记录 | 计时起点 |
| `QUEUE_IN`（2） | 记录进入队列 | 上一阶段结束到入队的耗时 |
| `QUEUE_OUT`（3） | 记录离开队列 | `QUEUE_OUT - QUEUE_IN` 是排队等待时间 |
| `TRANSFORM_IN`（4）/ `TRANSFORM_OUT`（5） | Transform 收到记录 / 输出记录 | 两者之差是整条 Transform 链的耗时 |
| `SINK_WRITE_DONE`（6） | `writer.write()` 返回后 | 上一阶段到写入调用返回的耗时，**无法用来判断提交完成** |

阶段顺序取决于任务拓扑。Transform 与 Source 融合时，顺序是 `SOURCE_EMIT → TRANSFORM_IN → TRANSFORM_OUT → QUEUE_IN → QUEUE_OUT → SINK_WRITE_DONE`。Transform 与 Sink 融合时，两个 Transform 事件移到 `QUEUE_OUT` 之后。对比耗时前，先确认样本来自哪种拓扑。

`SINK_COMMIT_END`（110）、`SINK_WRITE_START/END`（108/109）、网络序列化（217–220）等四十多个扩展阶段码已经在枚举中定义，但 3.1.0 的生产代码没有对应埋点，因此它们不会出现在追踪文件里。span 如果止于 `SINK_WRITE_DONE`，可以确认的是引擎观测到写入调用返回。事务是否已提交、应用是否能读到新值，都需要单独核实。

## 用六条记录复现追踪输出

原文使用 JDK 11 和单个 Worker，在本地 Zeta 模式下运行 Apache SeaTunnel 3.1.0，执行了一次 `FakeSource → Console` 任务。这个实验只用到 SeaTunnel 自带的 FakeSource 和 Console，不涉及数据库、Transform 或第二个 Worker。使用一套独立的 SeaTunnel 安装即可复现。

要生成追踪文件，两个开关都要打开。引擎级开关控制染色追踪是否可用，任务级开关控制当前任务是否参与采样。

把以下配置加入 `config/seatunnel.yaml` 中已有的 `seatunnel.engine` 节点，并使用一个可写的空目录保存追踪文件。实验将采样间隔设为 1，尝试对六条记录逐条采样。生产任务应采用更低的采样频率。

```yaml
seatunnel:
  engine:
    stain-trace-enabled: true
    stain-trace-sample-interval: 1
    stain-trace-file-base-path: /tmp/seatunnel-article-traces
    stain-trace-file-flush-interval-seconds: 1
```

配置手册里的正式名称是 `stain-trace-sample-rate`。`stain-trace-sample-interval` 是为兼容旧配置保留的别名，任务级参数 `sample_interval` 可以覆盖引擎级设置。每个 Worker 另有每秒最多 50 条追踪的限额。即使采样间隔设为 1，记录量稍大也会有部分记录因限额而未被追踪。

把下面的任务配置保存为 SeaTunnel 安装目录下的 `stain-trace.conf`。

```hocon
env {
  job.mode = "BATCH"
  parallelism = 1
  stain_trace {
    enabled = true
    sample_interval = 1
  }
}
source {
  FakeSource {
    row.num = 6
    schema {
      fields {
        probe = "string"
      }
    }
  }
}
sink {
  Console {}
}
```

在安装目录中运行以下命令。

```bash
bin/seatunnel.sh -DJvmOption='-Xms256m -Xmx768m' -m local -c stain-trace.conf
```

任务结束后，到配置的路径下查看新生成的 JSON Lines 文件。文件路径为 `{base}/traces/traces/{job_id}/{yyyy-MM-dd}/traces-*.jsonl`，其中 `traces` 连续出现两层。下面统计的是 span 里的阶段事件次数，任务日志行数不参与统计。

```text
trace files: 1
spans: 6
SOURCE_EMIT: 6
QUEUE_IN: 6
QUEUE_OUT: 6
SINK_WRITE_DONE: 6
SINK_COMMIT_END: 0
```

六条 span 的事件顺序都是 `SOURCE_EMIT > QUEUE_IN > QUEUE_OUT > SINK_WRITE_DONE`，也都没有 Transform 事件。这次运行保留了时间戳，六条样本中所有相邻阶段的时间差都在 0 到 2 ms 之间。这个量级对应的是 Console 和内存队列的实验环境，无法外推到 JDBC 写入或生产负载。

## 一行追踪数据里有什么

每行是一个 OTLP `ExportTraceServiceRequest`，每条采样记录对应一个 span。下面按官方结构简化展示，只保留这个任务产生的阶段事件。实际文件还包含 `resourceSpans` 和 `scopeSpans` 等外层字段。

```json
{
  "traceId": "000000000000000000000000000000c8",
  "spanId": "00000000000000c8",
  "startTimeUnixNano": "1708000000000000000",
  "endTimeUnixNano": "1708000001000000000",
  "events": [
    {"name": "SOURCE_EMIT", "timeUnixNano": "1708000000000000000"},
    {"name": "QUEUE_IN", "timeUnixNano": "1708000000020000000"},
    {"name": "QUEUE_OUT", "timeUnixNano": "1708000000080000000"},
    {"name": "SINK_WRITE_DONE", "timeUnixNano": "1708000001000000000"}
  ]
}
```

- `traceId` 和 `spanId` 由内部 64 位 ID 补零生成，与业务主键没有映射关系。span 中也没有订单号或 `probe` 字段，无法直接按订单号搜索追踪文件。
- `startTimeUnixNano` 和 `endTimeUnixNano` 分别是首尾阶段的时间，`events[].timeUnixNano` 保存各阶段的时间。这些字段以字符串表示纳秒值，但采集分辨率是毫秒，纳秒值的末尾通常为零。
- `events[].attributes` 还包含 `seatunnel.stage_code` 和 `seatunnel.task_id`。多 Worker 任务应先按任务分组，再比较阶段耗时。

## 如何比较各阶段的耗时

先把每条 span 展开，计算相邻阶段之间的毫秒数，再做汇总。执行时请用实际任务 ID 和日期限定文件路径。

```bash
jq -r '
  .resourceSpans[].scopeSpans[].spans[]
  | ([.events[] | {stage: .name, ts: (.timeUnixNano | tonumber)}] | sort_by(.ts)) as $e
  | range(1; ($e | length)) as $i
  | [.traceId, $e[$i-1].stage, $e[$i].stage, (($e[$i].ts - $e[$i-1].ts) / 10000 | round / 100)] | @tsv
' /tmp/seatunnel-article-traces/traces/traces/*/*/traces-*.jsonl
```

有了足够的样本，就可以按阶段查看耗时分布。

```bash
jq -s -r '
  [ .[]
    | .resourceSpans[].scopeSpans[].spans[]
    | ([.events[] | {stage: .name, ts: (.timeUnixNano | tonumber)}] | sort_by(.ts)) as $e
    | range(1; ($e | length)) as $i
    | {seg: ($e[$i-1].stage + " -> " + $e[$i].stage), ms: (($e[$i].ts - $e[$i-1].ts) / 10000 | round / 100)}
  ]
  | group_by(.seg)[]
  | (map(.ms) | sort) as $xs
  | "\(.[0].seg)\tn=\($xs | length)\tp50=\($xs[((($xs | length) * 0.50) | floor)])\tp95=\($xs[((($xs | length) * 0.95) | floor)])"
' /tmp/seatunnel-article-traces/traces/traces/*/*/traces-*.jsonl
```

六条样本足以观察事件顺序，无法给出有代表性的 P95。来自同一 Worker 的多条样本如果持续显示 `QUEUE_IN → QUEUE_OUT` 耗时最长，可以检查队列深度、反压和下游算子的消费速度。如果耗时集中在 `QUEUE_OUT → SINK_WRITE_DONE`，可以进一步检查连接器缓冲和目标数据库的等待事件。这段时间包含 Sink 侧的格式转换、批次聚合和 I/O，3.1.0 没有更细的埋点来区分它们各自的耗时。

也可以使用[官方分析工具](https://seatunnel.apache.org/zh-CN/docs/3.1.0/engines/zeta/stain-trace-quickstart/)。将 `analyze-traces.sh` 和 `seatunnel-trace-analyzer-*-jar-with-dependencies.jar` 放在同一目录中，运行 `./analyze-traces.sh /tmp/seatunnel-article-traces report.html`，即可生成 HTML 报告。下图是报告中的追踪视图。

![StainTrace 分析报告中的追踪视图](/image/staintrace/trace-view.png)

## 生产排查中常见的四个误判

**没有 trace，不能据此判断数据丢失。** Source 根据记录序号采样（`seq % rate == 0`，参见[实现说明](https://github.com/apache/seatunnel/pull/10434)），每个 Worker 还有每秒最多 50 条追踪的限额。即使已通过其他证据把业务记录与这次排查对应起来，记录也可能没被采样，或因限额而未生成 trace。

**一对多 Transform 默认只追踪第一条输出。** 一条输入展开成多条输出时，只有第一条输出继承追踪信息。被过滤的分支也不会有后续事件。要追踪展开后的所有分支，可设置 `stain-trace-propagate-to-all-splits: true`。排查一条记录的去向时，先看任务拓扑中是否存在这种展开。

**阶段码有定义，仍需确认对应位置是否埋点。** 阶段码表里的 `SINK_COMMIT_END` 不会出现在 3.1.0 的追踪文件中，`SOURCE_READ_END`、网络序列化和流控审计等事件也是如此。缺少一个事件，无法据此判断对应环节耗时为零。

**采样频率影响性能开销和文件量。** 按官方文档的参考值，每 10 万条采样 1 条时，开销低于 2%。每 1000 条采样 1 条时，开销低于 5%。每 100 条采样 1 条时，开销低于 10%。生产环境宜采用低频采样，仅在短时排查窗口内临时提高频率。可将 trace 和 checkpoint 状态放在同一存储根目录下，避免两者的权限不一致。默认刷盘间隔为 10 秒，短任务可能留下空文件，确认文件为空后可以删除。如果没有生成文件，先检查两个开关和目录权限。

## 从订单号到排查结论

| 现象 | 接下来收集的证据 | 排查层面 |
| --- | --- | --- |
| 按业务主键在目标主库查到了预期的新值，应用仍显示旧值 | 核对应用实际连接的端点、读副本、事务隔离级别和缓存 | 应用读取链路 |
| 目标主库查不到预期值，追踪中已有 `SINK_WRITE_DONE`，且对应任务已映射到正确的 Sink | 检查连接器缓冲、目标端事务和等待事件 | 目标端 |
| 多条样本持续停在 `QUEUE_IN` 和 `QUEUE_OUT` 之间 | 检查队列深度、反压和下游消费速度 | 引擎 |
| 找不到与业务记录对应的追踪证据 | 检查采样间隔、限额和一对多展开，再用源端偏移量或探针确认这条记录是否进入任务 | 待定位 |

跨 Worker 或跨节点时，网络序列化阶段没有埋点，span 中的时间空档无法直接归因于网络。生产排查还应区分失败和重放的执行尝试，这次 Console 实验未覆盖这两种情况。

在故障记录中分别记下这两条证据。**写入调用已返回**是引擎侧的观测，**应用已读到订单为已支付**是读取链路的观测。两者不能互相推导。即使应用已经读到新值，也无法从这次读取反推出写入调用何时返回。

## 三点总结

- StainTrace 提供引擎内部按阶段划分的采样耗时证据。端到端数据一致性需要另外验证。
- 相邻阶段的时间差可以定位耗时落在哪一段。判断提交和可见性时，应从目标数据库和应用读取链路取证。
- 生产环境采用低频采样，短时排查时再提高频率。没有 trace，无法断定没有数据。没有 COMMIT 事件，也无法断定事务未提交。
