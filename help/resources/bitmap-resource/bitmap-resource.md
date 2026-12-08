---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: 텍스처 기반의 재질 제작을 위해 Substance 3D Designer에서 비트맵 리소스를 가져오고 만들고 사용하는 방법에 대해 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 비트맵 리소스
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# 비트맵 리소스

비트맵 리소스는 [패키지](../../learning-tutorials/essentials/glossary/glossary.md#p)에 있는 리소스입니다.

[비트맵 노드](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)를 통해 Substance 그래프에 사용할 수 있으며 [베이커](../../bakers/bakers.md)에 입력으로 제공되며 [3D 보기](../../interface/3d-view/3d-view.md)에 텍스처로 직접 적용됩니다.


## 스토리지

일반적으로 비트맵은 Designer에서 다루는 가장 큰 리소스입니다. 그렇기 때문에 Designer에서 두 개의 기본 파일 유형으로 이러한 파일을 처리하는 방법을 이해하면 좋습니다.

### Substance 3D 파일(SBS)

비트맵이 SBS에 저장되는 방법은 [연결하거나 가져올지](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)에 따라 다릅니다. 먼저 개념을 숙지하고 있는지 확인하세요.\
만들거나 가져온 비트맵은 [비트맵 페인팅 도구](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)를 사용하여 편집할 수 있습니다.

SVG(벡터 그래픽) 리소스와 달리 비트맵은 항상 외부에 저장됩니다.
* **연결된** 비트맵은 디스크의 현재 위치에서 제자리에서 참조되며, Designer은 패키지 데이터에서 해당 위치에 대한 참조를 유지합니다.
* 새 패키지의 **만들거나 가져온** 비트맵은 패키지 파일이 디스크에 저장될 때까지 임시 위치에 유지됩니다. 디스크에 저장되면 비트맵은 패키지 옆에 있는 `<package_name>.resources` 폴더에 저장됩니다.

### Substance 3D 에셋(SBSAR)

[SBSAR 파일](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)에서 그래프 결과에 적극적으로 관여하는 비트맵은 파일에 *포함*&#x200B;됩니다. 즉, 최종 SBSAR 파일 크기에 큰 영향을 미칩니다.

>[!TIP]
>
> 이 영향에 대한 자세한 내용은 [모범 사례](../../learning-tutorials/essentials/best-practices/best-practices.md) 섹션의 [파일 크기 축소 지침](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) 페이지에서 확인할 수 있습니다.\
> 이 페이지에서는 SBSAR 파일에 포함된 비트맵의 파일 크기를 최소화하기 위한 권장 사항을 제공합니다.


## 파일 유형, 색상 모드 및 해상도

다양한 이미지 파일 유형이 지원되지만 사용 사례에 가장 적합한 유형을 선택합니다.\
관련 기준은 다음과 같습니다.
* **압축:** 손실 없음 대 손실 및 파일 크기에 미치는 영향.
* **비트 심도:** 매끄러운 그레이디언트, 부동 소수점 정밀도 및 HDR 이미지를 지원합니다.
* **색상 모드:** RGB, RGBA, 회색 음영.


## 특성

패키지의 비트맵 리소스에는 사용자 정의할 수 있는 여러 가지 속성이 있습니다.\
대부분의 특성은 큰 목적이 없으며 라이브러리 필터에 사용되지만 파일 크기에 영향을 주는 소수 특성이 있습니다.

| 이름 | 설명 |
| :-- | :-- |
| **식별자** | 패키지에서 비트맵 리소스를 참조하는 데 사용되어야 합니다. |
| **파일 경로** | 리소스가 참조하는 비트맵의 디스크 경로입니다. |
| **설명** | 이 리소스에 대한 [탐색기](../../interface/the-explorer-window/the-explorer-window.md) 및 [라이브러리](../../interface/the-library/the-library.md) 도구 설명에 표시된 설명입니다. |
| **범주** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **레이블** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **작성자** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **작성자 URL** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **태그** | [라이브러리](../../interface/the-library/the-library.md)에서 [리소스 정렬 및 큐레이션](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 사용됩니다. |
| **사용자 데이터** | 비트맵에는 사용되지 않는 선택적 추가 데이터입니다. |
| **라이브러리에 표시** | [라이브러리 보기](../../interface/the-library/the-library.md)에서 비트맵을 숨길지 여부를 결정합니다. |
| **비트맵 형식** | Raw 또는 Jpeg는 SBSAR 파일 크기에 큰 영향을 줍니다. 자세한 내용은 [파일 크기 축소 지침](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)을 참조하세요. |
| **비트맵 압축 품질** | Jpeg 압축에만 영향을 주고 품질/파일 크기 균형을 결정합니다. |


## Photoshop 및 Illustrator 파일의 비트맵 리소스

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop(`.psd`) 및 Adobe Illustrator(`.ai`) 파일을 Designer으로 가져올 수 있습니다. 이러한 파일에 포함된 레이어 및 아트보드는 추출되어 비트맵 리소스로 변환됩니다.

전용 페이지에서 자세히 알아보기:
* [Photoshop 파일 가져오기](../psd-resource/psd-resource.md)
* [Illustrator 파일 가져오기](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
