热更新分为 4 种情况：
- 策划配置表
- sproto 协议
- orm schema
- 代码

热更只针对于进程启动后的服务，服务启动后执行热更的代码。热更后启动的服务依赖热更包里附带的新代码。

## 热更包配置

```lua
return {
    desc = "本次热更新的描述",
    checksum = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    gitsha_base = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    gitsha_update = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    time = "2021-01-01 00:00:00",
    update_files = {
        "lualib/xxx.lua", -- 路径都是基于工程根目录的相对路径
        "lualib/yyy.lua",
        "service/xxx.lua",
        "service/yyy.lua",
    },
    reload_res = true, -- 是否重载策划配置表
    reload_sproto = true, -- 是否重载 sproto 协议
    reload_orm_schema = true, -- 是否重载 orm schema
    clearcache = true, -- 是否 Clear lua code cache
    code_files = {
        "code1.lua", -- 热更代码，一个文件对应一类服务。没有路径，只能是当前目录下的文件
        "code2.lua",
    },
}
```

- checksum 为 update_files 和 code_files 的 md5 值，用于校验热更包，打出热更包时自动计算。
- time 为热更包出包时间。
- gitsha_base 底包的 git commit， 用于日志。
- gitsha_update 为热更包出包时的 git commit，所以需要先 commit 再打出热更包。gitsha 不做校验，只用于日志，方便根据 git commit 重新打包。

## 策划配置表热更

采用 sharetable.query 的方式热更策划配置表。
工具会自动根据 update_files 中是否有 `cfg/` 目录来设置 reload_res 的值。
只有策划配表热更的热更包， clearcache 不需要为 true。

## sproto 协议热更

协议的热更一般会伴随着代码热更，流程是先替换协议文件，再重载协议，再热更代码。协议文件的路径为 `proto/sproto.spb` 。
工具会自动根据 update_files 中是否有 `sproto/` 目录来设置 reload_sproto 的值。
只有 sproto 协议热更的热更包， clearcache 不需要为 true。

## orm schema 热更

orm schema 热更一般会伴随着代码热更，流程是先替换 schema 文件，再重载 schema，再热更代码。
orm schema 热更只允许新增字段，不允许删除和修改字段。
reload_orm_schema 为 true 时， clearcache 必须为 true，因为 orm schema 也是一个 lua 代码文件 `lualib/orm/schema.lua` 。
工具会自动根据 update_files 中是否有 `lualib/orm/schema.lua` 来设置 reload_orm_schema 的值。

## 代码热更

代码热更采用 inject 的方式执行，只进行小范围的代码替换。当热更包中的 clearcache 为 true 时，会 Clear lua code cache。
工具会自动根据是否有 update_files 来设置 clearcache 的值，会排除 `proto/` 和 `res/` 目录下的文件。
当有 code_files 时，也需要有对应修复问题后的 update_files。旧服务会执行 code_files 中的代码，新服务启动时会执行 update_files 中的代码，因为已经 clearcache 了。
这样简化了代码热更的流程，当进程重启后，都是使用的新代码。

## 热更新工具

```
./tools/hotfix.sh -h
Hotfix Tool - 热更新配置管理工具

Usage: hotfix.sh <command> [options]

Commands:
  refresh <hotfix_dir>    刷新热更包配置文件的 time 和 checksum
                          hotfix_dir: 热更包目录路径（相对于工程根目录）
                          例如: hotfix/20260120-patch1

Options:
  -h, --help             显示帮助信息

Examples:
  ./tools/hotfix.sh refresh hotfix/20260120-patch1
  ./tools/hotfix.sh -h

Description:
  refresh 命令会自动计算热更包中所有文件的 checksum，并更新配置文件中的
  time 和 checksum 字段。计算 checksum 时会包含：
  - config.update_files 中列出的所有文件
  - config.code_files 中列出的所有代码文件
```

暂时只实现了 `refresh` 命令来刷新 `checksum` 值，后续还需要实现打包压缩，上传解压，指令执行等功能。

```
./tools/hotfix.sh refresh hotfix/20260120-patch1
```

刷新完 `checksum` 之后，可以在 gm 后台执行 `hotfix` 指令，传入的参数就是 `hotfix/20260120-patch1` 。