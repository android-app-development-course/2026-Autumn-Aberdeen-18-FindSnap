# 2026-Autumn-Aberdeen-18-FindSnap

**课程**：移动智能应用开发  
**团队编号**：第 18 组  
**成员**：[@chliyieng](https://github.com/chliyieng)（单人独立完成）  
**第三阶段更新**：2026-12-20 · v1.1 体验迭代版  
**最终归档整理**：2026-12-31 · Archive Edition（英文 SDD 与中文个人报告已补齐；Testin 云测真实结果已补入 SDD 6.7，10 份真实用户反馈已统计并补入 SDD 6.8）

## FindSnap — 智能视觉寻物助手

FindSnap 是一款面向日常小物件的 Android 寻物原型：拍下或选择一张物品照片，由端侧模型给出初始标签，用户补充名称、存放位置与备注；需要找东西时，输入关键词即可找回记录和照片。

> 仓库原有的 `findsnap/` 目录保留了第二阶段的认证原型源码作为过程记录；**第三阶段的可构建工程以 `FindSnapApp/` 工程目录（或 `FindSnap_第三阶段源代码.zip`）为准**，该版本已在模拟器上实际构建并验证。

## 课程项目归档文档（2026-12-31）

| 归档材料 | 文件 |
| --- | --- |
| 软件源代码 + 安装包 | `FindSnapApp/`、`FindSnap_第三阶段源代码.zip`、`FindSnap-v1.1-debug.apk` |
| App Business Plan（English） | `FindSnap Business Plan.docx` / `.pptx`（Phase 1 原件） |
| Software Design Document（English） | `FindSnap_Software_Design_Document.pdf`（可编辑 `.docx` 同目录） |
| 各阶段汇报材料 | Phase 1 Report、Phase 2 Presentation、Phase 3 Presentation（17 页）、Phase 3 演示视频（3:56） |
| 测试与证据 | `FindSnap_第三阶段测试记录.md`、34 张截图、控件层级/日志、8 项 JVM 测试报告 |
| Individual Report（中文） | `李毅成_20233803043_个人报告.pdf`（可编辑 `.docx`；封面班级已填“信管1班”；由本人上传到 Liru 砺儒网站） |

**归档状态说明**：英文 SDD 6.7 已写入 Testin 云测真实结果：任务 `ttbfa66b6a20554daa5be1a2cb37cc11`，计划43款，完成并执行32款（官方完成度74%），其中32款通过、0安装/启动/运行失败；11款未执行（26%）属覆盖缺口，不算失败也不算通过；免费标准兼容任务未运行遍历/Monkey/脚本。原始 XLS、转换副本和公开报告 HTML 快照在 `cloud-test/`。6.8 已写入10份真实首次使用反馈：全部完成7、大部分完成3；愿意推荐7、不确定3；有用性均值4.30、易用性4.90、AI标签准确度感知4.30、总体满意度4.30（1–5分）。原始 CSV 未改动存档于 `user-feedback/raw_exports/`，派生统计见同目录 Excel/摘要。以上为小样本便利自报，不等于客观识别准确率或多厂商全流程通过率；个人报告如实说明局限与后续计划。

## 第三阶段已实现（真实验证）

| 模块 | 实现 |
| --- | --- |
| 账号 | 注册校验、用户名唯一性、密码二次确认；`SecureRandom` 16 字节随机盐 + SHA-256 迭代 10,000 轮，仅保存盐和摘要 |
| 会话 | `SharedPreferences` 持久化账号、物品与登录会话；退出只清会话，保留账号与物品 |
| 登录保护 | 同一登录页连续输错 3 次禁用按钮并提示；重启进程可重试 |
| 图片 | 系统相册选图后立即复制到应用私有目录；`TakePicture` + `FileProvider` 相机路径已在模拟器虚拟相机上真实走通（拍照→确认→返回 App→AI 识别） |
| 端侧 AI | 打包 ML Kit `image-labeling:17.0.9`，置信度阈值 0.30，返回去重 Top6 标签与原始置信度；无需 API Key，不申请 INTERNET 权限 |
| 标签 | 英文原始标签自动填入，可逐项删除、手动补充，界面提供常见中文映射；**v1.1 新增 12 个常用物品快捷标签**（钥匙、眼镜、背包、钱包、手机、耳机、证件、雨伞、手表、充电器、U盘、水杯），针对通用模型不会识别钥匙等问题，一点即可补上中文标签 |
| 物品记录 | 名称、标签数组、存放位置、备注、照片文件名、时间戳；支持保存、详情查看、删除（同步删除私有照片） |
| 搜索 | 大小写不敏感、多词 AND，实时覆盖标题、标签、存放位置与备注；含结果计数、空结果提示与清空搜索 |
| 界面 | 中文品牌界面、空状态引导、错误提示、保存成功横幅、删除二次确认 |

## 实际运行效果

- Android API 37（Android 17）x86_64 模拟器，1080×2400，v1.1 Debug APK（56.1 MB），**24/24 项模拟器功能与边界用例通过**（v1.0 基础 12 项 + v1.1 扩展 12 项），另有 **8 项 JVM 单元测试通过**（其中 7 项为本次新增的搜索/规范化测试）。
- 冷启动、退出重登、强制停止后重启，账号会话、物品记录、标签与照片均保留。
- 端侧 AI 真实输出示例（背包照片）：`Leather 83% · Textile 77% · Handbag 66% · Bag 66% · Hat 48% · Bird 45%`。人工删除 `Hat`、`Bird` 并补充 `Backpack` 后保存成功。
- **识别质量局限**：手握钥匙被识别为手/指甲/金属；复古单把钥匙出现车轮/轮胎等噪声；锁屏平板被识别为屏幕里的房间与天空；模拟器虚拟相机拍到的像素风场景返回 `Pattern 71% · Screenshot 68% · Toy 45% · Building 44% · Flag 39% · Poster 30%`。通用 Image Labeling 目前只能作为辅助初标，不能承诺高准确率认物。v1.1 的常用标签正是对这一缺陷的直接 UX 补救。

## 技术栈与源码结构

`Kotlin 2.2.10` · `Jetpack Compose BOM 2026.02.01` · `Material 3` · `ML Kit image-labeling 17.0.9` · `minSdk 24 / targetSdk 37` · `AGP 9.5.1` · `Gradle 9.6.0`

```text
app/src/main/java/com/example/findsnap/
├── MainActivity.kt          # 单 Activity + Compose 页面与状态（认证、首页、添加、详情）
├── data/FindSnapStore.kt    # SharedPreferences/JSON、哈希、物品 CRUD、搜索、照片归档
├── ai/ItemTagger.kt         # 端侧 ML Kit 图像标签、置信度、中文映射
└── ui/theme/                # 青绿 + 琥珀主题
```

本阶段工作副本共约 1,788 行 Kotlin 源代码（含主题）；v1.1 Debug APK 约 56.1 MB，主要来自多架构 ML Kit 原生库。

## 构建与运行

1. 使用 Android Studio（已含 JBR 25 与 Android SDK 37）打开工程根目录。
2. 首次联网 Gradle 同步会下载 Compose 与 ML Kit 依赖。
3. 命令行：

```powershell
$env:JAVA_HOME = "E:\android\jbr"
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest --offline
```

4. 安装 `app/build/outputs/apk/debug/app-debug.apk` 到 Android 7.0+ 设备或模拟器。

> 本机验证使用了位于 `G:\AI\.gradle_home` 的 Gradle 缓存与本机 SDK 路径；在其他机器上请让 Android Studio 生成自己的 `local.properties` 并正常同步依赖。

## 数据位置与隐私

- 账号、物品、会话：应用私有 `SharedPreferences`（`findsnap_store_v1.xml`）。
- 照片：`filesDir/photos/` 私有目录；应用未声明外部存储权限。
- 所有记录仅保存在本机；卸载应用会清除数据，目前没有云同步。
- 当前密码哈希参数仅适合课程原型，不适用于生产鉴权，后续应迁移至标准 KDF 与服务端认证。

## 第三阶段测试结论（如实记录）

**已做**：本机模拟器功能自测、冷启动持久化、错误密码限制、v1.1 覆盖升级保数据、四项注册表单校验、AI 误标删除 + 常用标签快捷补充、第二条记录保存/搜索/详情、删除取消与确认、虚拟相机完整路径，以及 5 组端侧 AI 识别观察。证据包括 34 张过程截图、uiautomator 控件层级/XML、自动化事件日志、JVM 测试报告与最终演示视频。

**真实用户反馈（2026-12-31 已接收并统计，不再写“0 条”）**：原始导出 `FindSnap_真实用户反馈_2026-12-31.csv` 含匿名牌 A–J 共10份，时间范围 2026-12-31 16:56:36–20:48:20，四个评分字段均合法完整，全部为自报首次使用。自报设备：华为6、小米2、电脑模拟器2。全部完成7/10（70%），大部分完成3/10（30%），部分/没有完成0；推荐意愿愿意7（70%）、不确定3（30%）、不愿意0。四维均值/中位数：有用性4.30/4.50、易用性4.90/5.00、AI标签准确度感知4.30/4.50、总体满意度4.30/4.00。开放题原文与统计、回答A的 tasks 自相矛盾敏感性检查（n=9时四维均值4.22/4.89/4.22/4.22，保留说明不删原始记录）、小样本/自报/熟人偏差均详见 SDD 6.8 与 `FindSnap_真实用户反馈_统计摘要.md`。反馈中识别准确/速度与低负担补标签（C/D/E/J）、记录/查找便利（A/H/I）、APK太大（G）等诉求已如实记录；归档时未发布基于反馈的新版本，不声称改进已落地。中文 Word 反馈表、回收登记表与 PDF 模板仍保留。

**归档版仍存在的边界（不写成已解决）**：

- 云测：Testin 免费标准兼容任务已完成，32款执行终端通过安装/启动/卸载检查、0安装/启动/运行失败，但11款未执行；只覆盖标准任务范围，不等同核心业务全流程云测或全部43款通过。详见 SDD 6.7。
- 真人反馈：n=10 便利自报样本，全部首次使用，无独立观察员/计时/对照；AI感知4.30是主观评价，不推翻自测中钥匙/平板明显误标。需更大独立样本与客观测试集验证。
- 真实手机摄像头拍照质量：系统相机链路仅在模拟器虚拟场景走通，真实手机镜头、弱光、模糊、方向等仍未验证。
- 高精度细粒度物品识别尚未实现；反馈提出的识别速度/标签便利、记录与查找效率、安装包瘦身属于下一轮改进，不在本归档版冒称完成。
- 最终文档：英文 SDD 已完成并纳入真实云测6.7与真实用户反馈6.8；中文个人报告已完成，封面班级已填“信管1班”、姓名与学号已核对。两门材料由本人分别上传到课程 GitHub 与 Liru 网站。

## 演示素材版权说明

功能测试使用的照片来自 Wikimedia Commons，仅用于演示与评测，**没有打包进 APK**：

- `Backpack-1.jpg` — Wikisafar，CC BY-SA 4.0
- `A hand holds a set of keys.jpg` — Shixart1985，CC BY 2.0
- `1970s Mister Minit duplicate key...jpg` — R. Henrik Nilsson，CC BY 4.0
- `Laptop computer.jpeg` — KK IN HK，CC BY-SA 4.0

