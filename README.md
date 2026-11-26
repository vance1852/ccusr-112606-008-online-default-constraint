# 缺列历史语义与在线约束验证

合成清册列出启动前的关系及设备事实。两份事件使用同一清册，分别从头开始。出现于记录中的请求不保证已经受理，结果记录可能比申请更晚到达。

## 资料约定

`examples/inventory.json` 是清册。事件文件每行一个 JSON 对象，`at` 为到达记录端的演练时钟，同一时刻按文件顺序。业务发生顺序另由实际的事务位置、版本或设备观察给出。字段解释如下。

defaults 的区间按提交位置划分，取行所属机构在指定位置的规则。旧采购客户端备注更新缺少 basis 属旧协议表达能力。new 客户端的 default 请求需要执行批准默认；显式 null 表示明确空值。历史规则仅解释当年未存储一列的行。approved 的条目是有来源的补报依据。写约束开启时只要求随后命中的新增及被修改的受约束字段，显式修正必须提供新约束所接受的值。库存验证覆盖所有行，note 的独立改动不算修改 basis。

examples/shift.jsonl 是值班记录，examples/comparison.jsonl 是独立对照。

## 本地运行

在项目根目录使用 Python 3.11 和标准库中的 SQLite。

```sh
python3 sources.py examples
python3 -m unittest discover -s tests -v
```

浏览程序将原样资料导入内存库，显示各来源记录数和 SQLite 完整性结果。使用 `--database` 可选定一个新文件持有同样的原始资料。
