---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/blend.html"
breadcrumb-title: ""
description: 합성 효과를 만드는 데 다양한 혼합 모드를 사용하여 두 텍스처를 혼합하려면 혼합 노드를 사용합니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Blend
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 혼합
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '329'
ht-degree: 8%
---

# 혼합

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: 혼합](blend.resources/comp_blend_1.png "Atomic node: 혼합"){width="100%"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

지정된 혼합 모드와 선택 사항인 마스크를 사용하여 두 이미지를 결합합니다.

모든 Atomic 노드 중 가장 유용한 노드이며, [Substance 3D Designer](https://www.adobe.com/kr/products/substance3d-designer.html)에서 작성하는 거의 모든 그래프가 이 노드를 사용합니다.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="blend.resources/blend-tooltip.gif" alt="혼합 도구 설명" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

이 기능은 [Substance 3D Painter](https://www.adobe.com/kr/products/substance3d-painter.html) 또는 [Photoshop](https://www.adobe.com/ch_fr/products/photoshop/landpa.html)에서 상위 레이어에 설정한 혼합 모드를 통해 서로 혼합되는 두 개의 레이어를 포함하는 것과 비슷합니다.

>[!TIP]
>
> [이 전용 페이지](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md)의 혼합 노드에서 사용할 수 있는 혼합 모드에 대해 알아봅니다.



## 매개변수

|  |  |
| --- | --- |
| <b>불투명도</b> *부동* | 배경에 혼합되는 전경 레이어의 불투명도입니다. 불투명도 입력에 대해 독립적으로 작동하고 이에 대한 추가 승수 역할을 합니다. |
| <b>혼합 모드</b> *정수* [정적](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | 사용할 혼합 작업을 설정합니다.   혼합 모드에 대한 [전용 페이지](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md)를 참조하십시오. |
| <b>알파 혼합</b> *정수* [정적](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | 색상 입력에 알파 채널이 있는 경우 혼합 동작을 결정합니다.<ul data-preserve-html="true"> <li data-preserve-html="true">소스 알파 사용</li> <li data-preserve-html="true">알파 무시</li> <li data-preserve-html="true">직선 알파 혼합</li> <li data-preserve-html="true">미리 곱하기 알파 혼합</li> </ul> |
| <b>자르기 영역</b> *부동4* [정적](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | 추가 불투명도 마스크처럼 작동하는 사용자 정의 자르기 영역을 설정할 수 있습니다. 자른 모든 영역에는 배경만 표시됩니다. |

## 입력 커넥터

|  |  |
| --- | --- |
| <b>전경</b> *회색 음영/색상* | 혼합 작업의 위쪽 또는 전경 레이어입니다. |
| <b>배경</b> 기본 *회색 음영/색상* | 혼합 작업의 아래쪽 또는 배경 레이어입니다. |
| <b>불투명도</b> *회색 음영* | 선택적 Alpha 마스크 입력입니다. |

>[!IMPORTANT]
>
> 혼합 노드에는 연결에 따라 회색 음영과 색상 간에 전환하는 동적 입력이 있습니다.<b> 혼합 노드는 같은 유형</b>의 두 입력만 혼합할 수 있습니다.
> 
> 색상과 회색 음영 입력을 전경과 배경에 연결하면 빨간색 연결 점선이 표시되어 계산 오류가 있음을 나타냅니다.
> 
> 이는 신규 사용자가 색상 및 회색 음영 연결 문제를 겪는 가장 큰 이유입니다. 두 연결 모두 동일한 유형인지 확인하십시오!


## 예

*곧 출시 예정*
