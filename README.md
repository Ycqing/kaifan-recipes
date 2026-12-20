# 开饭 · 双语公共菜谱库

这里仅存放可公开的菜谱数据。应用只在用户开启「设置 → 菜谱更新 → 自动更新菜谱」后检查更新。当前为试做草稿库。配方由项目自行编写，参考网页与视频归各自作者所有。使用者需自行核对过敏原和食材熟度。

- [版本清单](https://raw.githubusercontent.com/Ycqing/kaifan-recipes/main/manifest.json) 记录格式版本 schemaVersion、递增的菜谱包版本 catalogVersion 和菜品数 count。
- 每次发布的完整双语快照位于 `releases/<catalogVersion>.json`。例 [第 1 版](https://raw.githubusercontent.com/Ycqing/kaifan-recipes/main/releases/1.json)。旧快照保留，发现问题时在下一版更正。
- 数据与应用版本独立。只为数据升级时无需重新打包 APK。未联网或下载失败时沿用已通过校验的本地版本。

## 给其他会话的任务说明

以下内容可直接作为新会话的指令。请在开饭 APP 工程目录执行。

> 阅读《菜谱采集与发布规则.md》。为开饭增加【填写菜名、类别或数量】。先核对线上版本与本地菜库，再逐道检索来源、核实用量与安全提示，写入本地双语公共菜库。遵循下面的数据格式和发布步骤。仅同步已获授权公开的公共菜谱，保留个人内容在设备上。完成后报告新增与跳过的菜品、来源、版本号、校验结果、远端提交及仍需试做的问题。

## 一、检索与编辑

1. 从本地 src/domain/recipes.json 和线上最新版比对菜名、别名、食材、做法。异名同菜补别名，工艺有实质差别再新建。缺菜名时优先家常、常用食材、短步骤和现有分类缺口。
2. 每道菜至少核对两份独立、可访问的资料，优先专业厨师、烹饪学校、成熟食谱出版物或品牌的明确烹调说明。记录主参考链接到 source，第二个链接及差异写在采集报告里。不要虚构出处或把搜索结果页当来源。找不到足够证据时暂缓发布。
3. 按相同份数换算后比较主料、盐和酱油、面水比例、火力、时间。注明器具、净重、生熟状态、食材大小和切法。不要把毫升当作克，不确定密度时保留原计量单位。调料写成可称量的克或毫升，并在文字中给出分配比例。范围是可接受口味区间，不适用于安全温度和精密烘焙比例。
4. 初学者应可直接照做。先准备食材，再准备调料，再依次写下锅、翻炒或焖煮、判断熟度、关火出锅。每步一个主要动作，附火候、计时起点、秒数、完成判据和必要的补救方法。没有可靠固定时间则设 0，并写清看包装或状态。
5. 涉及生肉、蛋、海鲜、米饭复热时，查阅适用地区的食品安全机构资料。例如 [FoodSafety.gov 温度表](https://www.foodsafety.gov/food-safety-charts/safe-minimum-internal-temperatures)。注明生熟分离、测温位置、最低温度和适用静置时间。不能只靠倒计时、颜色或浮起判断。不得把含肉汤、动物油或鱼露的菜误标纯植物。
6. 自己组织语言，不复制受保护的整段配方、照片或视频。外链只放公开且匹配的做法，核实作者、菜名和可打开性。视频缺失可用 null。去掉跟踪参数、账号令牌和邀请信息，绝不把个人链接偏好、私房菜、照片、设备日志、密钥、APK 或应用源码提交到本仓库。
7. 中英文的份数、数值、火力和顺序必须一致。未实际试做的版本保留 draft。发布报告要区分桌面校验、实物试做与无法确认的项目。

## 二、本地数据约定

以 src/domain/recipes.json 的 egg-rice 为结构示例。所有双语字段按中文、英文排列。首版沿用既有 22 份草稿，其中部分为原创草稿，来源待补；新增菜必须有主参考来源。

| 字段 | 填写要求 |
| --- | --- |
| id / revision / image | 稳定小写英文 ID，单菜版本从 1 开始。修订递增 revision。没有已授权配图用 -1，不复用不相关图片 |
| name / aliases / tags | 中英菜名、地域别称、拼音与首字母、展示标签 |
| diet / staple / taste | meat、seafood、egg、plant；rice、noodle、side；mild、savory、sweet、spicy |
| baseServings / mins | 基准份数通常为 2，预计总分钟数含备菜 |
| ingredients | 每项写 food、qty、max、unit、optional、role。必需项 optional 为 false。主辅食材用 main，调料用 seasoning。用量固定时 max 等于 qty。单位用现有字典 |
| prep | 选材、解冻、洗切、容器和事先准备的水量 |
| seasoningPrep | 分开量取调料，说明哪些腌制、哪些调汁、何时添加。无需调料时明确写明。例 生抽 16 ml 分成两份，8 ml 腌肉，8 ml 出锅前拌入 |
| steps | 依序提供唯一 id、双语 name、heat、action、cue 和整数 sec，范围 0 到 86400 |
| source / safety / video | HTTPS 主来源，安全资料引用 sources 里的键，视频为网页链接或受支持的视频应用地址。优先可跨端打开的 HTTPS 链接 |

新增原料先加入 foods，按中英文和可选别名排列，再放入 groups 中恰好一个组。保留旧 ID、七组顺序和单位定义，不能复用 ID 换成另一种食材。调料克数和容差始终在 ingredients 维护，避免在说明中写死变更份数后不再正确的数字。

## 三、同步步骤

1. APP 工程目录为 kaifan。相邻目录 kaifan-recipes 是独立公开仓库。第一次可在 APP 目录执行 `git clone https://github.com/Ycqing/kaifan-recipes.git ../kaifan-recipes`。自定义位置可设置 KAIFAN_RECIPES_DIR。
2. 在未修改前检查 `git -C ../kaifan-recipes status --short`，干净时运行 `git -C ../kaifan-recipes pull --ff-only`。比较 manifest.json 与本地版本。如果远端更高，先合并远端快照，保留本地未发布修改。不得覆盖其他会话的新数据。
3. 修改 APP 的 src/domain/recipes.json，全库 catalogVersion 在最高版上加 1。运行 `npm run recipes:check` 和 `npm test`。检查新菜的中英文展示、备菜、调料、倍量、步骤、搜索和视频。再执行 `npm run recipes:prepare` 生成本地公开快照。
4. 在有公开发布授权时运行 `npm run recipes:publish`。脚本只提交 README.md、manifest.json 和指定发布快照。推送被拒绝时先检查远端，禁止强推。未获授权或网络失败时保留本地工作，明确说明未完成的发布环节。
5. 核实 main 的提交哈希一致，匿名重新读取清单和对应快照，对比版本、数量及内容。GitHub 原始文件缓存可能有延迟。只有远端核实成功后才报告已同步。
