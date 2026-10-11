# Proxy Wiki

这是 [OopsOo0ps/proxy](https://github.com/OopsOo0ps/proxy) 的深度文档。项目定位、架构图与 30 秒上手在 [README](https://github.com/OopsOo0ps/proxy#readme)；需要字段细节、运维语义与验证记录时来这里。

## 阅读路径

- **第一次接触**：先在 README「快速开始」跑通本机三节点演示，再按需查下面的索引。
- **部署与运维**：[[部署指南]] → [[配置参考]] → [[可观测性]]。
- **评估可靠性与性能**：[[测试与验收]] → [[性能与容量]] → [[限制与边界]]。
- **遇到问题**：[[FAQ]]。

## 页面索引

| 页面 | 内容 |
| --- | --- |
| [[配置参考]] | 客户端 / 服务端全部字段、默认值与语义 |
| [[分流与规则]] | 规则语法、内网直连、远程规则动态加载 |
| [[DNS-策略]] | remote DNS 默认行为、DNS 网关、fake-IP 取舍 |
| [[运行时语义]] | 配置热加载（SIGHUP）、优雅关闭、过载保护 |
| [[可观测性]] | 指标、`/health` `/stats` `/log/level`、日志、健康检查机制 |
| [[部署指南]] | Docker 镜像与 systemd 单元（Ubuntu 22.04） |
| [[性能与容量]] | 基准测试、压力测试、隧道容量与规划经验 |
| [[测试与验收]] | 单元 / 集成 / 混沌测试与真机验证记录 |
| [[限制与边界]] | 完整限制清单 |
| [[FAQ]] | 常见问题速查 |

## 命令与端口约定

- 本地命令统一走 Makefile 目标（`make help` 查看全部）：一条命令演示用 `make demo`（= `demo-up` + `demo-check`）；分步用 `make demo-up` / `demo-check` / `demo-down`；前台运行用 `make run-server` / `make run-client`（`SERVER_CONFIG` / `CLIENT_CONFIG` 指定配置）。
- `demo-*` 对应 `configs/local/`（客户端 18080 / 11080 / 1053 / 19100，节点 18443-18445）；本 Wiki 的运维示例对应 `configs/example-*.yaml`（客户端 8080 / 1080 / 9100，服务端 8443 / 9200）。
- 引用具体值时以仓库 `configs/` 目录为准——那是唯一事实源；示例中的域名、IP、凭据均为占位值。
