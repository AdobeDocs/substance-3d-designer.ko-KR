---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/value-processor.html"
breadcrumb-title: ""
description: 값 프로세서 노드를 사용하여 사용자 정의 조정을 위한 수학 연산을 사용하여 텍스처 값을 처리하고 조작할 수 있습니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Value processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 값 프로세서
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '170'
ht-degree: 3%
---

# 값 프로세서

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: 값 프로세서](../atomic-nodes.resources/comp_valueprocessor.png "Atomic node: 값 프로세서"){width="200px"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

[Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)를 계산하고 결과를 출력합니다.

이는 [픽셀 프로세서](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)과 비슷하지만, 모든 픽셀에 대한 함수를 계산하지 않고 단일 값만 계산하여 Substance 그래프에서 [사용할 수 있게 한다는 점에서 차이가 있습니다](../../../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md).

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="value-processor.resources/value-processor-tooltip.gif" alt="값 프로세서 도구 설명" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>


>[!TIP]
>
> 이 노드는 [Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)를 배울 수 있는 좋은 출발점입니다.
> 또한 이러한 유형의 그래프를 사용하여 작업하고 수학적 연산을 수행하면 이 노드에서 모든 것을 가져올 수 있다는 점을 고려하십시오.
> 
> [픽셀 프로세서](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) 노드 페이지에서는 함수 그래프로 작업할 수 있는 유용한 샘플 프로젝트를 제공합니다.


## 매개변수

|  |  |
| --- | --- |
| <b>값 프로세서 함수</b> *사용 가능한 모든 값 형식* | [Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)이(가) 출력 값을 계산하도록 평가되었습니다. |

## 입력 커넥터

|  |  |
| --- | --- |
| <b>입력 이미지 #</b> *회색 음영/색상* | [샘플 색상](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 또는 [샘플 회색 음영](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 노드를 사용하여 지정된 색인의 입력에 있는 값에 액세스합니다. |


## 예

*곧 출시 예정*
