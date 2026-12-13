# 公开前检查清单（两清 / LiangQing）

> 目标：把仓库从私有改成公开时，不泄露作者本人的 NAS 与设备信息。
> 本文件是「还差什么」的名单；做完一项就在后面打勾。

## 一、已完成（工作区，r978）

| 项 | 原值 → 现值 | 落点 |
|---|---|---|
| NAS 默认地址 | `http://192.168.6.110:5005` → `http://192.168.1.10:5005` | `NasPreferences.kt` `DEFAULT_ENDPOINT` |
| NAS 默认备份路径 | `网盘备份/手机/diting/diting相册备份` → `网盘备份/手机/demo/demo相册备份` | `NasPreferences.kt` `DEFAULT_PHOTOS_PATH` |
| NAS 账号 | `13689098019` → `13800000000` | 测试 11 个文件 + 文档 |
| 共享名 | `sata11-13689098019` → `sata11-13800000000` | 测试 + 文档 |
| 局域网 IP | `192.168.6.110 / .189 / .232 / .73` → `192.168.1.10 / .20 / .21 / .22` | 测试、文档、`AndroidManifest.xml` 注释 |

- 共改 **35 个文件**，只替换值，不增删行（`git diff --numstat` 前后行数相等）。
- 验证：`:app:testDebugUnitTest` → **1791 条 / 0 失败 / 0 error / 8 skipped**，日志 `.shots/test-scrub.log`。

## 二、公开前必须做

| # | 事 | 为什么 | 怎么做 |
|---|---|---|---|
| 1 | **重写历史里的旧值** | 工作区干净了，但 7 笔旧提交里仍有真实 IP / 账号 | `git filter-repo --replace-text` 用替换表（IP、账号、`diting`），再强推 |
| 2 | **把 28 MB 的 APK 去掉** | `app/release/TabulaV3.3.3.apk` 被跟踪，二进制里也有旧字符串；GitHub 单文件上限 100 MB、推荐 50 MB | 从索引与历史移除，改放 GitHub Releases；`app/release/` 加进 `.gitignore` |
| 3 | **换仓库还是原地公开** | 重写历史会改掉全部 SHA，任何已克隆的副本都失效 | 二选一：① 原地重写 + 强推（本地还有 fork 备份）；② 新建空仓库，只推一个整理过的 `master` |
| 4 | **人眼过一遍文档** | `docs/` 与 `.workbuddy/memory/` 里有设备名、内网拓扑、排查记录 | 逐篇扫「这是什么设备 / 连的哪台机」，不需要的删掉 |

## 三、需要判断，不必马上改

| 项 | 说明 |
|---|---|
| `LICENSE` 与 README 里的 `2922147939@qq.com` | 是**上游作者**对外公布的联系方式，不是你的。LICENSE 要求原样保留，别删 |
| 上游作者、仓库地址 | 已写在 README 顶部「衍生作品声明」，符合原协议第 2 条，保留 |
| 私有数据之外的弱信息 | 设备型号（小米 14 / `23127PN0CC`）、LAN 网关等出现在文档里；不指向你个人时可留 |
| `.gitignore` 是否覆盖产物 | 已忽略 `.shots/`、`build/`、`local.properties`；`/app/release/` 需补 |

## 四、判定标准

- `git grep` 与 `git log -S` 都搜不到真实 IP / 账号 / `diting`；
- 仓库里没有任何 `*.apk` / `*.aab` / keystore；
- 克隆一份到临时目录，`./gradlew :app:testDebugUnitTest` 仍然全绿。
