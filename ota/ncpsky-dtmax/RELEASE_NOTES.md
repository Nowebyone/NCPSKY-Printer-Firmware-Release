# NCPSKY ▲ DTMax 更新日志（Release Notes）

> 目标机型：`FLSun T1 Max` · 本文件由 `publish.py` 自动维护，按版本号从新到旧排列。

## v0.7.49 (2027-01-01)

- 组件：panel `0.7.49` / stack `2027.01.01.3` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.49 紧急修复版（面板 0.7.49 / 软件栈 2027.01.01.3 / 网页端 v2.12.0-ncpsky.73）

【核心修复：彻底修复床网调平 / 几何校准后报 Internal error in stepcompress 停机】
1. 修复三角洲实时几何生效（apply_live）与快速 Jacobi-LM 求解器的步进队列竞态：
   - 替换三塔运动学实例前强制等待运动静止（wait_moves）、刷完步进生成（flush_step_generation）并清空 trapq 残留队列（wipe_trapq），彻底消除最后一次探针抬升仍在队列中即切换步进求解器引发的 stepcompress 脉冲序列异常与 Klipper 停机；
   - 替换几何后自动保留并重挂输入整形（Input Shaper）包装层、同步步进扫描窗口，并在空队列上精确对齐 commanded_pos 与 last_flush_time，确保主动谐波抑振（phase_correction）全程无缝衔接且不丢步。
2. 校准收尾稳态加固：在床面校正（NCPSKY_CALIBRATE_TILT）与床面测量（NCPSKY_CALIBRATE_MESH）回中抬升（G1 X0 Y0 Z50）后补齐 M400 静止等待，避免移动未结束即切换 TMC 驱动参数。
3. 升级建议：建议所有 v0.7.46–v0.7.48 设备立即升级；升级完成后无需重做 PID/共振/降噪校准，直接可正常使用一键自动调平与打印前自适应床网。

---

## v0.7.48 (2027-01-01)

- 组件：panel `0.7.48` / stack `2027.01.01.2` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.48 更新说明（面板 0.7.48 / 软件栈 2027.01.01.2 / 网页端 v2.12.0-ncpsky.73）

【核心升级：跨多版本更新汇总展示与 OTA 仓库演进治理】
1. 新增「跨多版本更新日志自动合并展示」：
   - 历史版本设备（如 v0.7.36 / v0.7.42 等）跨越多个版本升级时，检查更新自动聚合本地版本至目标版本之间所有中途版本的更新说明，按从新到旧分节呈现，不再遗漏中间版本的重点新功能与安全修复；
   - 触控屏与网页端（Mainsail）更新弹窗同步升级：支持显示「跨 N 个版本」徽标，网页端采用按版本分组卡片展示，触控屏新增右侧滚动指示条，长日志阅读更顺畅；
   - 若设备版本早于通道内嵌的近期 20 个版本，自动按需拉取全量 changelog.json 补全，离线或超时自动安全回退。
2. 跨版本基线识别优化：自动取本地 firmware 与 panel 版本中较新者作为对比基线，避免老版本 FIRMWARE_VERSION 滞后导致重复展示已安装版本的更新条目。
3. 发布仓库结构化治理：公开 OTA 仓正式归档全量 changelog.json 与可读总日志 RELEASE_NOTES.md（已回填 v0.7.36–v0.7.48 全部历史版本），并清理长期未引用的孤儿历史包（保留活跃通道与最近 3 个回滚安全窗口版本），大幅瘦身并提升仓库访问效率。
4. 完整包含 v0.7.47 全部修复：预置 ARMv7 glibc<=2.28 校验通过的 phase_sk 动态库（无 gcc 客户机零报错）及 ncpsky_env_heal 自适应环境巡检修复引擎。

---

## v0.7.47 (2027-01-01)

- 组件：panel `0.7.47` / stack `2027.01.01.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.47 紧急修复与环境自适应升级（面板 0.7.47 / 软件栈 2027.01.01.1 / 网页端 v2.12.0-ncpsky.72）

【核心修复：无 gcc 客户机零报错即装即用 + 更新期自适应环境检测与修复】
1. 彻底修复部分客户机升级 v0.7.46 后因系统未预装 gcc 触发 Klipper 连接报错（No such file or directory: gcc）停机的问题：
   - 固件软件栈现已预置针对 T1 Max（ARMv7 armhf / Debian 10 glibc 2.28）交叉编译并经 ABI 校验的 phase_sk C 扩展动态库，无需本机 gcc 即可直接加载主动谐波降噪引擎；
   - 统一 CRLF/LF 源码指纹算法，并为主动谐波模块加入安全降级保护，任何极端环境下均不再导致 Klipper 停机。
2. 全新上线「自适应环境检测与自愈引擎」（ncpsky_env_heal）：
   - 在 OTA 更新前、软件栈安装后及每次开机自检时自动巡检客户机运行环境；
   - 自动修复 Debian 10 已归档 apt 软件源（切换至可用镜像）、自动清理异常膨胀日志并补齐必要运行目录与权限；
   - 自动校验 c_helper.so 与 phase_sk.so 完整性并同步 reset_bak 备份，缺失时优先从离线镜像恢复，必要时自动补装编译依赖或 numpy 校准依赖轮子，离线环境亦可安全降级。
3. 发布打包门禁全面升级：强制校验 ARMv7 ELF 架构、GLIBC<=2.28 兼容性与导出符号表，杜绝缺失预编译扩展的包流入发布通道。

---

## v0.7.46 (2026-12-30)

- 组件：panel `0.7.46` / stack `2026.12.31.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.46 更新说明（面板 0.7.46 / 软件栈 2026.12.31.1 / 网页端 v2.12.0-ncpsky.72）

