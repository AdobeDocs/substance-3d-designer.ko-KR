---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: 비트맵 텍스처를 사용하여 비트맵 이미지를 가져와 Substance 합성 그래프의 노드로 사용할 수 있습니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 비트맵
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# 비트맵

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: 비트맵](../atomic-nodes.resources/comp_bitmap.png "Atomic node: 비트맵"){width="200px"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

[비트맵 리소스](../../../../resources/bitmap-resource/bitmap-resource.md)를 그래프에 로드합니다.

이 노드는 [비트맵](../../../../learning-tutorials/essentials/glossary/glossary.md#b)을 그래프로 가져오거나 [비트맵 페인팅 도구](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)와 함께 사용할 새 비트맵을 만드는 데 사용됩니다.

이 노드를 만드는 몇 가지 방법이 있으며, 이 방법은 모두 [리소스 연결과 가져오기의 차이점](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)을 이해해야 합니다.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="비트맵 도구 설명" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

노드를 처음부터 만들거나 지원되는 형식의 [비트맵](../../../../learning-tutorials/essentials/glossary/glossary.md#b)을 그래프 보기로 놓아 만들 수 있습니다.

>[!TIP]
>
> 생성하거나 가져온 8비트 비트맵은 [2D 보기](../../../../interface/2d-view/2d-view.md) 도크에서 [비트맵 페인팅 도구](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)를 사용하여 페인팅할 수 있습니다.

>[!IMPORTANT]
>
> 이 노드는 외부 리소스에 종속되므로 해당 노드를 사용할 때 유의해야 할 몇 가지 사항이 있습니다.
> 
> * 비트맵 노드는 색상이나 회색 음영을 반환할 수 있지만 리소스가 회색 음영 비트맵인 경우에도 기본적으로 색상이 사용됩니다. 이는 그래프 성능과 복잡성에 영향을 줄 수 있으므로 필요한 경우 항상 &#39;회색 음영&#39; [색상 모드](#parameters)로 전환해야 합니다.
> * 비트맵 노드를 삭제해도 [패키지](../../../../learning-tutorials/essentials/glossary/glossary.md#p)에서 [비트맵 리소스](../../../../resources/bitmap-resource/bitmap-resource.md)은(는) 삭제되지 않으며 [탐색기](../../../../interface/the-explorer-window/the-explorer-window.md)에서 수동으로 삭제해야 합니다.
> * 반면에 탐색기에서 [비트맵 리소스](../../../../resources/bitmap-resource/bitmap-resource.md)을 삭제할 때는 주의해야 합니다. 이 리소스는 캐시에 유지되므로 해당 세션의 그래프에서 계속 작동하지만 다음에 [패키지](../../../../learning-tutorials/essentials/glossary/glossary.md#p)를 로드할 때 리소스가 누락된 것으로 표시됩니다.
> * Substance 그래프가 [조리](../../../../learning-tutorials/essentials/glossary/glossary.md#c)되면 비트맵 해상도는 원래 크기를 기반으로 하지 않고 그래프 내의 해상도로 고정됩니다. 비트맵 노드의 &#39;출력 크기&#39; [기본 매개 변수](../../../../learning-tutorials/essentials/glossary/glossary.md#b)에서 &#39;Absolute&#39; [상속 방법](../../../../learning-tutorials/essentials/glossary/glossary.md#i)을 사용하고, 노드 뒤에 [노드를 D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)(상대 부모)로 설정)(즉, 호스트 그래프의 해상도)하도록 설정하는 것이 좋습니다.


## 매개변수

|  |  |
| --- | --- |
| <b>색상 모드</b><br>부울 | 노드의 출력 유형을 결정하며 컬러 또는 회색 음영으로 돌아갑니다. |
| <b>패키지 리소스 경로</b><br>문자열 | 노드에서 참조하는 [비트맵 리소스](../../../../resources/bitmap-resource/bitmap-resource.md)의 경로입니다.   수동으로 입력하지 않고 탐색기에서 리소스를 복사하여 매개 변수 텍스트 필드에 붙여넣거나, [탐색기](../../../../interface/the-explorer-window/the-explorer-window.md)에서 직접 그래프의 비트맵 노드로 비트맵 리소스를 끌어서 놓는 것이 좋습니다. |
| <b>크기 조정 모드</b><br>정수 | 출력 캔버스 내에서 비트맵의 크기를 조정하는 방법을 제어합니다.<ul><li><b>늘리다:</b> 완전히 캔버스를 채웁니다.</li><li><b>종횡비 유지:</b> 원본 종횡비를 유지하면서 캔버스에 맞게 이미지 크기를 조정합니다.</li><li><b>크기 조정 없음:</b> 비트맵의 크기를 조정하지 않습니다. 그러면 비트맵이 캔버스보다 큰 경우 잘립니다.</li></ul> |
| <b>크기 조정 방법</b><br>정수 | 크기 조정 시 비트맵을 필터링하는 방법:<ul><li><b>매끄럽게:</b> 보다 매끄럽지만 흐린 모양을 위해 인접 픽셀과 보간하는 쌍선형 필터링을 적용합니다.</li><li><b>가장 가까운 값:</b> 가장 가까운 픽셀의 값을 그대로 적용하여 보다 선명하면서도 앨리어스 모양을 만듭니다.</li></ul> |
| <b>맞춤</b><br>정수 | 비트맵이 출력 캔버스에 채워지지 않을 때 해당 비트맵을 배치하는 방법입니다.<ul><li><b>가운데:</b> 비트맵을 출력 캔버스의 가운데에 맞춥니다.</li><li><b>왼쪽 위:</b> 비트맵을 출력 캔버스의 왼쪽 위 모퉁이에 맞춥니다</li></ul><i>참고:</i> <b>크기 조정 모드</b>가 <code>으로 설정된 경우 매개 변수는 무시됩니다.</code>. |
| <b>패딩 색상</b><br>부동 4 | 비트맵이 전체 출력을 포함하지 않을 때 빈 공간을 채우는 데 사용되는 색상입니다.<br><br><i>참고:</i> 이 매개 변수는 <b>크기 조정 모드</b>가 <code>크기 조정 모드로 설정된 경우 무시됩니다.</code>. |


## 추가 기능

### 비트맵 페인팅 도구

Designer에서 비트맵을 편집할 수 있습니다. [이 섹션](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)의 편집 도구에 대해 자세히 알아보세요.

### UDIM 컨텍스트

UDIM 컨텍스트에서 Substance 그래프로 작업할 때 UDIM 템플릿으로 설정된 비트맵 리소스를 참조하는 비트맵 노드가 자동으로 현재 UDIM 타일에 대한 올바른 이미지를 선택합니다.


## 예

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="크기 조정 모드:" />
            <i>크기 조정 모드:</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="크기 조정 모드: 종횡비 유지" />
            <i>크기 조정 모드: 종횡비 유지</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="크기 조정 모드: 크기 조정 없음" />
            <i>크기 조정 모드: 크기 조정 없음</i>
        </td>
    </tr>
</table>
