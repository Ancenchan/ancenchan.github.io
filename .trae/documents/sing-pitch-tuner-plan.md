# Sing 音调仪实现计划

## Context

在空仓库 `/workspace/sing`（已关联 https://github.com/Ancenchan/sing）中实现「Vocal 简易音调仪」Web 应用：麦克风实时检测音高并展示（Hz、音名、滚动轨迹曲线、统计），左右两侧音名刻度点击可播放标准音。参考用户提供的手机截图：深色背景 + 明黄主题、圆角卡片、大圆形录音按钮。用户已确认：Vue3 + Vite、不做录音回放、完成后 commit 并 push 到 GitHub。

环境：Node v24.1.0 / npm 11.4.2，zsh，非交互沙箱。

## 技术栈

Vue 3 + Vite + TypeScript，无 UI 框架 / Pinia / 第三方音高库，手写 CSS。依赖仅 vue、vite、@vitejs/plugin-vue、typescript、vue-tsc。

## 文件结构

```text
/workspace/sing/
├── index.html / package.json / vite.config.ts / tsconfig.json / .gitignore
└── src/
    ├── main.ts / App.vue / styles.css
    ├── components/
    │   ├── PitchChart.vue      # Canvas 网格 + 黄色滚动轨迹 + 横轴秒数
    │   ├── NoteScale.vue       # 左右复用的音名刻度按钮列，可点击发声
    │   └── StatsBar.vue        # 时长 / 最低音 / 最高音 / 音域跨度
    ├── composables/
    │   └── usePitchSession.ts  # 录音会话状态机与数据
    └── audio/
        ├── notes.ts            # MIDI ↔ 频率 ↔ 音名 ↔ 音分（A4=440Hz）
        ├── pitchDetector.ts    # 纯算法：归一化自相关 ACF
        ├── tonePlayer.ts       # 振荡器播放标准音
        └── demoSource.ts       # 仅 dev 环境 ?demo=1 动态加载的合成信号源
```

## 核心设计

### 音高检测（pitchDetector.ts）
- 归一化自相关 ACF + RMS 静音门限 + 抛物线插值，纯函数不依赖 DOM/Vue。
- 参数：AnalyserNode 时域 2048 样本；采样率取 audioContext.sampleRate（不写死）；检测范围 80–1000Hz；RMS 门限 0.01；相关度 ≥0.85；选「第一个达到最高峰 90% 的局部峰」避免低八度误判；显示用最近 3 个有效值中位数抑抖。
- 流程：去均值 → RMS 门限 → 延迟范围（sampleRate/1000 ~ sampleRate/80）归一化相关 → 峰值选择 → 抛物线插值 → 频率/MIDI/音分。
- 检测节奏约 30 次/秒（rAF 内按时间跳帧）；连续 2 帧无效才断线，单帧失败保持上次读数。

### 会话（usePitchSession.ts）
- 状态机 idle / requesting / recording / stopped / error；start / stop / reset；卸载时释放 rAF、Track、节点、AudioContext。
- 采样记录 `{ time, midi | null }`（null 为静音断点）；时间用 performance.now()；时长含静音，停止冻结。
- 最低/最高 MIDI 独立累计（不从滚动窗口反推）；跨度 = (max-min)/12 保留 1 位小数；无有效数据显示 `--`。
- 停止后再开始 = 新会话；重置清空全部。

### 轨迹图（PitchChart.vue）
- 纵轴固定 E2–C6（MIDI 40–84），按 MIDI 连续值映射 Y，超范围点断线；横轴 30 秒滚动窗口（不足 30s 从 0 生长，超过后滚动），每 5s 网格。
- 静音段断线不跨连；当前点画黄色圆点；2px 圆角连线。
- ResizeObserver + devicePixelRatio（上限 2）保证清晰度。
- 左右刻度（NoteScale.vue）用 HTML 按钮：按最小垂直间距抽稀标签（优先自然音，当前音/极值音强制显示）；当前音黄底高亮，播放中黄色描边脉冲，两状态不互相覆盖；仅可见标签可点击。

### 点击发声（tonePlayer.ts）
- 独立惰性创建的 AudioContext（与麦克风 Context 分离）；sine 振荡器 + GainNode；麦克风绝不接 destination。
- 包络：峰值 0.15，10–15ms 淡入，保持至 0.85s，150ms 淡出，总长约 1s。
- 单声部最新优先：新点击将旧音 20–30ms 快速淡出后停止，用播放编号防止旧 onended 误清新状态；重复点击同音重新触发。
- 点击处理直接调用 AudioContext.resume()（浏览器手势策略）。

### UI（App.vue / styles.css）
- 深色 `#0d0f14` 背景、明黄 `#f0c940` 主色、圆角卡片；布局仿截图：标题「Vocal 简易音调仪」→ 当前音高（Hz 大字号 + 音名 + 状态点）→ 音域徽章（如 D3 - G#4）→ 图表（左刻度 + Canvas + 右刻度）→ 统计栏 → 大圆形黄色录音按钮 + 重置按钮。
- 手机竖屏优先、桌面限最大宽度；100dvh + 底部安全区 + focus-visible 样式；错误红色文字提示（含麦克风权限拒绝引导）。

## 实现步骤

1. 脚手架：在 /workspace/sing 内生成 Vite Vue-TS 结构（保留 .git），npm install，配置 .gitignore（node_modules、dist）。
2. 纯音频工具：notes.ts + pitchDetector.ts，用 220/440/880Hz 合成信号验证换算与八度。
3. usePitchSession：麦克风申请、检测循环、状态切换、统计、资源清理。
4. 静态 UI：App.vue + StatsBar + styles.css。
5. PitchChart + NoteScale：网格、滚动、断线、DPR、刻度高亮。
6. tonePlayer：包络、快速点击替换、播放高亮联动。
7. demoSource（dev-only ?demo=1）：合成正弦滑音 + 静音段走真实 ACF 流程，供沙箱验证。
8. 验证（见下）→ git add/commit → 统一分支为 main → push 到 https://github.com/Ancenchan/sing（沿用已登录的 gh 凭据）。

## 验证

- `npm run build`（vue-tsc 类型检查 + vite build）零错误。
- `npm run dev -- --host 0.0.0.0` 启动后浏览器检查：手机 390×844 与桌面 1280×800 两视口无溢出/重叠；`?demo=1` 下 Hz/音名正确、曲线滚动、静音断线、统计正确、停止冻结、重置清空；快速点击刻度播放高亮跟随最新点击且无控制台报错。
- 沙箱无真实麦克风/扬声器，真机验收留给用户：localhost 或 HTTPS 打开，用钢琴/标准音校准 A4=440Hz，测试权限拒绝、停止重开等场景。
- 不创建 README 等文档文件；提交前确认无凭据入库。

## 风险

- 自动播放策略：录音与发声均由用户点击触发并立即 resume()。
- 低音不稳：必要时 buffer 2048→4096，接口不变。
- ACF 八度误判：首峰 90% 规则缓解，后续可换 MPM 不改 UI。
- 标准音被麦克风二次采集：发声低音量，建议用户戴耳机测试。
