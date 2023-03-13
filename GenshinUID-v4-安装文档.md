# ⚙️[GenshinUID-v4](https://github.com/KimigaiiWuyi/GenshinUID) - 安装文档

## 导出v3数据（可选）

1. 使用`gs更新`升级到最新版本
2. 使用命令`导出v3数据`（需要Bot的SU权限）
3. 备份{Bot目录}/data/GenshinUID这个文件夹

## 安装v4

根据自己的Bot选择安装教程

### [NoneBot2](https://github.com/nonebot/nonebot2)

需要配置好`.env`文件（SUPERUSER等），不过多赘述

#### 1. 安装插件（v4-nonebot2）

1. cd至插件文件夹内，一般位于`{Bot目录}/src/plugins`下
2. 输入安装命令（前提安装过git）

```sh
git clone -b v4-nonebot2 https://ghproxy.com/https://github.com/KimigaiiWuyi/GenshinUID.git --depth=1 --single-branch
```

3. 回到{Bot目录}下，使用命令`nb run`启动Bot

#### 2.安装Core（**自动**安装模式）

**以下命令均需要Bot的SU权限**

1. 确保Bot正常启动，使用命令`gs一键安装`（需要Bot的SU权限）
2. 等待安装完成后使用命令`启动core`

#### 2.安装Core（**手动**安装模式，可以参考[gsuid_core](https://github.com/Genshin-bots/gsuid_core)的readme）

**以下命令均需要Bot的SU权限**

1. 在{Bot目录}的上级（例如你的bot目录为./~/nb2,则cd至./~处）
2. 输入安装core命令（前提安装过git）

```sh
git clone https://ghproxy.com/https://github.com/Genshin-bots/gsuid-core.git --depth=1 --single-branch
```

3. cd进入gsuid_core文件夹，执行`pip install poetry`
4. 执行`poetry install`安装依赖
5. 安装所需插件

```sh
# 安装v4 GenshinUID
cd gsuid_core
cd plugins
git clone -b v4 https://ghproxy.com/https://github.com/KimigaiiWuyi/GenshinUID.git --depth=1 --single-branch
```

## 启动v4

### 手动启动

1. 在gsuid_core文件夹内`poetry run python core.py`
2. 在Bot文件夹内`nb run`

### 自动启动

暂不可用

## 导入v3数据（可选）

**如果自动安装的话，{Core目录}应该位于{Bot目录}的上级**

1. 将【导出v3数据】中第三步的文件夹，拷贝到{Core目录}/data/GenshinUID内
2. 删除该文件夹内`config.json`文件（如有需要可以备份）
3. 使用命令`导入v3数据`（需要Bot的SU权限）

