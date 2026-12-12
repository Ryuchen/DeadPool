# DeadPool · 用 Celery 组织文本采集任务

DeadPool 源于知识图谱研究中的文本整理需求。我想试试离开 Django 的请求周期后，怎样分别组织一次性任务和周期任务。这个 Python 3 原型保留了当时的代码、配置和实验记录。

## 沿一条任务阅读

| 想了解的部分 | 从这里读 | 核对的问题 |
| --- | --- | --- |
| 应用初始化 | [deadpool/celery.py](deadpool/celery.py) | 任务从哪里注册，配置怎样进入应用？ |
| 一次性任务 | [apps/asynch](apps/asynch/) | 参数怎样传入，结果由谁接收？ |
| 周期任务 | [apps/periodic](apps/periodic/) | 调度时间与实际完成时间如何区分？ |
| 公共代码与配置 | [common](common/) · [config](config/) | 哪些行为依赖外部服务与本机路径？ |

## 用本地材料做一次复核

选一份自有的短文本，先写下期望保留的标题、正文和来源。把相同输入交给解析逻辑两次，比较输出是否一致，再用缺失标题或空正文的版本检查错误处理。排查重复结果时分别记录任务标识、来源标识和写入时间。

[依赖清单](requirements.txt) 和 [Dockerfile](Dockerfile) 记录早期环境。重建前请在隔离环境审查依赖，替换旧配置，不连接历史服务。接入外部内容时仅处理已授权的数据，遵循来源的使用条件和访问频率限制。日志和结果文件需要脱敏。

## 项目沿革

早期版本以 beta 发布，原说明标注 GPL v3。完整设计笔记、历史示例与贡献记录见[迁移前说明](https://github.com/Ryuchen/DeadPool/blob/legacy/README.md)。
