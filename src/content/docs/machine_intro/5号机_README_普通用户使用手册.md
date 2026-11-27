---
title: 实验室 5 号机｜普通用户使用手册
description: EIPL 实验室 5 号机的普通用户登录、数据存放与环境使用说明。
slug: machine_intro/eipl05
sidebar:
  label: 5 号机使用手册
  order: 5
---
更新：2026-11-27。适用于管理员已创建账号并配置个人数据目录的实验室成员（服务器配备 RTX 3090 24GB 显卡、128GB 内存）。

## 1. 登录与远程连接

| 项目          | 说明                                         |
| :------------ | :------------------------------------------- |
| 服务器公网 IP | `47.101.138.102`                           |
| SSH 端口      | `52222`                                    |
| 用户名        | `yourname`（替换为管理员分配的个人用户名） |
| 初始密码      | `联系负责人获取`                           |

### 首次连通性测试

在**个人电脑**打开 PowerShell（Windows）或终端（macOS / Linux），运行以下命令测试连通性（此直接命令仅用于首次测试，日常登录推荐下方配置 SSH Config 别名）：

```bash
ssh -p 52222 yourname@47.101.138.102
```

初次连接时请向管理员核对服务器密码，确认后输入完整的 `yes`；

出现 password 提示时输入个人密码（输入过程中不显示字符），按回车提交。

首次登录**服务器**后建议执行 `passwd` 修改初始密码；

普通用户无 `sudo`；

退出服务器终端执行 `exit`。

### 配置 SSH Config 别名

在**个人电脑**的 `~/.ssh/config`（Windows 为 `C:\Users\<个人电脑用户名>\.ssh\config`）中添加以下配置：

```text
# 实验室 5 号机（Host 别名可自定义，yourname 替换为服务器用户名）
Host eipl05
    HostName 47.101.138.102
    Port 52222
    User yourname
```

保存后，在**个人电脑**终端直接执行 `ssh eipl05` 即可登录服务器，后续文件传输也可直接使用 `eipl05` 别名。

### VS Code 远程连接

在**个人电脑** VS Code 中安装 **Remote - SSH** 扩展后，直接在远程主机列表中选择 `eipl05` 连接（系统类型选择 `Linux` 并输入服务器密码），打开 `~/data` 下的项目目录即可开发。

## 2. 个人目录与数据盘

| 路径                        | 所在磁盘与用途                                                                                                |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------ |
| `~` 或 `/home/yourname` | **固态系统盘（SSD）**，适合存放个人配置文件与轻量代码                                                   |
| `~/data`                  | **机械数据盘（HDD）入口**，软链接指向 `/data/personal/yourname`，用于存放大数据集、模型权重与实验结果 |
| `~/.conda/envs`           | 个人 Conda 虚拟环境默认位置（安装包缓存自动共享 `/opt/miniconda3/pkgs`）                                    |

首次登录服务器后，可先检查 `~/data` 软链接并建立常用目录：

```bash
ls -ld ~/data
readlink -f ~/data
df -h ~/data
mkdir -p ~/data/{projects,datasets,models,runs}
```

正常情况下，`~/data` 应解析为 `/data/personal/自己的用户名`。若目录不存在或无法访问，请联系管理员处理，切勿删除或替换 `~/data` 软链接。

- 大数据集、模型权重和训练输出请存放在 `~/data` 下，避免占满系统盘。
- 个人数据目录对其他普通成员隔离，管理员可维护；整盘空间由大家共享，未设置个人容量配额，且数据盘不提供自动备份。

## 3. Conda 环境使用

服务器已全局安装 Miniconda（`/opt/miniconda3`），且系统已自动将 Conda 初始化配置写入用户的 `~/.bashrc`（默认关闭 `base` 自动激活，即 `auto_activate_base: false`）。登录服务器后**无需手动执行 `source` 或 `conda init`**，可直接使用 `conda` 命令创建和管理自己的环境。

### 创建与使用个人环境（推荐）

```bash
# 查看 Conda 版本与已有环境
conda --version
conda env list

# 创建个人独立环境（myproject 替换为自己的项目名，默认位于 ~/.conda/envs/myproject）
conda create -n myproject python=3.10 -y

# 激活个人环境
conda activate myproject

# 退出当前环境
conda deactivate
```

环境使用注意事项：

- 安装依赖前请先 `conda activate myproject` 进入个人环境，再执行 `conda install` 或 `python -m pip install ...`；不要向公共 `base` 或公共环境安装包。
- 若环境体积较大、希望存放在机械数据盘，可使用 `-p` 指定路径创建：`conda create -p "$HOME/data/envs/myproject" python=3.10 -y`，并通过 `conda activate "$HOME/data/envs/myproject"` 激活。
- 服务器每周日凌晨自动清理共享包缓存 `/opt/miniconda3/pkgs`，并维护 `~/.bashrc` 中带 `managed` 标记的 `# >>> conda initialize ... <<<` 代码块；个人自定义配置请写在该代码块之外。

### 附：公共测试环境说明

服务器另预置了一个只读公共环境 `/opt/miniconda3/envs/pytorch-py310`，已完成本机 RTX 3090 GPU 与 CUDA 可用性验证，仅作快速测试使用（正式开发请创建个人环境）：

| 项目                               | 版本或路径                                           |
| :--------------------------------- | :--------------------------------------------------- |
| 公共环境路径                       | `/opt/miniconda3/envs/pytorch-py310`               |
| Python                             | `3.10.22`                                          |
| PyTorch / torchvision / torchaudio | `2.9.1+cu126` / `0.24.1+cu126` / `2.9.1+cu126` |

