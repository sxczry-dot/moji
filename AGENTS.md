# 默记 (Moji) — AI Agent 工作手册

个人自用的离线安卓自动记账 App。本文档给接手此仓库的 AI 代理看，目标是 5 分钟内建立正确认知，避免踩坑与回归。

## 项目速览

- 仓库：`C:\Users\sxczry\publish_work\moji`（git remote `sxczry-dot/moji`）
- 形态：单模块 Android 应用（`app/`），Kotlin + Jetpack Compose + Room
- 当前版本：**v5.7 / versionCode 153**（版本号只改 `app/build.gradle.kts`，设置页版本号读 `BuildConfig.VERSION_NAME`）
- 数据：仅本地，**无 INTERNET 权限**，零第三方 SDK；备份/恢复走用户自选的本地文件（SAF）
- 目标用户只有作者本人，1 台手机，覆盖安装即升级

## 技术栈与工具链

- minSdk 26 / targetSdk 35 / compileSdk 35，buildToolsVersion 34.0.0
- Gradle 8.13（项目自带 wrapper）、AGP 8.13.2、Kotlin 2.3.21、KSP 2.3.14
- Room v7，DB 名 `autobook.db`；schema 导出到 `app/src/test/assets/com.autobook.app.data.AppDatabase/`（5/6/7.json 随仓库提交）

## 构建 / 测试命令（Windows）

```bat
set JAVA_HOME=C:\Users\sxczry\AndroidDev\jdk
set ANDROID_HOME=C:\Users\sxczry\android-dev\sdk
cd C:\Users\sxczry\publish_work\moji
.\gradlew.bat testDebugUnitTest --no-daemon
.\gradlew.bat lintDebug --no-daemon
.\gradlew.bat assembleRelease --no-daemon
```

- **必须用项目 `gradlew.bat`**：系统 `AndroidDev\gradle\bin\gradle.bat` 是 8.9，与 AGP 8.13 不兼容会报 `version-check` 失败。
- 测试工作目录是 `app/`；测试共 22 个文件约 194 个用例，全 JVM（JUnit4 + Robolectric）。

## 发布流程（每次改动收尾都要做）

1. 改 `app/build.gradle.kts`：`versionCode` +1、`versionName` +0.1
2. 全量 `testDebugUnitTest` + `lintDebug` 全绿
3. `assembleRelease` → `app/build/outputs/apk/release/app-release.apk`
4. **签名校验**（必须与手机已装一致，否则覆盖安装失败）：
   `apksigner verify --print-certs`，期望 SHA-256 = `3ad631a786f708648439d3ff002fcfc7ca7f334ebfa53d03e1bcf8038618efac`
   （release 故意使用 debug 签名，**不要改成正式 keystore**；`keystore.properties` 是历史遗留）
5. 复制 APK 到 `C:\Users\sxczry\Desktop\个人软件\默记-vX.Y.apk` 和仓库 `安装包\默记-vX.Y.apk`
6. `git add -A && git commit && git push origin main`
7. `gh release create vX.Y "安装包/默记-vX.Y.apk#app-release.apk" --repo sxczry-dot/moji --title ... --notes-file ...`

## 包结构（`app/src/main/java/com/autobook/app/`）

