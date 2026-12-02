# Padavan-build

小米路由器青春版（MI-NANO / MT7628 / 16MB NOR / 64MB RAM）的 Padavan 固件自动编译仓库。

仓库里只有一个文件 `.github/workflows/build-padavan.yml`，源码和工具链都在运行时拉取，不存副本。

## 怎么出固件

1. 进 Actions → `Build MI-NANO (padavan-ng)` → 右上角 **Run workflow** → 分支选 `master`
2. 等 10~20 分钟（首次拉容器和工具链慢，后面会快）
3. 产物两份：
   - **Releases**：tag 为 `mi-nano-<日期>-<run号>`，直接下 `.trx` 刷机
   - **Artifacts**：`MI-NANO-<日期>-success` 是固件，`build-log-<日期>-success` 是完整编译日志（出问题先看这个）

注意：本仓库只挂了 `workflow_dispatch`，**不点按钮不会编译，也不会发版**。

## 固件口径

- 源码上游：`TW641/padavan-ng` 的 `master`（3.4 树，目前仍在维护）
- 编译环境：预构建容器 `registry.gitlab.com/hadzhioglu/padavan-ng`，跑在 `ubuntu-24.04`
- 交叉工具链：从 GitLab packages 拉 `toolchain.tzst` 解到 `padavan-ng/toolchain/`
- 机型模板：`trunk/configs/templates/xiaomi/mi-nano.config`

相对模板的改动只有三处：

- 关掉 `CIFS`、`TCPDUMP`（16MB flash 和 64MB 内存用不上）
- 语言只留简体中文，其他语种全部关闭
- 其余插件开关保持模板默认（基本全关，纯上网用途）

保留 `CONFIG_FIRMWARE_INCLUDE_SHORTCUT_FE=y`，MT7628 的吞吐全靠这个硬件快转，不要关。

## 刷机

- 后台「系统管理 → 固件升级」上传 `.trx`，或走 U-Boot 恢复模式
- 从其他固件（包括官方、老 Padavan）过来时，建议不要保留配置
- 固件约 5~7MB，16MB flash 剩下十几 MB 给 Storage 分区

## 想改就改这里

| 需求 | 改哪里 |
| --- | --- |
| 换机型/加机型 | `Select MI-NANO config` 步骤里的 `cp configs/templates/...` 路径和 job 名，模板在 `padavan-ng/trunk/configs/templates/` 下 |
| 加或减功能插件 | `Select MI-NANO config` 步骤里的 `sed` 清单 |
| 换上游分支 | `env.SOURCE_REPO` / `env.SOURCE_BRANCH` |
| 改 Release 命名 | `Publish release` 步骤的 `tag` / `name` |

## 相关仓库

- `huierwsh/padavan`：小睿 M1（RT-N56UB1-M1 / MT7621 / 4.4 内核 / 32MB NOR）的固件流水线，是另一个独立项目，不要和本仓库混
- `TW641/padavan-ng`：本仓库固件源码的上游
