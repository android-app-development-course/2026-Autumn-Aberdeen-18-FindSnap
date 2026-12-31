# FindSnap 第三阶段测试记录（开发自测）

日期：2026-12-20  
测试对象：`FindSnap-v1.1-debug.apk`（包名 `com.example.findsnap`，versionCode 2 / versionName 1.1，Debug 构建，56.1 MB，含 ML Kit 多架构库）。基础 12 项与 4 组 AI 观察先在 v1.0 上完成，随后覆盖升级 v1.1 回归并新增扩展验证。
设备环境：Android API 37（Android 17）x86_64 模拟器 `sdk_gphone64_x86_64`，1080×2400，工作区内独立测试 AVD（未改动原用户 AVD 数据）  
测试方式：ADB 真实输入/点击 + `uiautomator` 控件层级回读 + 截图 + 应用私有存储检查。以下为**开发自测**，不是第三方云测，也不是同学用户研究。

## 一、功能用例与实测结果（12 项）

| 编号 | 场景 | 预期 | 实测 | 结论 | 主要证据 |
| --- | --- | --- | --- | --- | --- |
| TC01 | 注册 `demo / 123456` 并确认密码 | 成功后回登录页并提示 | 显示“注册成功，请使用新账号登录”，用户名回填 | 通过 | `screenshots/03_register_filled.png`、`04_registered_login.png`、`evidence/ui_after_register.xml` |
| TC02 | 使用正确凭据登录 | 进入首页并显示用户名 | 显示“你好，demo”及空状态引导 | 通过 | `screenshots/05_home_empty.png`、`evidence/ui_home_empty.xml` |
| TC03 | 从系统相册选择背包照片 | 导入私有目录并触发端侧识别 | 显示预览；返回 6 个带置信度的原始标签 | 通过（功能路径） | `screenshots/08_ai_result_bag.png`、`evidence/ui_add_ai_test2.xml` |
| TC04 | 删除 `Hat`、`Bird`，手动补充 `Backpack` | 可编辑标签立即更新 | 可编辑标签仅余 `Leather / Textile / Handbag / Bag`，并新增 `Backpack` | 通过 | `evidence/ui_add_fields.xml`、`ui_add_manualtag_added.xml`、最终录屏重跑 |
| TC05 | 填写名称、位置、备注并保存 | 首页新增一条记录 | 首页显示 `Brown canvas bag` 卡片、“1 件”与保存成功提示 | 通过 | `screenshots/10_item_form_filled.png`、`11_home_saved.png`、`evidence/ui_home_saved.xml` |
| TC06 | 搜索 `bag` | 命中标题/标签 | 显示“搜索结果 1 件”，卡片为 `Brown canvas bag` | 通过 | `screenshots/13_search_bag.png`、`evidence/ui_search_bag.xml` |
| TC07 | 搜索 `laptop` | 无匹配时显示空状态 | 显示“0 件”“没有找到「laptop」”与调整关键词/清空搜索建议 | 通过 | `screenshots/14_search_no_result.png`、`evidence/ui_search_none.xml` |
| TC08 | 清空搜索并打开详情 | 完整展示照片与记录 | 显示原图、双语标签（含手动 `Backpack`）、位置 `Hallway shelf`、备注 `Small front pocket` 与时间 | 通过 | `screenshots/15_detail.png`、`evidence/ui_detail.xml` |
| TC09 | 强制停止 App 后冷启动 | 会话、物品与照片仍保留 | 直接回首页，仍为 `demo`，1 件记录与照片正常显示 | 通过 | `screenshots/17_after_force_stop_session_kept.png`、`evidence/ui_after_restart.xml`；最终录屏重跑 `ui_recording2_after_restart.xml` |
| TC10 | 退出登录 | 仅清会话，保留账号与物品 | 返回登录页并提示账号与物品仍保存在本机；重启后重新登录可见原记录 | 通过 | `screenshots/18_logged_out.png`、`21_relogin_items_kept.png`、`evidence/ui_relogin.xml` |
| TC11 | 输入错误密码 1 次 | 拒绝登录并提示剩余次数 | 显示“用户名或密码不正确，还可以尝试 2 次” | 通过 | `screenshots/19_wrong_password_once.png`、`evidence/ui_wrong_once.xml` |
| TC12 | 连续输错 3 次 | 按钮禁用并提示锁定 | 显示“连续 3 次输错，登录按钮已锁定…”，控件 `enabled=false` | 通过 | `screenshots/20_lockout_after_3_failures.png`、`evidence/ui_lockout.xml` |

说明：

