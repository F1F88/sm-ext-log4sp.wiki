## Environmental requirements

```shell
# Creating a working folder
mkdir -p alliedmodders & cd alliedmodders

# Download AMBuild （for build log4sp）
git clone https://github.com/alliedmodders/ambuild
# Install AMBuild
pip install ./ambuild  
# note: Direct installation may encounter "error: externally-managed-environment"
# solution: refer to < 1 FAQ >

# Download sourcemod
git clone --recursive https://github.com/alliedmodders/sourcemod -b 1.11-dev
# To build version sm-1.12, remove "-b 1.11-dev"
```

## Linux Build

```shell
# Download log4sp
git clone https://gitclone.com/github.com/F1F88/sm-ext-log4sp.git

mkdir -p sm-ext-log4sp/build & cd sm-ext-log4sp/build

# If the download requirements sourcemod is stored in a different path, remember to change '../../sourcemod'
python3 ../configure.py --enable-optimize --sm-path ../../sourcemod

ambuild
```

## Windows Build

Todo