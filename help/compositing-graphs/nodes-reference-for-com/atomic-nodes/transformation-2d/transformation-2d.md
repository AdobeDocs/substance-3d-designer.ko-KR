---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/transformation-2d.html"
breadcrumb-title: ""
description: 2D 변환 노드를 사용하여 평행 이동, 회전 및 비율 조정을 비롯한 2D 변형을 텍스처에 적용합니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Transformation 2D
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 2D 변환
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 5%
---

# 2D 변환

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: 2D 변환](transformation-2d.resources/comp_transformation_1.png "Atomic node: 2D 변환"){width="100%"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

2D 변환 매트릭스를 이미지에 적용합니다(변환, 회전, 크기 조정, 대칭, 기울이기).

Photoshop의 변환(Ctrl-T) 또는 Substance 3D Painter의 2D 매핑 조작기와 상당히 유사합니다.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="transformation-2d.resources/transformation2d-tooltip.gif" alt="transformation-2d 도구 설명" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

이것은 매우 유용하고 널리 적용되는 노드로서 타일링을 증가시키고, 특정 위치에 타일링을 제거하고, 이미지를 배치하거나, 입력을 분쇄하는 등의 작업을 할 수 있습니다.

그러나 특정 응용 프로그램에 대해 완벽한 일치는 될 수 없으므로 다음 노드가 관심 있을 수 있습니다. [Safe](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/safe-transform/safe-transform.md), &lbrace;non-Square[Quad](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/non-square-transform/non-square-transform.md), &lbrace;quad[&#x200B; 및 &lbrace;quad&lbrace;trapezoid](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/trapezoid-transform/trapezoid-transform.md).[&#128279;](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/quad-transform/quad-transform.md)


>[!TIP]
>
> 타일링 비활성화
> 
> &#39;타일링 모드&#39; [기본 매개 변수](../../../../learning-tutorials/essentials/glossary/glossary.md#base-parameter)의 [상속 메서드](../../../../learning-tutorials/essentials/glossary/glossary.md#inheritance)를 &#39;절대&#39;로 설정한 다음 매개 변수 값을 &#39;타일링 없음&#39;으로 설정할 수 있습니다.
> 
> ![](transformation-2d.resources/tilingmode.png)

>[!NOTE]
>
> 노드의 속성에서 배율 조정 및 회전 값은 *현재 변환에 상대적인 값*&#x200B;이며 &#39;적용&#39; 단추를 클릭하기 전까지 2D 보기에 적용되지 않습니다.


## 매개변수

|  |  |
| --- | --- |
| <b>변환 행렬</b> *부동4* | 직접 편집을 위해 기본 매트릭스 변환을 엽니다. 회전 및 배율 조정을 변경할 수 있습니다. 2D 보기의 gizmo를 통해 조정할 수도 있습니다.   경고: 뷰와 직접 관련이 없으며 단계에 적용할 수 있는 상대 조정입니다. |
| <b>오프셋</b> *부동2* | 이미지의 2D 변위를 정의합니다. 위치 또는 오프셋을 변경할 수 있습니다. 2D 보기의 gizmo를 통해 조정할 수도 있습니다.   2D 보기 출력과 직접 관련이 있습니다. |
| <b>맵 모드</b> *정수* | 수동 [mipmap](../../../../learning-tutorials/essentials/glossary/glossary.md#mipmap) 수준으로 전환할 수 있습니다. 이 수준은 텍스처 필터링을 사용하여 이미지의 아티팩트를 줄입니다. |
| <b>밉맵 레벨</b> *정수* | 사용할 [mipmap](../../../../learning-tutorials/essentials/glossary/glossary.md#mipmap) 수준을 설정합니다.     *Mipmap 모드가 &#39;수동&#39;으로 설정된 경우 사용 가능* |
| <b>매트 색상</b> *부동4* | 변형 타일링을 비활성화할 때 배경으로 사용되는 색상입니다. 즉, 변환 입력이 출력의 영역을 포함하지 않을 때 사용되는 색입니다.   RGBA 색상으로 작업하는 경우 투명하게 만들 수 있습니다. |
| <b>필터링</b> *정수* | 사용된 다운샘플링 방법을 설정합니다. 밉맵 레벨이 감소하는 경우 특히 잘 작동하지 않습니다. |

## 입력 커넥터

|  |  |
| --- | --- |
| <b>입력</b> 기본 *회색 음영/색상* | 이미지에 변환을 추가해 주세요. |


## 예

*곧 출시 예정*
