# Cyhilt · AI 产品与模型评测

网络工程在读。关注视频生成、搜索体验和音频分类中的评测问题，喜欢从可以复现的失败样本出发，检验指标能否反映真实使用中的风险。

[查看完整项目与代码](https://github.com/Cyhilt/ai-eval-lab)　·　[下载离线演示](https://github.com/Cyhilt/ai-eval-lab/archive/refs/heads/main.zip)

## 商品短视频中的图案什么时候消失了？

![同一段视频的首帧、中间帧和末帧。杯身的白色星形在中间帧消失。](https://raw.githubusercontent.com/Cyhilt/ai-eval-lab/main/assets/timeline.png)

同一只杯子，首尾两帧都有星星，第 2.5 秒却看不到。对 18 条合成视频做抽帧对照，首尾检查只检出 6 条预设异常中的 1 条。把检查频率改为每秒 4 帧，6 条都能检出。

**如果图案只消失 0.1 秒呢？** 在 20 fps 的时间轴上枚举 99 个可能的起点，每秒抽 4 帧只能覆盖其中 39 个。这个差异说明，测试集需要覆盖不同的异常时长。

[查看视频实验](https://github.com/Cyhilt/ai-eval-lab/tree/main/frame-audit)　·　[查看逐条结果](https://github.com/Cyhilt/ai-eval-lab/blob/main/frame-audit/results.csv)

## 更多项目

| 项目 | 评测问题与方法 | 工具 |
| --- | --- | --- |
| [商品搜索质量复核](https://github.com/Cyhilt/ai-eval-lab/tree/main/search-review) | 同样标价 9.9 元，一款只能买到保护套，另一款能买到整副耳机。用 18 条模拟样本核对证据，区分误判、漏判和待核验。 | Excel、SQL、JavaScript |
| [音频分类跨声源验证](https://github.com/Cyhilt/ai-eval-lab/tree/main/audio-validation) | 固定 144 条合成测试片段，比较训练时见过和未见过相同声源的表现。近满告警命中数从 48/48 降至 30/48。 | Python、NumPy、KNN |

三个项目均提供可复算的数据和脚本。下载解压后打开根目录的 `index.html`，可调整抽帧频率、复核商品样本或切换告警阈值。

项目由 AI 辅助开发，使用合成或模拟数据，实验结果仅适用于标明的测试条件。