【核心升级：主动谐波声学降噪、精密助手与全链路稳定性增强】
1. 新增「主动谐波抑振引擎」与一键「声学降噪校准」：已原生集成至自动校准流程（触控屏与网页端同步支持），标定完成后开机归位自动激活，实测可大幅抑制三轴中低速运行嗡鸣（谐波振动降低 71%–87%）并显著消除外墙细纹，高速运行零丢步。
2. 触控屏与网页端全新上线「精密助手」：
   - 恒温热平衡：支持 60°C / 80°C / 100°C 一键恒温预热，自动监测热场温漂斜率判定稳定状态，随时可中断；
   - 平台面板档案：支持纹理面板 / 光面面板独立记录与一键切换首层贴合高度，自动检测基准漂移；
   - 主动降噪一键开关与腔体空气净化滤芯寿命追踪（按实际运行累计时长与周期自动提醒，换芯一键重置）。
3. 网页端打印工作台新增「分层任务编排」与「实时防拉丝微调」：打印过程中可随时预约指定层暂停换料或分段调速，并实时微调回抽行程与速率，无需重新切片即可优化表面质量。
4. 高精度接触探针算法全面强化：升级紧致聚类异常点剔除、180°C 热端高温防烫保护锁与匀速接触段校验，进一步提升首层调平一致性与平台安全性。
5. 开发者模式新增「声学与精密诊断」面板：集成传感器姿态自检、整机共振阻尼分析、定点扫频异响定位与高速零丢步验收；同时增强网络分级自愈守护与固件包目录级升级兼容性。

---

## v0.7.45 (2026-12-30)

- 组件：panel `0.7.45` / stack `2026.12.30.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.45 更新说明（面板 0.7.45 / 软件栈 2026.12.30.1 / 网页端 v2.12.0-ncpsky.71）

【重点修复：打印与预热期间网页端/触摸屏无法修改温度等数值问题】
1. 修复网页端（Mainsail）打印中/预热中无法手动修改喷嘴/热床目标温度的问题：目标温度输入框改为独立编辑草稿与短时锁定，不再因实时温度或状态刷新被反复重置回旧值；支持手机/平板虚拟键盘「前往」键与失焦自动提交、Esc 取消，并按安全温度上限自动限幅。
2. 同步修复网页端打印中「打印速度比例」输入框被状态刷新覆盖的问题，以及顶部速度/流量 ± 步进连点不累加、Z 轴滑块拖动回弹与 X/Y/Z 绝对定位输入被位置刷新覆盖的问题。
3. 优化触摸屏打印中参数调节体验：喷嘴/热床目标温度、打印速度与冷却风扇统一加入短时乐观锁，消除 1 秒状态轮询导致的连点步进不累加或数值短暂闪回；修复数字键盘空输入确认状态清理细节。

---

## v0.7.44 (2026-12-29)

- 组件：panel `0.7.44` / stack `2026.12.29.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

v0.7.44 更新说明（面板 0.7.44 / 软件栈 2026.12.29.1 / 网页端 v2.12.0-ncpsky.70）

【重点修复：彻底解决固件更新卡住、无法更新问题】
1. 新增内置国内高速镜像自动兜底（gh-proxy.com / ghfast.top）：免配代理也能正常检查与高速下载；即使原代理节点失效，也会自动秒切镜像，不再长时间卡死在 8%。
2. 下载改为 64 KB 流式分块传输：实时显示已下载大小与实时网速，并加入低速停滞自动切换源机制；下载阶段支持随时点击「取消更新」。
3. 触摸屏与网页端防卡死加固：
   - 修复网页端（Mainsail）已是最新版仍误弹「发现新版本」的 bug，并补齐网页端实时升级进度条、状态轮询与取消按钮；
   - 修复触摸屏启动更新瞬间的状态竞态，且当后台服务异常失联时自动退出遮罩防死屏。
