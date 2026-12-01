---
hold: true
title: Illustrator 파일 가져오기
description: Designer > 리소스 > Illustrator 파일 가져오기
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Illustrator 파일 가져오기

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustrator 파일 아이콘">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer은 Adobe Illustrator 파일(`.ai`)의 아트보드를 [비트맵 리소스](../../resources/bitmap-resource/bitmap-resource.md)(으)로 추출할 수 있도록 지원합니다.

[아트보드](https://helpx.adobe.com/kr/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html)는 Illustrator 파일의 개별 캔버스입니다. 각 아트보드는 별도의 비트맵 리소스로 추출됩니다.

</td>
</tr>
</table>

>[!NOTE]
>
> Linux에서는 이 기능을 사용할 수 없습니다.\
> 해당 플랫폼에서 `.ai`개의 파일을 일반 리소스로 가져오고 아트보드를 참조하는 기존 패키지를 비트맵 리소스와 함께 로드하여 `Linked file not found`개의 경고가 발생합니다.

## 아트보드 가져오기

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

아트보드 추출은 다음 중 하나로 트리거할 수 있습니다.
* 탐색기의 패키지 또는 폴더에 `.ai` 파일 삭제
* `.ai` 파일을 Substance 그래프에 삭제하는 중
* 탐색기에 있는 패키지 또는 폴더의 컨텍스트 메뉴에서 **링크 > Illustrator 파일** 동작 사용

비트맵 리소스로 추출할 아트보드를 선택할 수 있는 **이미지 선택** 대화 상자가 열립니다.

>[!INFO]
> 
> 아트보드 추출은 `aiserver`이라는 전용 도구에 의해 수행됩니다. 세션에서 처음으로 `.ai` 파일을 로드할 때 호출되며 시스템에서 실행 중인 프로세스에 나열됩니다.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="&apos;이미지 선택&apos; 대화 상자의 아트보드 추출">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 아트보드를 비트맵 리소스로

비트맵 리소스는 전용 아이콘이 있는 `.ai` 파일의 이름을 딴 폴더에 만들어지며 Illustrator 파일의 아트보드 이름을 따서 명명됩니다.

각 비트맵 리소스는 해당 아트보드의 해상도에서 해당 아트보드의 [래스터화](../../learning-tutorials/essentials/glossary/glossary.md#r)입니다. 즉, 벡터는 픽셀로 렌더링됩니다.

Substance 그래프의 리소스를 [비트맵 노드](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)(으)로 사용할 때 노드의 **크기 조정 모드** 매개 변수를 사용하여 아트보드가 2의 제곱 해상도로 텍스처에 매핑되는 방식을 제어할 수 있습니다.

비트맵 노드는 대지에 맞는 최소 2의 해상도로 자동 생성되며 **크기 조정 모드** 매개 변수는 기본적으로 `Stretch`(으)로 설정됩니다.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="&apos;이미지 선택&apos; 대화 상자의 아트보드 추출">

</td>
</tr>
</table>

>[!NOTE]
> 
> Illustrator 파일이 시스템에 설치되지 않은 *글꼴*&#x200B;을 사용하는 경우 대지에 누락된 글리프가 래스터화됩니다.\
> 이 경우 가져오기 전에 Illustrator에서 글꼴을 설치하거나 텍스트를 윤곽선으로 변환해야 할 수 있습니다.

### 식별자로 색인

비트맵 리소스는 해당 인덱스로 `.ai` 파일의 아트보드를 가리킵니다.\
이는 다음 두 가지를 의미합니다.
* Designer 파일에서 아트보드의 이름을 변경해도 Illustrator의 비트맵 리소스 이름은 변경되지 않습니다.
* `.ai` 파일에서 아트보드를 재정렬하거나 삭제하면 비트맵 리소스가 다른 아트보드를 가리키게 되므로 비트맵 리소스 이름이 변경되지 않아 혼란스러울 수 있습니다.

Designer에서 `.ai` 파일의 변경 내용을 처리하는 방법에 대한 자세한 내용은 아래의 [자동 새로 고침](#auto-refresh) 섹션을 참조하십시오.

## 자동 새로 고침

소스 `.ai` 파일을 편집하고 Illustrator에 저장하면 대지가 자동으로 다시 추출되고 해당 비트맵 리소스가 자동으로 업데이트됩니다.

그러나 아트보드의 양이나 이름에 대한 변경 사항은 고려되지 않습니다. 보다 구체적인 내용:
* 비트맵 리소스의 이름은 초기 가져오기 중에 설정되며 아트보드 이름이 변경될 때 업데이트되지 않습니다.
* 대지를 삭제하면 해당 비트맵 리소스에 `Linked file not found` 경고가 발생합니다. 리소스는 수동으로 삭제할 수 있습니다.
* 추가된 아트보드는 자동으로 가져오지 않습니다. `.ai` 파일을 다시 가져와서 새 아트보드를 비트맵 리소스로 추출할 수 있습니다.

## 라이브러리의 Illustrator 파일

Illustrator 파일은 [라이브러리에 추가되고](../../interface/preferences-window/project-settings/project-settings.md#library) 라이브러리 필터가 [검색 가능하도록 설정](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)된 위치에 있는 경우 Designer의 라이브러리에 나열될 수 있습니다.

프로젝트 설정에서 추가된 위치 목록 위에 **Illustrator 문서에서 레이어 표시** 설정이 있으면 Photoshop 파일의 아트보드도 나열됩니다.