| 目录 | 职责 |
|---|---|
| `data/` | `Transaction` 实体、`TransactionDao`、`TransactionRepository`、`AppDatabase`(v7)、`Categories`、`CsvCodec`、`BackupCodec`、`DedupChecker` |
| `parser/` | `SmsParser`（银行短信）、`NotificationParser`（微信/支付宝/云闪付/京东/银行推送）、`ParseRules`（所有关键词/词表单一数据源）、`ParsedResult` |
| `service/` | `TransactionSaver`（入账核心：判重/退款/合并/核销/写日志）、`NotificationListenerService`、`SmsReceiver`、`RecurringManager`、`BillReminder`、`AutoBackup`、`MonthSync`、`ServiceGuard`/`GuardReceiver`/`GuardWorker`、`BootReceiver` |
| `ui/` | `MainActivity`（锁屏覆盖层）、`MainScreen`、`TransactionDialog`、`LockScreen`、`list/`（明细 tab：`TransactionListScreen` + `ListParts`）、`stats/`（`StatsScreen`+`StatsCards`、`StatsCalculator`、`CalendarView`、`DrillDownDialog`）、`settings/`（`SettingsScreen`+`SettingsParts` 与各弹窗）、`charts/Charts.kt` |
| `util/` | `AppSettings`（SharedPreferences 全部设置/JSON 存储）、`TradeTimeParser`、`RefNoParser`、`BillDueParser`、`RecurringDetector`、`RecurringNext`、`Permissions`、`TimeUtils`、`MonthCardImage` |
| `viewmodel/` | `MainViewModel`（月/账本/主题状态 + 一次性事件 `post*`/`consume*`） |
| `widget/` | 桌面小组件 `BudgetWidgetProvider`、`QuickAddWidgetProvider` |

## 必须知道的领域规则

- 金额 `Double`，epsilon = `0.02`；`Transaction.AMOUNT_EPSILON`。
- **两个时间戳**：`timestamp`（绝对时刻，判重用）+ `localTimestamp`（墙钟时间，按月归类/展示/导出只能用 `localTime()`）。**编辑交易改时间时必须同时 `localTimestamp = timestamp`**。
- `source` 渠道：`短信`/`微信`/`支付宝`/`云闪付`/`京东`/`银行名`/`周期`/`手动`/`导入`；商户名为空时入库兜底 `source`。
- 标签 `tags`：`退款` / `退款关联` / `双渠道`（空格分隔）。
- 退款净口径：`Transaction.isRefund()`、`refundSum()`；统计与年报收入统计不含退款。
- `balanceAfter`：银行短信"余额"快照，0 表示无；余额对账用。
- 分类：10 大类平铺（无子分类）；`CategoryClassifier` 按 `ParseRules.categoryRules` 匹配；手动编辑会学习"商户→分类"。

## 解析器铁律

- 所有关键词词表都在 `parser/ParseRules.kt`，**新增词条只改这里**，两个通道共用。
- 短信通道流程：验证码→理财/营销/汇总词拦截→方向判断（强支出词优先，`向[你您]转账`/`收到…转账` 为收入）→银行号判定（5-6 位且前缀匹配才算银行，否则需上下文金额）→金额提取（**先剥离"余额…元"子句**，再"人民币/¥前缀"→"X元"）→商户→时间→单号→余额。
- 通知通道流程：包名白名单→App 门卫（微信标题含支付/收款/转账/缴费；银行需 gate 词；支付宝通用标题需正文有交易词）→理财/汇总/营销强词拦截→`paymentKeywords` 门卫→金额→方向→商户→时间→单号→余额。
- 营销/拦截词（`返现券`/`奖品`/`立减金`/`优惠券`…）必须两边都加（`smsMarketingWords` 与 `marketingStrongWords`）。
- 汇总/账单词（`应还款`/`最后还款日`/`本期应还`…）在 `ParseRules.summaryWords`，拦截后发给 `BillDueParser` 建还款提醒。
- 商户提取统一走清洗函数（`SmsParser.cleanMerchantName` / `NotificationParser.cleanMerchant`）：**括号内容优先**（含"元/券"的金额文案拒绝）→剥"你/我/已/向/在/于"引导词→剔尾部"发生/快捷/交易/支付"→拒绝日期串（≥3 位数字）。
- 金额千分位先删逗号再解析；"100元整"合法；正号/负号都可能出现。

## 去重 / 入账 / 并发

