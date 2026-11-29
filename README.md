# RecoveryGround

**装配视频中的组件状态识别**

装配动作做完以后，零件仍可能漏装或装错。RecoveryGround 利用多视角视频逐时刻跟踪 17 个组件，辅助定位需要复核的部位。

[查看一页图解（PDF）](RecoveryGround-overview.pdf) · [下载 VTPQ-State 完整汇报（33 页 PPTX）](VTPQ-State-33-slide-presentation.pptx)

## VTPQ-State 模型架构

模型分别编码当前画面、历史变化、程序关系和组件身份，再融合四类信息，为每个组件输出三种状态的概率。

![VTPQ-State 将视觉、时序、程序和组件查询四个分支融合后，解码为组件状态](assets/vtpq-state-architecture.png)

## 项目进展

已在公开装配视频数据上运行识别与评估流程，重点关注装错或未完成被误报为已完成的情况。一页图解中包含同一段 IMPACT 视频的两帧画面和模型输出示例。
