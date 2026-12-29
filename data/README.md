# MEMFORGET 生成数据

三种时间跨度的人格时间线及五个场景的问题包。目录、字段及构建规则见 [数据说明](../docs/DATA.md)。

本目录只包含生成的会话、问题与 manifest。旧评估结果、本地记忆存储、图表和废弃偏好分支已删除；新运行写入 `results/`。

评估前运行 `python -m memforget audit --period weekly monthly quarterly --output results/audit.json`。结构检查不能替代事实与证据标注的人工复核。