- `TransactionSaver.save` 用 `Mutex` 串行执行"判重+插入"（防双渠道并发 TOCTOU）。
- `DedupChecker` 窗口：同渠道±10s（有商户）/3s（无商户）/refNo 相同+同方向+同金额直接判重/跨渠道同商户 90s/跨渠道不同商户：一方为通用标题（`ParseRules.genericTitles`）120s，双方都具体 60s/跨渠道无商户 180s。候选池是最近 15 分钟到达（`insertedAt` 索引）。
- 重复时合并逻辑：富集余额、用更准确商户（更长/非通用）、打 `双渠道` 标签；还款入账仅支出方向且金额±0.02 匹配才核销账单提醒。
- `RecurringManager.checkAndRun` 有 `Mutex`；4 个入口（10 分钟 Alarm、15 分钟 Worker、开机、打开 App）。月规则 day>当月天数时钳到月末。
- `TransactionDao.insertAndGetMonth` 返回的 monthTxs 按记录 `localTimestamp` 所在月取。
- 锁屏是覆盖层：`MainActivity` 里 `MainScreen` 始终在组合中，锁定时上面盖 `Surface+LockScreen`（否则文件选择器回调会被销毁）。
- `AppSettings` 所有 JSON 列表（账单/筛选器/周期规则）逐条 `try/catch`，单条坏数据不拖垮全部。

## 测试纪律

- `ParserRegressionTest.kt`：每个线上解析 bug 必须固化一条回归用例。
- `NotificationCorpusTest.kt` / `NotificationCorpus2Test.kt` / `NotificationCorpus3Test.kt`：真实通知/短信语料测试（**收到新模板先写进语料测试再改解析器**），每条断言金额/方向/余额/拦截，部分断言商户质量。
- `MigrationTest.kt`：每个 DB 版本升级必须有真实迁移测试（v5→v6→v7 已有；v1-v4 schema 未导出，无法补测）。改实体加索引必须升 DB 版本并加迁移。
- `CsvCodecTest` / `BackupCodecTest` / `DedupCheckerTest` / `DedupIntegrationTest` / `RecurringManagerTest` / `BillDueParserTest` / `ReconciliationCalculatorTest` / `MainViewModelTest` / `StatsCalculatorTest` 等。
- 新代码必须能被测试覆盖的逻辑尽量抽成纯函数。

## 常用约定

- 提交信息格式：`vX.Y: 中文摘要（测试数变化）`；每个功能批次都发版。
- CI：`.github/workflows/ci.yml`（push/PR 跑 testDebugUnitTest + assembleDebug + lintDebug，并有 lint 只拦新增问题的配置）。
- 文案全部中文；金额展示用 `formatAmount`/`formatAmountGrouped`；隐藏金额开关 `hideAmount` 要覆盖所有金额显示。
- 时间归类一律 `localTime()`；日历/统计/导出不要再碰 `timestamp`。
- 默认账本 `AppSettings.DEFAULT_BOOK = "默认账本"`；账本名不允许含英文逗号（按逗号拼接存储）。
- `AppSettings` 预算存储键 `budget_YYYY-MM`（Float）；未设置的月份沿用最近 12 个月内一次设置；`clearBudget` 写 `-1` 标记"明确不设"。
- 明细页顶部：`结余 / 预算结余`（点预算结余可设当月预算）。
- 统计页下钻明细、日历日明细按金额从多到少排序；明细 tab 默认时间倒序。

## 已知遗留（低优先）

- 12 小时制时间文本（如"下午3:20"）不识别
- 银行短信延迟超过 15 分钟到达时跨渠道漏合并（候选池窗口）
- v1-v4 历史 schema 缺失，全链路迁移测试只能从 v5 起
- release 使用 debug 签名是刻意决策

## 改完自检清单

1. 解析规则改动 → 跑 `testDebugUnitTest` 全量（语料测试必跑）
2. DB 实体改 → 升 version + MIGRATION + 迁移测试 + schema 重新导出（KSP 自动导到 src/test/assets）
3. 发版三件套：版本号、sign SHA-256 校验、桌面+安装包+Release 资产
4. 最后回复用户：改了什么、测试结果、APK 路径