- TC01–TC12 的顺序对应第一次完整实测；最终演示录屏重跑时再次回归了注册、登录、选图、AI 返回、删除两个误标、手动补标签、三字段录入、保存、`bag` 命中、`laptop` 空状态、详情、强制停止与冷启动，界面回读全部一致（见 `evidence/demo_recording_events_v2.txt` 与 `..._resume.txt`）。该录屏基于 v1.0；v1.1 新增的快捷标签与后续测试见下节。
- 第一次录屏尝试因模拟器编码负载导致输入异常，已废弃且未用于任何汇报材料；汇报截图与最终视频均来自输入校验通过的运行。
- “通过”仅表示功能路径按预期工作，不代表端侧模型的识别准确率，也不代表第三方兼容性测试结论。

## 二、v1.1 扩展验证（12 项模拟器用例 + 8 项 JVM 测试）

### 2.1 模拟器扩展用例（TC13–TC24）

| 编号 | 场景 | 预期 / 实测结果 | 结论 | 主要证据 |
| --- | --- | --- | --- | --- |
| TC13 | 注册用户名 `ab` | 拒绝并提示“用户名长度需为 3–20 个字符” | 通过 | `screenshots/v11_29_validation_short_username.png`、`evidence/v11_validation_test_log.txt` |
| TC14 | 密码 `123`、确认 `123` | 拒绝并提示“密码至少需要 6 个字符” | 通过 | `evidence/v11_validation_test_log.txt`（uiautomator 回读） |
| TC15 | 密码 `123456`、确认 `654321` | 拒绝并提示“两次输入的密码不一致” | 通过 | `screenshots/v11_30_validation_mismatch.png`、日志 |
| TC16 | 用户名 `demo` 重复注册 | 拒绝并提示“该用户名已被注册，请换一个”；原账号仍可登录 | 通过 | `screenshots/v11_31_validation_duplicate.png`、日志 |
| TC17 | v1.1 覆盖安装升级（数据保留兼容性） | 升级后仍为已登录 `demo`，原 `Brown canvas bag` 1 件记录与照片仍在 | 通过 | `evidence/ui_v11_after_upgrade.xml`、`v11_extended_test_log.txt` |
| TC18 | 手握钥匙 AI 误标后的补救 | 原始 6 标签全为噪声；逐个删除后无标签；点常用物品「钥匙」→ 标签列表加入 `钥匙`，候选项自动隐藏不再重复 | 通过 | `screenshots/v11_22_quick_tags.png`、`v11_23_quick_tag_added.png`、日志 |
| TC19 | 保存第二条记录 `Office keys` | 位置 `Desk drawer`、备注 `Spare key with blue tag`；首页显示“2 件”与两条记录 | 通过 | `screenshots/v11_24_home_two_items.png`、日志 |
| TC20 | 搜索 `keys` | 仅显示 `Office keys`，另一条 `bag` 被过滤掉；清空恢复两条 | 通过 | `screenshots/v11_25_search_keys.png`、日志 |
| TC21 | 打开 `Office keys` 详情 | 照片、标签 `钥匙`、位置、备注完整显示 | 通过 | `screenshots/v11_26_office_keys_detail.png`、日志 |
| TC22 | 删除对话框点「取消」 | 弹窗提示不可恢复；取消后仍停留详情且记录保留 | 通过 | `screenshots/v11_27_delete_dialog.png`、日志 |
| TC23 | 删除对话框点「删除」 | 返回首页，仅剩 1 件 `Brown canvas bag`，`Office keys` 已移除，私有照片同步清理 | 通过 | `screenshots/v11_28_after_delete.png`、日志 |
| TC24 | 拍照完整路径（模拟器虚拟相机） | 点击「拍照」→ 系统 Camera2 `CaptureActivity` → 快门 → Done 确认 → 返回 FindSnap，预览拍到虚拟像素场景并触发端侧识别；返回 `Pattern 71% · Screenshot 68% · Toy 45% · Building 44% · Flag 39% · Poster 30%` | 路径通过；质量另见 AI 局限 | `screenshots/v11_32_add_camera_gallery_buttons.png`、`v11_33_camera_launch.png`、`v11_34_camera_return_ai.png`、`evidence/ui_v11_after_camera.xml`、`v11_camera_test_log.txt` |

说明：TC24 只证明 FileProvider/TakePicture/系统相机返回/本地预览/识别调度链路在模拟器虚拟相机上工作；虚拟像素场景不是真实物品照片，不能据此宣称相机对钥匙等实物识别准确，真机相机仍需实测。

### 2.2 JVM 单元测试

命令：`.\gradlew.bat testDebugUnitTest --offline`（在 v1.1 构建时执行，`BUILD SUCCESSFUL`）。

- `FindSnapStoreFilterTest`：7 项全部通过，覆盖空查询、大小写不敏感标题/标签匹配、位置/备注匹配、中文快捷标签可搜索、多词 AND、无结果、用户名规范化。
- 既有 `ExampleUnitTest`：1 项通过。
- 合计 **8 项 JVM 测试，0 失败 / 0 错误 / 0 跳过**；原始 JUnit XML 位于 `G:\AI\FindSnapApp\app\build\test-results\testDebugUnitTest`。

