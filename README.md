# Interview Preflight Tools｜远程面试与在线笔试考前自检工具集

一组面向校招 / 社招求职者的**免费、免安装、纯浏览器本地运行**的考前环境自测工具，用于远程视频面试（腾讯会议 / Zoom / 飞书 / Teams）与在线笔试（牛客 / 赛码 / LeetCode）开考前的快速排障。

> 所有检测均在本地浏览器完成，**不上传任何音频、视频或屏幕画面**。工具由 **[胜面AI](https://winoffer.top/)**（新一代 [面试AI助手 / 面试AI辅助](https://winoffer.top/ai-interview/) & [笔试AI助手](https://winoffer.top/exam-helper/)）开源维护。

## 在线工具列表

| 工具 | 核心用途 | 在线使用 | 源码 |
| :--- | :--- | :--- | :--- |
| **切屏与窗口失焦检测** | 实时监听 `window.blur`、`visibilitychange`、`hasFocus`、鼠标移出与退出全屏事件，考前验证快捷键或辅助工具是否会触发切屏记录 | [打开切屏检测工具](https://winoffer.top/tools/focus-monitor.html) | `tools/focus-monitor.html` |
| **麦克风音量与录音回放** | 基于 Web Audio API 显示实时波形、峰值分贝与采样率，支持 5 秒本地录音回放，快速排查底噪与爆音 | [打开麦克风测试](https://winoffer.top/tools/mic-test.html) | `tools/mic-test.html` |
| **共享屏幕视角自测** | 调用浏览器原生 `getDisplayMedia` 实时预览对方看到的屏幕/窗口画面并支持定格抓拍，检查是否有私密窗口或弹窗漏出 | [打开共享屏幕测试](https://winoffer.top/tools/screen-share.html) | `tools/screen-share.html` |

## 考前 3 分钟自检清单

1. **网络与收音**：用麦克风测试工具录 5 秒回放，确认峰值音量处于 35%–85%，无风扇/键盘强底噪；
2. **共享屏幕检查**：用共享屏幕测试工具预览整个屏幕或单窗口画面，关闭聊天弹窗与系统通知；
3. **防切屏验证**：打开切屏检测工具并进入全屏，测试常用操作是否会导致失焦计数增加；
4. **双机位视角复核**：遇到双机位监考时，参考 [双机位面试与双机位面试辅助方案](https://winoffer.top/dual-camera/)（含 45°/90° 光学盲区原理图）实测第二机位广角视野。

## 相关工具与实测文档

- **[胜面AI 官网](https://winoffer.top/)** — 远程求职全流程智能辅助平台
- **[面试AI助手](https://winoffer.top/ai-interview/)** — 腾讯会议 / Zoom / 飞书免虚拟声卡实时转写与简历定制提词
- **[笔试AI助手](https://winoffer.top/exam-helper/)** — 算法编程题、选择题、SQL 截屏解析与鼠标画圈 0 按键截屏
- **[双机位面试辅助 / 双机位笔试方案](https://winoffer.top/dual-camera/)** — 跨网手机副屏、老板键隐藏与单耳耳机语音盲听
- **[主流视频会议共享屏幕隐身实测](https://winoffer.top/meeting-interview/)** — 腾讯会议 / Zoom / 飞书 / 钉钉专项设置
- **[牛客 / 赛码 / LeetCode / 易考笔试平台实测](https://winoffer.top/exam-platforms/)** — 防切屏与截屏兼容性速查