快速验证命令：

```bash
conda activate /opt/miniconda3/envs/pytorch-py310
python -c "import torch; print(torch.__version__, 'CUDA:', torch.cuda.is_available(), torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU')"
```

## 4. 上传与同步文件

以下命令均在**个人电脑**的终端中运行（请勿在已登录的服务器终端内执行）。示例路径中以“**个人电脑**”表示本地文件或目录，以“**服务器**”表示远程文件或目录，方便区分传输方向。

### 4.1 使用 scp 传输（基础文件与文件夹拷贝）

未配置 SSH 别名时，注意 `scp` 指定端口的参数为大写 `-P 52222`，传输文件夹需加 `-r`。

**个人电脑 → 服务器（上传）：**

```bash
# 上传单个文件：个人电脑 -> 服务器
scp -P 52222 ./个人电脑文件.zip yourname@47.101.138.102:~/data/服务器目录/

# 上传整个文件夹（加 -r）：个人电脑 -> 服务器
scp -P 52222 -r ./个人电脑文件夹 yourname@47.101.138.102:~/data/服务器目录/

# 若已配置 SSH 别名 eipl05，可简写为：
scp ./个人电脑文件.zip eipl05:~/data/服务器目录/
scp -r ./个人电脑文件夹 eipl05:~/data/服务器目录/
```

**服务器 → 个人电脑（下载）：**

```bash
# 下载单个文件：服务器 -> 个人电脑
scp -P 52222 yourname@47.101.138.102:~/data/服务器目录/服务器文件.zip ./个人电脑目录/

# 下载整个文件夹（加 -r）：服务器 -> 个人电脑
scp -P 52222 -r yourname@47.101.138.102:~/data/服务器文件夹 ./个人电脑目录/

# 若已配置 SSH 别名 eipl05，可简写为：
scp eipl05:~/data/服务器目录/服务器文件.zip ./个人电脑目录/
scp -r eipl05:~/data/服务器文件夹 ./个人电脑目录/
```

### 4.2 使用 rsync 同步（带进度显示与断点续传）

`rsync` 支持增量同步（仅传输有变动的文件）、断点续传与实时进度显示，推荐用于大文件、数据集和代码目录同步（macOS / Linux 终端自带，Windows 个人电脑可在 WSL 或 Git Bash 中使用）。常用参数 `-avP`：`-a` 归档保留目录结构与属性，`-v` 输出同步明细，`-P` 实时显示传输进度并支持断点续传。

**个人电脑 → 服务器（同步上传）：**

```bash
# 同步单个文件（显示进度）：个人电脑 -> 服务器
rsync -avP -e 'ssh -p 52222' ./个人电脑文件.tar yourname@47.101.138.102:~/data/服务器目录/

# 同步整个文件夹（显示进度）：个人电脑 -> 服务器
rsync -avP -e 'ssh -p 52222' ./个人电脑文件夹 yourname@47.101.138.102:~/data/服务器目录/

# 若已配置 SSH 别名 eipl05，可省略 -e 'ssh -p 52222'：
rsync -avP ./个人电脑文件.tar eipl05:~/data/服务器目录/
rsync -avP ./个人电脑文件夹 eipl05:~/data/服务器目录/
```

**服务器 → 个人电脑（同步下载）：**

```bash
# 同步单个文件（显示进度）：服务器 -> 个人电脑
rsync -avP -e 'ssh -p 52222' yourname@47.101.138.102:~/data/服务器目录/服务器文件.pt ./个人电脑目录/

# 同步整个文件夹（显示进度）：服务器 -> 个人电脑
rsync -avP -e 'ssh -p 52222' yourname@47.101.138.102:~/data/服务器文件夹 ./个人电脑目录/

# 若已配置 SSH 别名 eipl05，可省略 -e 'ssh -p 52222'：
rsync -avP eipl05:~/data/服务器目录/服务器文件.pt ./个人电脑目录/
rsync -avP eipl05:~/data/服务器文件夹 ./个人电脑目录/
```

> **提示（`rsync` 源文件夹末尾斜杠 `/` 的区别）**
>
> - 源文件夹末尾**不加 `/`**（如 `./个人电脑文件夹`）：会在目标下同步生成整个文件夹（结果为 `~/data/服务器目录/个人电脑文件夹/...`）。
> - 源文件夹末尾**加 `/`**（如 `./个人电脑文件夹/`）：只将该文件夹**内部的内容**同步到目标下（结果为 `~/data/服务器目录/...`）。

也可在**个人电脑**上使用支持 SFTP 的图形客户端，填写相同的服务器 IP、端口 `52222`、用户名与个人密码进行文件传输。

## 5. 常见问题

- **Permission denied (publickey)**：在个人电脑终端尝试 `ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password -p 52222 yourname@47.101.138.102`；仍失败请联系管理员检查账户和 SSH 策略，不要发送密码明文。
- **忘记密码**：联系负责人重置个人服务器密码。
- **`conda` 命令不可用或权限异常**：在服务器执行 `echo $SHELL` 确认当前 Shell 为 Bash（若不是可输入 `bash` 切换），并执行 `id` 检查是否包含 `conda` 组；新加入组后重新登录服务器生效，仍有问题联系管理员。
- **查看显卡与显存占用**：在服务器运行 `nvitop` 或 `nvidia-smi` 查看显存和任务状态，多人共用显卡请协调使用。
- **查看磁盘空间**：在服务器运行 `df -h ~/data` 查看数据盘整体剩余空间，`du -sh ~/data/*` 查看个人各目录占用。
