# Kill Bill for TerraMaster TOS

Kill Bill  是面向 TerraMaster TOS 的应用说明与部署文档。

本编排将服务端口 8080 映射为 NAS 端口 10083，并把 Kill Bill 数据目录持久化到命名卷 `killbill_data:/var/lib/killbill`。Kill Bill 的生产部署还需要按官方文档配置数据库与初始化参数；本包只在完成依赖配置后使用。

## 应用简介

Kill Bill 是开源订阅计费与支付平台，提供客户、产品目录、账单、支付和计费 API 服务；本 TOS 包用于在 NAS 上运行其服务端并通过健康接口确认启动状态。

- 上游项目：https://killbill.io/
- Docker 镜像：killbill/killbill:0.24.22
- 项目仓库：https://github.com/waskevin/tnas-app-kill-bill

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0.24.22，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name kill-bill --restart unless-stopped -e TZ=Asia/Shanghai killbill/killbill:0.24.22
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Kill Bill 上游项目许可证为准。

## 相关链接

- 上游：https://killbill.io/
- 镜像：https://hub.docker.com/r/killbill/killbill

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
