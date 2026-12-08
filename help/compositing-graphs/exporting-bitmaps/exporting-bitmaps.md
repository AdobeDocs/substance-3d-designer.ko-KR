---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: 외부 응용 프로그램 및 작업 과정에 사용할 텍스처 합성 그래프의 Substance 및 비트맵을 내보내는 방법을 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 비트맵 내보내기
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---

# 비트맵 내보내기

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

이 페이지에서는 Substance 3D Designer에서 다양한 비트맵 파일 포맷으로 내보내는 방법과 여러 UV 타일을 일괄적으로 내보내는 방법에 대해 설명합니다.[PSD 파일로 내보내기](../exporting-psd-files/exporting-psd-files.md)하려면 이에 대한 별도의 전용 페이지가 있습니다.

</td>
<td width="70%" style="border: 0;" valign="top">

![단순하게 내보내기](exporting-bitmaps.resources/exportflow.png "단순하게 내보내기")

</td>
</tr>
</table>


## 개념 내보내기

비트맵을 내보낼 때는 다음 사항에 유의하는 것이 좋습니다.

* 패키지가 아닌 **그래프에서 내보내기**&#x200B;합니다. 패키지는 이미지 콘텐츠를 스스로 생성하지 않습니다.
* 내보낸 비트맵의 수(및 해상도)는 그래프의 **출력**&#x200B;에 의해 결정됩니다.
* 모든 출력/비트맵에 대해 파일 유형이 설정됩니다.
* 내보내기가 [게시](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)와 다릅니다. 차이점을 잘 이해하세요!

## &#39;출력 내보내기&#39; 대화 상자 표시

내보낼 준비가 되면 내보내기 대화 상자에 액세스하는 방법은 두 가지입니다.

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[탐색기](../../interface/the-explorer-window/the-explorer-window.md) 창에서 그래프를 마우스 오른쪽 단추로 클릭하여 내보내고 **&quot;출력을 비트맵으로 내보내기&quot;**&#x200B;를 선택합니다.

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

[그래프 보기](../../interface/the-graph-view/the-graph-view.md)에서 도구 단추 ![](exporting-bitmaps.resources/tools-button.png)을(를) 클릭하고 **&quot;출력 내보내기...&quot;**&#x200B;를 선택합니다.

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## 텍스처 내보내기

&#39;출력 내보내기&#39; 대화 상자는 기본적으로 &#39;텍스처&#39; 탭으로 열리며, 이를 통해 그래프로 텍스처 출력을 내보낼 수 있습니다.
내보내기를 사용자 정의할 수 있는 옵션이 제공됩니다.

1. **대상:** 저장할 모든 파일의 위치입니다.
2. **형식:** 파일 형식이 내보낸 모든 파일에 사용되었습니다.
3. **패턴:** 메타데이터 키워드를 기반으로 파일 형식을 생성하는 제네릭 메서드입니다. 첫 번째 출력을 기반으로 하는 파일 이름의 예는 확인을 위해 아래와 같습니다.\
   다음은 사용 가능한 모든 옵션입니다.
   * `$(graph)` - 현재 그래프의 이름
   * `$(identifier)` - 현재 출력의 식별자
   * `$(description)` - 현재 출력 설명
   * `$(label)` - 현재 출력의 레이블
   * `$(user\_data)` - 현재 출력의 사용자 지정 사용자 데이터
   * `$(group)` - 현재 출력의 출력 그룹
   * `$(colorspace)` - 현재 출력의 색상 공간(*OCIO* 및 *Adobe ACE* [색상 관리](../../color-management/color-management.md) 모드에만 사용 가능)
4. **출력:** 그래프에서 특정 출력 및 출력 그룹을 켜거나 끕니다. 버튼은 모두 켜거나 끕니다. 하나의 비트맵만 변경된 경우 유용합니다.
5. **자동 내보내기:** 그래프 출력을 변경하는 즉시 자동으로 다시 내보내도록 토글 단추를 사용합니다. 현재 그래프에만 해당됩니다. 설정에 따라 무겁고 느릴 수 있습니다.
6. **내보내기:** 현재 설정으로 내보내거나 대화 상자를 닫습니다.

![출력 내보내기 대화 상자](exporting-bitmaps.resources/fromgraph-1.png "출력 내보내기 대화 상자"){align="center"}

>[!INFO]
> 
> 텍스처는 그래프에서 계산된 해상도로 내보내지며, 이러한 해상도는 그래프의 상위 해상도에서 상속되는 경우가 많습니다. [출력 크기](../../compositing-graphs/output-size/output-size.md) 페이지로 이동하여 Substance 그래프에서 이미지 해상도를 계산하는 방법에 대해 자세히 알아보세요.

## 배치 텍스처

Designer에서 UV-타일 메쉬를 사용하여 작업할 때 [내보내기] 대화 상자를 약간 다른 방식으로 사용하여 여러 UV-타일을 한 번에 일괄 내보낼 수 있습니다. 이 작업 과정을 이해하고 하나 이상의 UV 타일에 [Substance 그래프](../../compositing-graphs/substance-compositing-graphs.md)를 올바르게 할당했는지 확인하세요.\
일괄 처리 탭에서는 작업(상위) 해상도보다 더 빠르게 그래프를 내보낼 수 있습니다.

탐색기의 UV 타일 할당 그래프에서 *마우스 오른쪽 단추를 클릭*&#x200B;하거나 [도구] 단추를 사용할 때 그래프 보기에서 *특정 UV 타일 할당 그래프를 열기*&#x200B;했는지 확인하기만 하면 위에 설명된 것과 동일한 방법으로 대화 상자를 시작할 수 있습니다.

1. **일괄 처리 텍스처:** 표준 **텍스처** 탭 대신 이 탭을 선택해야 합니다. 그렇지 않으면 옵션 2-3을 사용할 수 없습니다.
2. **UV 타일:** 출력과 마찬가지로 특정 UV 타일 내보내기를 켜거나 끌 수 있습니다.
3. **[출력 크기](../../compositing-graphs/output-size/output-size.md):** 내보내기 해상도를 재정의하여 최대 크기로 내보내는 동안 더 작고 더 효율적으로 작업할 수 있습니다.

![출력 일괄 내보내기 대화 상자](exporting-bitmaps.resources/batch.png "출력 일괄 내보내기 대화 상자"){align="center"}

## MaterialX

[전용 페이지](../export-materialx/export-materialx.md)로 이동하여 그래프 출력을 [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m)(으)로 내보내는 방법에 대해 알아보세요.
