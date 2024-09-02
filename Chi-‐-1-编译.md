## 依赖

```shell
# 下载依赖
mkdir -p alliedmodders & cd alliedmodders

# 下载 AMBuild （用于编译项目）
git clone https://github.com/alliedmodders/ambuild
# 安装 AMBuild，使用如下指令直接安装可能会提示 "error: externally-managed-environment"
# 解决方案参考 常见问题 篇章
# pip install ./ambuild  

# 下载 sourcemod （编译项目时所需的依赖）
# 如需构建 sm-1.12 版本，可以去掉 "-b 1.11-dev"
git clone --recursive https://github.com/alliedmodders/sourcemod -b 1.11-dev
```

## Linux Build

```shell
# 下载项目 log4sp
git clone https://gitclone.com/github.com/F1F88/sm-ext-log4sp.git

# 准备 Build 文件夹
mkdir -p sm-ext-log4sp/build & cd sm-ext-log4sp/build

# 记得把 $SOURCEMOD_HOME 替换为你的 sourcemod 环境变量或路径. 如 "~/sourcemod"
python3 ../configure.py --enable-optimize --sm-path $SOURCEMOD_HOME

# 执行 Build
ambuild
```

## Windows Build

Todo