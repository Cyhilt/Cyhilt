# Cyhilt　/　产品、数据与质量工程

网络工程专业在读。我喜欢把产品问题做成可以动手验证的小实验，也做日常用得上的工具。

## 独立项目

| 项目 | 想解决的问题 | 点击在线体验 |
| --- | --- | --- |
| [Agent Trace Check](https://github.com/Cyhilt/agent-trace-check) | 助手说「已预约」，工具真的成功了吗？ | [查看第 4 次调用的重复预约证据](https://cyhilt.github.io/agent-trace-check/) |
| [Funnel Shift](https://github.com/Cyhilt/funnel-shift) | 两端的转化率都提高了，为什么整体反而下降？ | [调整流量占比，复算 31% → 49%](https://cyhilt.github.io/funnel-shift/) |
| [MeetGrid](https://github.com/Cyhilt/meetgrid) | 组员每半小时都有人空闲，为什么还是约不上会？ | [勾选空闲时间，导出日历](https://cyhilt.github.io/meetgrid/) |

## [模型评测实验集](https://github.com/Cyhilt/ai-eval-lab)

![同一段视频的首帧、中间帧和末帧。杯身的白色星形在中间帧消失。](https://raw.githubusercontent.com/Cyhilt/ai-eval-lab/main/assets/timeline.png)

同一只杯子，首尾两帧都有星星，第 2.5 秒却看不到。对 18 条合成视频做抽帧对照，首尾检查只检出 6 条预设异常中的 1 条。把检查频率改为每秒 4 帧，6 条都能检出。

**如果图案只消失 0.1 秒呢？** 在 20 fps 的时间轴上枚举 99 个可能的起点，每秒抽 4 帧只能覆盖其中 39 个。这个差异说明，测试集需要覆盖不同的异常时长。

[查看视频实验](https://github.com/Cyhilt/ai-eval-lab/tree/main/frame-audit)　·　[查看逐条结果](https://github.com/Cyhilt/ai-eval-lab/blob/main/frame-audit/results.csv)

### 搜索复核与音频验证

| 项目 | 评测问题与方法 | 工具 |
| --- | --- | --- |
| [商品搜索质量复核](https://github.com/Cyhilt/ai-eval-lab/tree/main/search-review) | 同样标价 9.9 元，一款只能买到保护套，另一款能买到整副耳机。用 18 条模拟样本核对证据，区分误判、漏判和待核验。 | Excel、SQL、JavaScript |
| [音频分类跨声源验证](https://github.com/Cyhilt/ai-eval-lab/tree/main/audio-validation) | 固定 144 条合成测试片段，比较训练时见过和未见过相同声源的表现。近满告警命中数从 48/48 降至 30/48。 | Python、NumPy、KNN |

[下载实验集](https://github.com/Cyhilt/ai-eval-lab/archive/refs/heads/main.zip)，解压后打开根目录的 `index.html`，可调整抽帧频率、复核商品样本或切换告警阈值。

实验和回归用例使用合成或模拟数据，结果仅反映各仓库中注明的测试条件。
