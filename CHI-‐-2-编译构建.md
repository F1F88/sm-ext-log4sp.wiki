## 环境依赖

1. 创建一个目录存放项目文件和依赖资源

    ```shell
    mkdir -p alliedmodders & cd alliedmodders
    ```

2. 下载并安装 AMBuild （用于编译）

    ```shell
    git clone https://github.com/alliedmodders/ambuild
    pip install ./ambuild 
    ```
    
    > 章节 <1 常见问题> 中有此错误的解决方案： "error: externally-managed-environment"

3. 下载 sourcemod 和本项目

    ```shell
    git clone --recursive https://github.com/alliedmodders/sourcemod -b 1.12-dev
    git clone https://gitclone.com/github.com/F1F88/sm-ext-log4sp.git
    ```

## Linux 编译

```shell
mkdir -p sm-ext-log4sp/build && cd sm-ext-log4sp/build
python3 ../configure.py --enable-optimize --sm-path ../../sourcemod
ambuild
```

## Windows Build

Todo