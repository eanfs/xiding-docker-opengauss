# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

openGauss 数据库的 Docker 镜像构建仓库，由 EnmoTech 维护。支持多版本（1.0.0 ~ 6.0.2）、多架构（x86-64 / ARM64）的 Docker 镜像构建，发布至 Docker Hub `enmotech/opengauss`。

## 构建命令

```bash
# 旧版本（< 5.0.1）：使用原始构建脚本
./buildDockerImage.sh -v <VERSION> [-i]   # -i 跳过 MD5 校验

# 新版本（>= 5.0.1）：使用增强构建脚本（支持 buildx 多架构）
./enhanced_build_images.sh --version <VERSION> [--platform linux/amd64,linux/arm64]

# enhanced_build_images.sh 常用参数
#   --version|-v       指定版本号
#   --platform         目标平台（默认当前架构）
#   --image-prefix     镜像前缀（默认 docker.io/lrc32）
#   --image-name|-n    镜像名称（默认 opengauss）
#   --dockerfile|-f    Dockerfile 路径（默认 Dockerfile）
#   --build-arg        传递构建参数
#   --no-merge         不合并多架构，按架构分别构建并 load 到本地
```

## 仓库架构

### 版本目录结构

每个版本一个目录，包含该版本的构建和启动文件：

- **旧版本（< 5.0.1）**：`dockerfile_amd` + `dockerfile_arm` + `entrypoint.sh` + `md5_file_*`
- **新版本（>= 5.0.1）**：统一 `Dockerfile`（通过 `TARGETARCH` ARG 区分架构）+ `entrypoint.sh`

### Dockerfile 演进

- v1.x ~ v2.x：基于 CentOS/openEuler/Ubuntu/Debian，分离 amd/arm Dockerfile
- v3.x ~ v5.0.0：切换到 Lite 版本，仍分离 Dockerfile
- v5.0.1+：多阶段构建（builder + runtime），统一 Dockerfile，支持 `SOFTWARE_TYPE` ARG（Enterprise-Edition / Simplified / Lite）
- 基础镜像：v5.0.1+ 使用 `swr.cn-east-3.myhuaweicloud.com/intetech/ubuntu:22.04`

### entrypoint.sh 核心流程

1. `docker_setup_env` — 加载环境变量（支持 `_FILE` 后缀读取 Docker secrets）
2. `docker_create_db_directories` — 创建数据目录，root 启动时 chown 给 omm 用户
3. `docker_init_database_dir` — 调用 `gs_initdb` 初始化数据库
4. 配置 `pg_hba.conf` / `postgresql.conf` / `mot.conf`
5. 启动临时服务器 → 创建用户/数据库 → 执行 `/docker-entrypoint-initdb.d/*` 初始化脚本 → 停止
6. 主备模式：通过 `-M primary/standby` 参数和 `REPL_CONN_INFO` 环境变量配置

### 关键环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `GS_PASSWORD` | 必填，superuser(omm) 密码 | - |
| `GS_USERNAME` | 额外创建的登录用户 | gaussdb |
| `GS_PORT` | 数据库监听端口 | 5432 |
| `GS_NODENAME` | 数据库节点名 | gaussdb |
| `SERVER_MODE` | 主备模式（primary/standby） | - |
| `REPL_CONN_INFO` | 主备复制连接信息 | - |
| `DBCOMPATIBILITY` | 数据库兼容模式 | PG |

### 主备部署

`create_master_slave.sh` 为交互式脚本，创建 Docker 网络 + 主库容器 + 备库容器，实现一主一备流复制架构。

## 注意事项

- v5.0+ 的 Enterprise 版容器无法在 macOS/Windows 上正常启动，需使用 `enmotech/opengauss-lite` 镜像
- 密码复杂度要求：至少 8 位，包含大小写字母、数字和特殊字符
- 容器内使用 `omm` 用户（uid=70）运行数据库
- 数据持久化挂载路径：`/var/lib/opengauss`
