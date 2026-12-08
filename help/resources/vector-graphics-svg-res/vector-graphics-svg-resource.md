---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: 프로시저 재질 제작을 위해 Substance 3D Designer에서 SVG 벡터 그래픽을 리소스로 가져와서 사용합니다.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 벡터 그래픽(SVG) 리소스
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# 벡터 그래픽(SVG) 리소스

Substance 3D Designer은 SVG 형식(크기 조절 가능 벡터 그래픽)을 통해 제한된 유형 및 기능 세트를 지원합니다. SVG 파일은 외부 리소스로 가져오거나 Designer에서 직접 만들 수 있습니다.

가져오거나 만들면 해당 데이터가 패키지 데이터에 직접 serialize되므로 외부 파일이 필요하지 않습니다. 그런 다음 [벡터 편집 도구](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)를 사용하여 2D 보기에서 편집할 수 있습니다.

벡터 그래픽은 [SVG 노드](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)를 통해 Substance 그래프에 사용할 수 있습니다. 이를 픽셀로 [래스터화](../../learning-tutorials/essentials/glossary/glossary.md#r)합니다.

>[!TIP]
>
> **Adobe Illustrator 파일**(`.ai`)을 Designer으로 가져올 수 있습니다. 아래의 [Illustrator 파일에서 비트맵 리소스](#bitmap-resources-from-illustrator-files)를 참조하세요.


## 특성

패키지의 SVG 리소스에는 사용자 정의할 수 있는 여러 가지 속성이 있습니다. 대부분의 특성은 큰 목적이 없고 라이브러리 필터에 사용되지만 렌더링 품질에 영향을 주는 특성이 약합니다.

| 특성 이름 | 용도 |
| :-- | :-- |
| **식별자** | 패키지의 SVG 리소스를 참조하는 데 사용되므로 고유해야 합니다. |
| **파일 경로** | 리소스에서 참조하는 SVG 파일의 디스크 경로입니다. |
| **설명** | 이 리소스에 대한 [탐색기](../../interface/the-explorer-window/the-explorer-window.md) 및 [라이브러리](../../interface/the-library/the-library.md) 도구 설명에 표시된 설명입니다. |
| **범주** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **레이블** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **작성자** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **작성자 URL** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **태그** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **사용자 데이터** | 벡터 그래픽에 사용되지 않는 선택적 추가 데이터입니다. |
| **라이브러리에 표시** | [SVG 보기](../../interface/the-library/the-library.md)에서 라이브러리 리소스를 숨길지 여부를 결정합니다. |
| **벡터 그래픽 품질** | 렌더링 품질에 영향을 줍니다. 범위는 선형적이지 않으며 최고 품질은 0.5이다. |


## SVG 작성

Designer에서는 제한된 기능 세트만 지원되므로 사용되는 시각적 기능에 유의해야 합니다.

일반적으로 다음과 같습니다.

* 단순 기본 모양과 패스만 올바르게 그릴 수 있습니다
* 획은 지원되지만 1픽셀 폭의 획이 생성되고 획 스타일링은 무시됩니다
* 파선 스타일은 확실히 깨집니다
* 텍스트를 렌더링할 패스/윤곽선으로 변환해야 합니다.
* 다음 기능은 지원되지 않습니다.
  * [컴파운드 패스](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * 그레이디언트와 같은 고급 기능
  * CSS 속성의 스타일 요소


## 권장 내보내기 옵션

내보내기 옵션은 각 애플리케이션에 따라 약간 다릅니다.

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/kr/products/illustrator.html)에서는 다음 옵션에 유의할 경우 SVG 내보내기를 가장 많이 제어할 수 있습니다.

* **다른 이름으로 저장**, *다른 이름으로 내보내기*!
* **선**&#x200B;은(는) 제대로 지원되지 않습니다. `Object > Path > Outline Stroke`을(를) 사용하여 안정적으로 표시하십시오.
* **SVG 프로필**&#x200B;은(는) 크게 중요하지 않지만 `Tiny` 프로필은 (대부분) 정확하게 올바른 설정으로 기본 설정됩니다
* **글꼴**: 윤곽선으로 변환
* **CSS 속성:** &#39;스타일 요소&#39;를 제외한 *모든 옵션*
* **Illustrator 편집 기능 유지**: 선택 취소됨
* **응답**: 선택 취소됨

오른쪽 이미지에서는 권장 내보내기 옵션을 보여 줍니다.

>[!IMPORTANT]
>
> 대지는 생성된 SVG 파일의 결과에 영향을 줄 수 있습니다. 일부 Illustrator 파일 템플릿은 여러 아트보드를 소개합니다.\
> 아트보드를 하나만 제대로 자르고 SVG으로 저장할 때 아트보드 창에서 선택하도록 합니다.

</td>
<td width="30%" style="border: 0" valign="top">

![Illustrator SVG 내보내기 옵션](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Illustrator SVG 내보내기 옵션"){zoomable="yes" align="center"}
*확대하려면 클릭*

</td>
</tr>
</table>

### 잉크스케이프

Inkscape는 기본적으로 SVG으로 저장되지만 파일 형식에 대한 제어력이 떨어집니다. Inkscape 파일은 대부분 응용 프로그램에서 기본적으로 작동하지만 몇 가지 제한 사항이 있습니다.

* Substance 3D Designer에서 획은 너비가 1px만 표시됩니다. **패스 > 패스에 획**&#x200B;을 사용하여 작업합니다.
* 텍스트가 작동하지 않습니다. **패스 > 패스에 개체**&#x200B;를 사용하여 텍스트가 작동하도록 합니다.

### Adobe Photoshop

Photoshop의 SVG 내보내기 도구(`File > Export > Export as..`)은 현재 Substance 3D Designer에 대해 올바른 결과를 생성할 수 없는 매우 제한적입니다. 모양 및 패스 정보를 가져올 수 있지만 스타일은 항상 요소로 저장되므로 호환되지 않습니다.

이 기능은 간단한 흑백 모양 마스크에 사용할 수 있습니다. 여기서 해결 방법은 [Alpha 분할](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md)을 사용하여 SVG에서 Alpha을 추출하는 것입니다.

또는 Photoshop에서 내보낸 SVG을 [가져오기](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)할 수 있습니다. 이를 통해 [응용 프로그램 내에서 기본적으로 스타일 정보를 편집할 수 있습니다.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> **Photoshop 파일**(`.psd`)을 Designer으로 가져올 수 있으며 해당 레이어는 추출되어 [비트맵 리소스](../bitmap-resource/bitmap-resource.md)(으)로 변환됩니다.\
> 레이어에 있는 모든 벡터 그래픽은 래스터화됩니다.
>
> 전용 페이지에서 자세히 알아보기: [Photoshop 파일 가져오기](../psd-resource/psd-resource.md).



## Illustrator 파일의 비트맵 리소스

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Illustrator(`.ai`) 파일을 Designer으로 가져올 수 있습니다. 이러한 파일에 포함된 아트보드는 추출되고 래스터화되며 비트맵 리소스로 변환됩니다.

이 방법에는 모든 시각적 기능(그레이디언트, 선, 패턴, 효과 등)을 그대로 둔 채 아트보드를 래스터화하는 절차가 포함됩니다. 벡터 정보를 폐기하는 비용

전용 페이지에서 자세히 알아보기: [Illustrator 파일 가져오기](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
