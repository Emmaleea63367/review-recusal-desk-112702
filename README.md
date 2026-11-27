# 匿名评阅的回避与重新分案

讲评秘书维护评阅规则与材料编号，人员和机构资格来自考核登记，回避依据另由专员确认。现有评阅和公示记录用于后续讲评接续。

资料中的对象、身份及记录均为虚构。各来源使用 UTF-8 JSON Lines，一行是一个原始对象。`seq` 是全局到达序号，按演练资料的可知顺序排列。事实发生时刻、确认时刻与适用时段以同行中的独立字段为准，用相对演练起点的整数分钟表达。JSON `null` 保留来源的缺省或未确认值。除非来源明确使用相同标识，编号只在所属来源和实体域内有意义。

## 来源

- `sources/batches.jsonl`　讲评批次设定和关联卷案，关联记录以 rev 标记版本。required_opinions 和 required_orgs 分别是意见与独立机构下限。
- `sources/people.jsonl`　考核登记提供可参与的单位、级别和资格时段。person 为核定身份号。
- `sources/relations.jsonl`　回避人员核对记录，status 区分尚未核清和明确确认，from/until 表示曾经经办关系的适用期。
- `sources/review.jsonl`　外部阅卷记录。kind 区分工作分配、查看、初评和复核。
- `sources/published.jsonl`　讲评秘书记录的已公示结论。opinions 是发布时引用的原意见编号。

## 查看记录

使用 Python 3.11.2 标准库，无需安装第三方包。以下命令列出可读取的来源、查看单个来源记录并检查资料格式。读取命令按输入顺序输出 JSON，可通过 `--through` 限制已到达的记录。

```bash
python3 source_records.py
python3 source_records.py batches
python3 -m unittest discover -s tests -v
```
