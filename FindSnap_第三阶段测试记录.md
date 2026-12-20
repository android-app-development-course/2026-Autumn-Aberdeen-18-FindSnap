# FindSnap 第三阶段测试记录（开发自测）

日期：2026-12-20  
测试对象：`FindSnap-v1.0-debug.apk`（包名 `com.example.findsnap`，Debug 构建，56.8 MB，含 ML Kit 多架构库）  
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

- TC01–TC12 的顺序对应第一次完整实测；最终演示录屏重跑时再次回归了注册、登录、选图、AI 返回、删除两个误标、手动补标签、三字段录入、保存、`bag` 命中、`laptop` 空状态、详情、强制停止与冷启动，界面回读全部一致（见 `evidence/demo_recording_events_v2.txt` 与 `..._resume.txt`）。
- 第一次录屏尝试因模拟器编码负载导致输入异常，已废弃且未用于任何汇报材料；汇报截图与最终视频均来自输入校验通过的运行。
- “通过”仅表示功能路径按预期工作，不代表端侧模型的识别准确率，也不代表第三方兼容性测试结论。

## 二、端侧 AI 识别质量观察（真实原始输出）

模型：ML Kit `com.google.mlkit:image-labeling:17.0.9`，阈值 0.30，按置信度取去重 Top6。测试照片来自 Wikimedia Commons（CC BY / CC BY-SA），仅用于评测，未打包进 APK。

| 照片 | 模型原始返回（标签/置信度） | 观察 |
| --- | --- | --- |
| 背包照片（Wikisafar, CC BY-SA 4.0） | Leather 83%、Textile 77%、Handbag 66%、Bag 66%、Hat 48%、Bird 45% | 前 4 个与包相关；`Hat`、`Bird` 为噪声。应用内人工删 2 补 `Backpack` 后保存成功 |
| 手拿钥匙（Shixart1985, CC BY 2.0） | Hand 95%、Nail 85%、Metal 81%、Ring 77%、Jewellery 73%、Flesh 59% | 聚焦手/指甲/金属，未输出 Key；需人工补充钥匙标签 |
| 复古单把钥匙（R. Henrik Nilsson, CC BY 4.0） | Metal 80%、Wheel 62%、Tire 59%、Jeans 40%、Shoe 39%、Vehicle 33% | 受金属与湖石背景干扰，出现车轮/轮胎/车辆等明显无关类 |
| 锁屏平板（KK IN HK, CC BY-SA 4.0） | Room 88%、Sky 71%、Television 59%、Field 44%、Plant 42%、Event 40% | 识别到屏幕画面里的房间/天空/风景，未输出 Laptop 或 Tablet |

对应截图/界面：`screenshots/07_ai_result_keys_hand.png`、`08_ai_result_bag.png`、`16_ai_result_laptop.png`、`evidence/ai_test_keys_single.png` 及相应 `ui_add_ai_*.xml`。

**分析**：通用 Image Labeling 偏向材质、场景和显著主体，不等于细粒度物品识别。当前产品把模型定位为“辅助初标”，保留人工增删是必要设计，不应在汇报中宣称“AI 可准确认出钥匙/背包”。

## 三、未完成与未覆盖

- 未进行第三方云平台真机兼容性测试，没有官方云测报告；以上结果只来自单一本机模拟器。
- 未收集 10 位以上同学的真实体验反馈，没有用户满意度、任务完成率或改进提升百分比数据。
- 相机路径已实现但最终实测主要覆盖相册选图；相机需真机补测。
- 删除确认框、部分注册边界校验（如超长/空格输入）本记录未作为独立用例执行，仅完成代码审查/部分实测；最终归档前应补齐用例。
- 未做性能、耗电、内存泄漏、多分辨率或弱网测试（本应用识别在端侧，无网络依赖）。

## 四、原始证据索引

- `screenshots/`：21 张 1080×2400 真实模拟器截图。
- `evidence/ui_*.xml`：uiautomator 控件层级快照，含按钮 enabled/disabled、输入文本、标签与详情内容。
- `evidence/prefs_snapshot.xml`：第一次完整测试后 `findsnap_store_v1.xml` 原始快照（仅测试账号 demo；密码只保存盐与摘要）。最终冷启动回读见 `ui_recording2_after_restart.xml`。
- `evidence/demo_recording_events_v2*.txt`：最终真实录屏的操作时间线。
- `source/demo_raw_576x1280.mp4`、`source/restart_clip_raw.mp4`、`source/audio/`、`source/segments/`：最终演示视频的原始录屏、神经语音旁白与分段素材。