4. 修复底层系统级更新隐患：
   - 彻底消除原厂 /etc/profile.d/bash_completion.sh 末尾异常 bash 导致的登录 Shell 挂死，以及 /etc/hosts 缺主机名导致的 sudo 延迟，升级重启后自动修复系统环境；
   - 系统依赖已满足时自动跳过 Debian 10 失效 apt 源，不再因 404 源卡顿。

【包含 v0.7.43 共振补偿（Input Shaper）精度修复】
5. 共振测试改为纯脉冲激振（sweeping_period=0, accel_per_hz=40），消除 T1 Max 三角洲效应器 87 Hz 垂向弹跳假峰与 128 Hz 假峰，恢复对称 ~40 Hz MZV 拟合与 4600 mm/s² 推荐加速度。
6. 补齐竖装加速度计轴映射（axes_map=x,z,-y），软件 SPI 采样率优化至 1600 Hz，大幅降低 MCU 负载并消除无效字节；同步修复 32 位 MCU 时钟回绕与单轴重测状态锁死问题。

---

## v0.7.43 (2026-12-28)

- 组件：panel `0.7.43` / stack `2026.12.28.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

T1Max OTA 0.7.43 (panel 0.7.43 / stack 2026.12.28.1): fix Input Shaper resonance calibration — switch [resonance_tester] to pure-pulse excitation (sweeping_period=0, accel_per_hz=40) eliminating 87 Hz Delta effector Z-bounce & 128 Hz false peaks (restores clean symmetric MZV ~40/42 Hz @ 0.0% vibrs, recommended accel 4600 mm/s^2); add [adxl345] axes_map=x,z,-y for vertically mounted sensor; lower software-SPI rate 3200->1600 Hz cutting MCU load from 192% to 96% with zero invalid bytes; fix 32-bit MCU clock wrap in ncpsky_shaper_mcu.py, per-axis accel tracking in ncpsky_print_limits.py, and CalibratePage UI copy.

---

## v0.7.42 (2026-12-22)

- 组件：panel `0.7.42` / stack `2026.12.23.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

T1Max full OTA 0.7.42 (panel 0.7.42 / stack 2026.12.23.1 / mainsail v2.12.0-ncpsky.69): per-print adaptive leveling toggle (one-shot override + quick Z probe when skipped), Exclude Object (300mm bed UI), live speed/fan/boxfan/safe Z-offset tuning workbench, stage trail reset & safe Z>=50mm lift after probe error, 3C PID preheat settle tolerance, P0 fixes (PLR gcode crash, save_variables atomic write + .bak boot recovery, ThreadingHTTPServer on :7126), P0 log-bloat & OTA anti-deadlock, QML/Web perf & modular cleanup.

---

## v0.7.40 (2026-12-13)

- 组件：panel `0.7.39` / stack `2026.12.14.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

Fix boot-time Moonraker race in OTA startup housekeeping (background retry for reconcile_live_printer_cfg / baseline restore) — panel 0.7.39 / firmware 0.7.40.

---

## v0.7.39 (2026-12-13)

- 组件：panel `0.7.38` / stack `2026.12.14.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

CRITICAL SAFETY FIX (0.7.39 / panel 0.7.38 / stack 2026.12.14.1): fix delta_calibrate radius 168->130 & edge preload Y150/X-150->Y125/X-125 inside 150mm bed; fix Klipper SAVE_CONFIG shadowing & 64->32 microstep height*_pos scaling in printer_cfg_merge + boot-time reconcile_live_printer_cfg; fix ncpsky_quiet legacy stealth migration & stack LF normalization; enforce safety_gate.py on build & publish.

---

## v0.7.38 (2026-12-12)

- 组件：panel `0.7.37` / stack `2026.12.12.1` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

Ultrasonic SpreadCycle (toff=3, tbl=1, tpfd=0) at safe 2.0/1.0 A + 32 ustep towers (zero skip at 500 mm/s @ 20000 mm/s^2), fix G28 pwm_reg=1 lockup and NCPSKY_CALIBRATE_TILT post-calibrate homing (stack 2026.12.12.1 / firmware 0.7.38).

---

## v0.7.37 (2026-12-05)

- 组件：panel `0.7.37` / stack `2026.12.06.4` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

Fix PROBE_HEIGHT wiping saved user Z-offset (preserve save_variables gcode_offsets.z idempotently; stack 2026.12.06.4 / panel 0.7.36). Includes delta_calibrate radius 130 and Coast-PID fixes.

---

## v0.7.36 (2026-12-05)

- 组件：panel `0.7.36` / stack `2026.12.06.2` / mcu `mcu-20261128r` / system `sys-2026.11.24.3`

Coast-aware median-filtered PID + hardened PID_CALIBRATE (fast heat-up, <1C overshoot, spike-free steady state; stack 2026.12.06.2 / panel 0.7.36). Includes 2026.12.06.1 accel & filament debounce fixes.

---