### 2.3 实际统计口径

- 模拟器 UI 功能/边界/兼容路径用例：基础 12 + 扩展 12 = **24 项全部通过**（AI 标签相关“通过”指流程可用；识别相关性单独评价，不混为准确率）。
- JVM 单元测试：**8 项全部通过**。
- 端侧 AI 真实观察：原有 4 组照片 + 模拟器虚拟相机 1 组 = **5 组**；整体结论仍是通用模型只能做辅助初标。

## 三、端侧 AI 识别质量观察（真实原始输出）

模型：ML Kit `com.google.mlkit:image-labeling:17.0.9`，阈值 0.30，按置信度取去重 Top6。测试照片来自 Wikimedia Commons（CC BY / CC BY-SA），仅用于评测，未打包进 APK。

| 照片 | 模型原始返回（标签/置信度） | 观察 |
| --- | --- | --- |
| 背包照片（Wikisafar, CC BY-SA 4.0） | Leather 83%、Textile 77%、Handbag 66%、Bag 66%、Hat 48%、Bird 45% | 前 4 个与包相关；`Hat`、`Bird` 为噪声。应用内人工删 2 补 `Backpack` 后保存成功 |
| 手拿钥匙（Shixart1985, CC BY 2.0） | Hand 95%、Nail 85%、Metal 81%、Ring 77%、Jewellery 73%、Flesh 59% | 聚焦手/指甲/金属，未输出 Key；需人工补充钥匙标签 |
| 复古单把钥匙（R. Henrik Nilsson, CC BY 4.0） | Metal 80%、Wheel 62%、Tire 59%、Jeans 40%、Shoe 39%、Vehicle 33% | 受金属与湖石背景干扰，出现车轮/轮胎/车辆等明显无关类 |
| 锁屏平板（KK IN HK, CC BY-SA 4.0） | Room 88%、Sky 71%、Television 59%、Field 44%、Plant 42%、Event 40% | 识别到屏幕画面里的房间/天空/风景，未输出 Laptop 或 Tablet |
| 模拟器虚拟相机拍到的像素风场景 | Pattern 71%、Screenshot 68%、Toy 45%、Building 44%、Flag 39%、Poster 30% | 相机链路真实返回照片并触发识别，但虚拟场景抽象、无真实失物语义，结果仅作为流程与局限证据 |

对应截图/界面：`screenshots/07_ai_result_keys_hand.png`、`08_ai_result_bag.png`、`16_ai_result_laptop.png`、`evidence/ai_test_keys_single.png` 及相应 `ui_add_ai_*.xml`。

**分析**：通用 Image Labeling 偏向材质、场景和显著主体，不等于细粒度物品识别。当前产品把模型定位为“辅助初标”，保留人工增删是必要设计，不应在汇报中宣称“AI 可准确认出钥匙/背包”。v1.1 针对该缺陷新增了 12 个常用物品快捷标签，TC18 真实演示了“AI 六项全误标 → 一键补上钥匙”的补救闭环。

## 四、未完成与未覆盖（2026-12-31 归档版更新）

- **第三方云测已补做（2026-12-31）**：Testin 免费标准兼容测试完成，任务 `ttbfa66b6a20554daa5be1a2cb37cc11`。官方汇总计划43款，实际执行通过32款（完成度74%），安装/启动/运行失败均0、执行终端通过率100%；11款未执行（26%）。免费任务没有运行遍历/Monkey/脚本，因此仅补充真实/云端机型的安装、启动、卸载兼容性，不能当作登录/选图/识别/搜索等全流程云测。原始 XLS、转换副本、公开报告快照见 `03_Testing_and_User_Evidence/cloud-test/`，详见英文 SDD 6.7。
- **真实用户反馈已收到并统计（2026-12-31）**：原始 CSV 共10份匿名首次使用反馈 A–J，自报完成全部7、大部分3，愿意推荐7、不确定3；四维均值：有用性4.30、易用性4.90、AI标签准确度感知4.30、总体满意度4.30。n=10 为便利自报样本，无独立观察/计时，回答A任务勾选自相矛盾已如实披露并做 n=9 敏感性检查；AI感知高分不推翻客观误标。详见英文 SDD 6.8、`FindSnap_真实用户反馈_统计摘要.md` 与派生统计 Excel。归档时点是反馈分析，未发布 v1.2，不宣称改进已落地。
- 相机路径已在模拟器虚拟相机上跑通；还需真实手机相机、弱光/模糊照片、权限拒绝等场景补测。
- 注册校验已实测用户名过短、密码过短、确认不一致、重复用户名；超长用户名（>20）、用户名含空格等边界仍建议归档前补齐独立用例。删除确认框取消/确认已实测通过（TC22/TC23）。
- 性能方面仅获得 Testin 自动测试的描述性均值（安装19.15s、启动1.86s、CPU1.13%、内存88.59MB、电池温度29.15℃、网络0.00MB、FPS54.75，指标覆盖不均且FPS仅4条读数）；未做受控性能、续航、内存泄漏、大容量数据或弱网测试（识别在端侧，应用无 INTERNET 权限）。

