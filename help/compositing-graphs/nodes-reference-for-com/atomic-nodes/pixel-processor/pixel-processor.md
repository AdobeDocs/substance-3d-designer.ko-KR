---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: 고급 텍스처 조작을 위해 사용자 정의 표현식을 사용하여 개별 픽셀을 처리하려면 픽셀 프로세서 노드를 사용합니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 픽셀 프로세서
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 1%
---

# 픽셀 프로세서

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: 픽셀 프로세서](../atomic-nodes.resources/comp_pixelprocessor.png "Atomic node: 픽셀 프로세서"){width="200px"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

각 픽셀의 값이 지정된 [Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)의 결과인 이미지를 생성합니다.

이 픽셀 프로세서를 사용하면 선택적 입력에서 출력으로 반환되는 모든 픽셀에 대해 사용자 정의 함수를 실행할 수 있습니다.

그래프 내에서 모든 수학적 연산을 실행하고 결과를 반환할 수 있으므로 가장 활용도가 높은 노드입니다.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="픽셀 프로세서 툴팁" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

[FX-Map](../../../../function-graphs/fxmaps/fxmaps.md)과(와) 마찬가지로 어떤 작업도 수행하려면 내부 기능을 설정해야 합니다. 픽셀 프로세서가 FX-Map과 다른 점은 패턴 모양과 배치를 제어하는 여러 기능을 통해 패턴 배치에만 초점을 맞추지 않는다는 것입니다. 대신, 단일 함수는 모든 픽셀에 대해 병렬로 실행되며, 여기서 각 픽셀은 그것의 이웃들의 계산 결과들을 인식하지 못한다.

픽셀 프로세서는 단일 값에서만 실행되며 픽셀 프로세서에 비해 최적화를 제공할 수 있는 [값 프로세서](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)과(와) 유사합니다.

노드 기반 편집기에서 [셰이더](../../../../learning-tutorials/essentials/glossary/glossary.md#s) 함수를 만드는 데 사용되는 모든 사용자의 경우 픽셀 프로세서에서 익숙한 환경을 제공해야 합니다.

>[!TIP]
>
> 픽셀 프로세서 및 [Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)를 시작하려면 아래의 [샘플 프로젝트](#sample-projects) 섹션을 참조하세요.
> 이러한 유형의 그래프를 사용하여 작업하고 수학적 연산을 수행하면 이 노드에서 모든 것을 가져올 수 있습니다.
>
> [값 프로세서](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) 노드도 알아보기 시작하는 데 좋습니다.
> 
> 또한 [UV](../../../../learning-tutorials/essentials/glossary/glossary.md#u), [텍스처 샘플링](../../../../learning-tutorials/essentials/glossary/glossary.md#t) 및 벡터의 개념을 익히는 것이 좋습니다.


## 매개변수

|  |  |
| --- | --- |
| <b>색상 모드</b> *부울* | 회색 음영과 색상 출력 이미지 사이를 전환합니다. |
| <b>픽셀 단위 함수</b> *부동/부동4* | 출력 이미지의 픽셀당 [Substance 함수 그래프](../../../../function-graphs/the-function-graph/the-function-graph.md)가 평가되었습니다.   <b>$pos</b> 변수로 설정된 [Get 부동2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) 노드를 사용하여 현재 픽셀의 [정규화](../../../../learning-tutorials/essentials/glossary/glossary.md#n) 위치에 액세스합니다. |

## 입력 커넥터

|  |  |
| --- | --- |
| <b>입력 이미지 #</b> *회색 음영/색상* | [샘플 색상](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 또는 [샘플 회색 음영](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) 노드를 사용하여 지정된 색인의 입력에 있는 값에 액세스합니다. |


## 예

*곧 출시 예정*


## 샘플 프로젝트

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>
