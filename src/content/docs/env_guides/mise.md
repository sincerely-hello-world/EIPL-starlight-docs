---
title: mise 使用指南
description: 简明介绍 mise 安装、多语言工具配置（Node.js、Python、Go、Rust、Java）、常用增删查改指令及 task 与 env 进阶用法。
sidebar:
  label: mise 使用指南
  order: 1
---

mise 是轻量级的多语言开发工具与环境管理器，可统一管理 Node.js、Python、Go、Rust、Java 等工具版本，并支持项目级任务脚本与环境变量。

## 安装 mise

Linux / macOS 使用官方脚本一键安装，并将自动激活配置写入终端（以 Bash / Zsh 为例）：

```sh
# 1. 下载并安装（默认位于 ~/.local/bin/mise）
curl -fsSL https://mise.run | sh

# 2. 配置终端自动激活（按所用 shell 二选一执行一次）
echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
# zsh 用户：echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc

# 3. 重新加载配置并验证
source ~/.bashrc
mise --version
```

Windows 及其他 Shell 的配置方式见 [mise 官方安装文档](https://mise.jdx.dev/installing-mise.html)。

## 使用 mise 安装语言工具

mise 内置支持主流编程语言与命令行工具（无需手动安装插件），统一使用 `mise use <工具>@<版本>` 安装并启用：

```sh
mise use node@26          # Node.js
mise use python@3.12      # Python
mise use go@latest        # Go (Golang)
mise use rust@stable      # Rust
mise use java@21          # Java (JDK)
```

### 基础示例：安装 Node.js 与 pnpm 环境

在项目目录中同时配置 Node.js 与 pnpm：

```sh
mkdir web-demo && cd web-demo
mise use node@26 pnpm@latest

# 验证当前生效版本
node -v
pnpm -v
```

执行后会自动在当前目录生成 `mise.toml`：

```toml
[tools]
node = "26"
pnpm = "latest"
```

后续依赖安装与包管理详见 [Node.js 与 pnpm](../nodejs/)。

### 多语言示例：Python、Go、Rust、Java

在同一套命令模式下，可快速准备其他语言环境：

```sh
# Python 环境
mise use python@3.12
python --version

# Go (Golang) 环境
mise use go@1.24
go version

# Rust 环境（包含 rustc 与 cargo）
mise use rust@stable
rustc --version
cargo --version

# Java 环境（安装 JDK 并自动配置 JAVA_HOME）
mise use java@21
java -version
```

:::tip[Python 项目建议]
实验室 Python 科研与深度学习项目推荐用 `mise use uv@latest` 安装 uv，再由 uv 管理 Python 版本与虚拟环境，详见 [Python 与 uv](../python/)。
:::

## mise use 的便捷特性

相比传统版本管理工具（nvm、conda、gvm、sdkman 等分开安装配置），`mise use` 的核心便利在于：

- **一步到位**：单条命令同时完成**下载工具、写入 `mise.toml`、当前终端立即生效**（自动处理 `PATH`、`JAVA_HOME` 等环境配置）。
- **进入目录自动切换**：不同项目声明各自版本后，`cd` 进出项目目录会自动切换对应的语言版本，互不干扰。
- **团队环境一键复现**：将 `mise.toml` 随 Git 提交后，协作者拉取仓库只需执行以下命令即可装齐所有声明的工具：
  ```sh
  mise trust
  mise install
  ```
- **项目级与个人全局自由组合**：
  - `mise use node@26`：写入当前项目 `./mise.toml`（优先级最高，随项目共享）。
  - `mise use -g node@26`：加 `-g` 写入个人全局默认配置 `~/.config/mise/config.toml`（仅对当前用户生效，不污染服务器系统环境）。
  - `mise use --pin node@26`：加 `--pin` 将模糊版本号锁定为精确小版本写入配置。

## 常用指令速查（增删查改）

| 操作 | 命令 | 说明 |
| :--- | :--- | :--- |
| **增：项目安装** | `mise use <工具>@<版本>` | 安装工具并写入当前项目 `mise.toml` |
| **增：全局安装** | `mise use -g <工具>@<版本>` | 安装工具并设为个人全局默认版本 |
| **删：移除配置** | `mise unuse <工具>` | 从当前配置移除工具（加 `-g` 移除全局）并清理无用版本 |
| **删：卸载版本** | `mise uninstall <工具>@<版本>` | 仅删除本地已安装的某版本文件，不改配置文件 |
| **查：已装列表** | `mise ls` | 查看本机已安装的工具、版本及配置来源 |
| **查：当前生效** | `mise current` | 查看当前目录实际生效的工具版本 |
| **查：搜索工具** | `mise search <关键词>` | 搜索 mise 支持的工具名称 |
| **查：可用版本** | `mise ls-remote <工具>` | 查看远程可安装的版本列表（如 `mise ls-remote java`） |
| **改：切换版本** | `mise use <工具>@<新版本>` | 切换项目（或加 `-g` 全局）使用的工具版本 |
| **改：升级版本** | `mise upgrade [工具]` | 在配置范围内升级工具；加 `--bump` 升至最新并更新配置 |
| **复现环境** | `mise trust && mise install` | 信任当前项目并按 `mise.toml` 一键安装全部工具 |
| **单次执行** | `mise exec -- <命令>` | 未配置 shell 激活时，在 mise 环境中执行单条命令 |

## 进阶用法：task 与 env

除管理语言版本外，`mise.toml` 还能统一管理项目的常用命令（`tasks`）与环境变量（`env`）。

### task：统一项目常用命令

在 `mise.toml` 中定义脚本任务，可用 `depends` 声明前置依赖任务：

```toml
[tasks.setup]
description = "安装项目依赖"
run = "pnpm install"

[tasks.dev]
description = "后台启动文档服务"
run = "pnpm astro dev --background"

[tasks.build]
description = "安装依赖并构建项目"
depends = ["setup"]
run = "pnpm build"
```

查看与执行任务（自动加载项目工具与环境变量）：

```sh
mise tasks ls      # 查看可用任务列表
mise run dev       # 运行开发任务
mise run build     # 先执行 setup，成功后执行 build
```

### env：管理项目环境变量

在 `mise.toml` 中添加 `[env]`，进入目录或执行 `mise run` 时会自动注入环境变量；也支持读取本地 `.env` 文件：

```toml
[env]
EIPL_ENV = "development"
_.file = ".env"
```

查看当前项目生成的环境变量：

```sh
mise env
```

含有密钥或个人凭据的 `.env` 文件请加入 `.gitignore`，仅在仓库中提交 `mise.toml` 或不含敏感信息的 `.env.example`。更多配置参见 [mise Tasks 文档](https://mise.jdx.dev/tasks/) 与 [mise Environments 文档](https://mise.jdx.dev/environments/)。