## 五、原始证据索引

- `screenshots/`：34 张 1080×2400 真实模拟器截图（21 张基础 + 13 张 v1.1 扩展/相机）。
- `evidence/ui_*.xml`：uiautomator 控件层级快照，含按钮 enabled/disabled、输入文本、标签与详情内容。
- `evidence/prefs_snapshot.xml`：第一次完整测试后 `findsnap_store_v1.xml` 原始快照（仅测试账号 demo；密码只保存盐与摘要）。最终冷启动回读见 `ui_recording2_after_restart.xml`。
- `evidence/demo_recording_events_v2*.txt`：最终真实录屏的操作时间线。
- `evidence/v11_extended_test_log.txt`、`v11_validation_test_log.txt`、`v11_camera_test_log.txt`：v1.1 扩展用例的设备操作与回读记录。
- `FindSnap_用户体验反馈表.docx/.pdf`、`FindSnap_反馈回收登记表.docx/.pdf`、`FindSnap_同学体验邀请文案.md`：反馈采集/回收工具与邀请话术；早期 HTML 原型保留。
- `source/demo_raw_576x1280.mp4`、`source/restart_clip_raw.mp4`、`source/audio/`、`source/segments/`：最终演示视频的原始录屏、神经语音旁白与分段素材。
- `03_Testing_and_User_Evidence/cloud-test/Testin_Findsnap_v1.1_官方导出报告.xls` 等：Testin 官方原件、转换 xlsx 副本、HTML 快照、结果索引。
- `03_Testing_and_User_Evidence/user-feedback/raw_exports/FindSnap_真实用户反馈_2026-12-31.csv`：原始真实反馈 CSV（未改动）；同目录上级有 `FindSnap_真实用户反馈统计_2026-12-31.xlsx`（5工作表）与统计摘要。

## 六、2026-12-31 外部真实证据补充摘要

### 6.1 Testin 云测

- 报告：`Findsnap(1.1)兼容测试验收报告`，提测 `2026-12-31 16:29:21`，状态测试完成；公开分享链接 `https://www.testin.cn/s/89f0d291`。
- 汇总：机型数43、未执行11、通过32；安装失败/启动失败/运行失败/monkey失败/卸载失败均0；执行终端通过率100%。在线完成度74% / 未完成26%。
- 数据质量：官方导出工作簿逐行明细仅33行（26通过+7未执行，且有重复型号），与顶部43条汇总不一致；因此只采用官方汇总口径，不拿明细重算。性能表“峰值”行数值与标签不一致，未引用为峰值。已在 SDD 6.7 如实说明。

### 6.2 真实用户反馈

- 原始 CSV：2,476 字节，SHA-256 `fb603bfff24e6fac99c5dd190b8f5f7acee46f768918f103e2ccb9f203dd8b35`；采集时间 2026-12-31 16:56:36–20:48:20；10条唯一有效提交。
- 样本：自报首次使用10/10；华为6、小米2、电脑模拟器2（仅自报品牌，无型号/系统）。
- 自报完成：全部完成7、大部分完成3、部分完成0、没有完成0；愿意推荐7、不确定3、不愿意0。
- 评分均值/中位数/样本标准差：有用性 4.30/4.50/0.82；易用性 4.90/5.00/0.32；AI标签准确度感知 4.30/4.50/0.82；总体满意度 4.30/4.00/0.67。没有任何1分或2分。
- 开放题：liked 仅A写“快，方便”；problem 仅C写“需要直接补标签”；suggest 原文 A更加方便、B空、C更准确、D提供快捷标签、E识别、F无、G app太大、H记录麻烦、I查找多样东西太麻烦了、J识别速度。识别/补标签效率（C/D/E/J）、记录/查找便利（A/H/I）、体积（G）及3名不确定推荐者均已纳入 SDD 6.8 评价与后续优先级；仅为建议，未声称已改代码。
- 数据质量：A同时勾选全部五项任务及“未完成核心流程”，但完成情况为“全部完成”。主分析保留A并披露；剔除A后 n=9，四维均值4.22/4.89/4.22/4.22、中位数4/5/4/4，全部完成6/9、愿意推荐6/9。样本小且脆弱，不能外推总体、不能声称显著或把主观AI感知当作客观准确率。
