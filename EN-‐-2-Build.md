## Requirements

```shell
# Install requirements
mkdir -p alliedmodders & cd alliedmodders

# Download AMBuild （for build log4sp）
git clone https://github.com/alliedmodders/ambuild
# Install AMBuild
# Direct installation may report an error "error: externally-managed-environment"
# Solutions refer to < FAQ >
# pip install ./ambuild  

# Download sourcemod
# To build version sm-1.12, remove "-b 1.11-dev"
git clone --recursive https://github.com/alliedmodders/sourcemod -b 1.11-dev
```

## Linux Build

```shell
# Download log4sp
git clone https://gitclone.com/github.com/F1F88/sm-ext-log4sp.git

mkdir -p sm-ext-log4sp/build & cd sm-ext-log4sp/build

# Replace $SOURCEMOD_HOME with your Sourcemod environment variable or path
# e.g. "~/sourcemod"
python3 ../configure.py --enable-optimize --sm-path $SOURCEMOD_HOME
ambuild
```

## Windows

Todo