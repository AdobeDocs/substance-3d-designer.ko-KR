---
hold: true
title: Photoshop 파일 가져오기
description: Designer > 리소스 > Photoshop 파일 가져오기
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Photoshop 파일 가져오기

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustrator 파일 아이콘">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer에서는 Adobe Photoshop 파일(`.psd`)의 캔버스 및 레이어를 [비트맵 리소스](../../resources/bitmap-resource/bitmap-resource.md)(으)로 추출할 수 있습니다.

[레이어](https://helpx.adobe.com/kr/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html)는 Photoshop 파일에 있는 아트워크의 개별 구성 요소입니다. 각 레이어는 별도의 비트맵 리소스로 추출됩니다.

</td>
</tr>
</table>


## 레이어 가져오기

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

레이어 추출은 다음 중 하나에 의해 트리거될 수 있습니다.
* 탐색기의 패키지 또는 폴더에 `.psd` 파일 삭제
* `.psd` 파일을 Substance 그래프에 삭제하는 중
* 탐색기에서 패키지 또는 폴더의 컨텍스트 메뉴에서 **링크 > 비트맵** 동작 사용

비트맵 리소스로 추출할 레이어를 선택할 수 있는 **이미지 선택** 대화 상자가 열립니다.\
Photoshop 파일의 상단 항목은 캔버스이며, 이는 아트워크의 병합된 버전입니다. 다른 항목은 개별 레이어입니다.

**전체 프레임** 옵션을 사용하면 개별 테두리 상자 대신 전체 캔버스의 테두리 내에서 레이어를 추출할 수 있습니다.\
캔버스 테두리에 닿지 않는 레이어의 상대 위치를 유지하는 데 유용합니다.

>[!INFO]
> 
> 레이어 추출은 `psdparse`이라는 전용 도구를 통해 수행됩니다. `.psd` 파일을 로드할 때 호출되며 시스템에서 실행 중인 프로세스에 나열됩니다.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="&apos;이미지 선택&apos; 대화 상자의 레이어 추출">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 레이어를 비트맵 리소스로

비트맵 리소스는 전용 아이콘이 있는 `.psd` 파일의 이름을 딴 폴더에 만들어지며 Photoshop 파일의 레이어 이름을 따서 명명됩니다.

각 비트맵 리소스는 해당 레이어의 해상도에서 해당 레이어의 [래스터화](../../learning-tutorials/essentials/glossary/glossary.md#r)입니다. 즉, 벡터와 텍스트는 픽셀로 렌더링됩니다.\
이는 병합 캔버스에도 적용되며, 이는 `.psd` 파일의 이름을 따서 명명됩니다.

Substance 그래프에서 비트맵 리소스를 [비트맵 노드](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)(으)로 사용할 때 노드의 **크기 조정 모드** 매개 변수를 사용하여 레이어가 2의 제곱 해상도로 텍스처에 매핑되는 방법을 제어할 수 있습니다.

비트맵 노드는 레이어에 맞출 수 있는 가장 작은 2배 해상도로 자동으로 만들어지며 **크기 조정 모드** 매개 변수는 기본적으로 `Stretch`(으)로 설정됩니다.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="&apos;이미지 선택&apos; 대화 상자의 레이어 추출">

</td>
</tr>
</table>

>[!NOTE]
> 
> Photoshop 파일이 시스템에 설치되지 않은 *글꼴*&#x200B;을 사용하는 경우 레이어가 누락된 글리프로 래스터화됩니다.\
> 이 경우 가져오기 전에 Photoshop에서 글꼴을 설치하거나 텍스트를 픽셀로 래스터화해야 할 수 있습니다.

### 레이어 파일을 식별자으로

비트맵 리소스는 해당 파일 이름으로 래스터화된 버전의 레이어를 가리킵니다. E.g. 경로가 `<psd_file_path>/my_layer.png`인 비트맵 리소스에서 `my_layer` 레이어를 참조합니다.

즉, 이러한 리소스가 일반 비트맵 리소스와 동일하게 작동하고 `.psd` 파일의 레이어 순서를 변경해도 해당 비트맵 리소스와의 연결이 끊어지지 않습니다.

Designer에서 `.psd` 파일의 변경 내용을 처리하는 방법에 대한 자세한 내용은 아래의 [자동 새로 고침](#auto-refresh) 섹션을 참조하십시오.


## 자동 새로 고침

소스 `.psd` 파일을 편집하고 Photoshop에 저장하면 해당 레이어가 자동으로 다시 추출되고 해당 비트맵 리소스가 자동으로 업데이트됩니다.

그러나 레이어의 양이나 이름에 대한 변경 사항은 고려되지 않습니다. 보다 구체적인 내용:
* 비트맵 리소스의 이름은 초기 가져오기 중에 설정되며 레이어 이름이 변경될 때 업데이트되지 않습니다.
* 삭제되거나 이름이 변경된 레이어는 해당 비트맵 리소스에 대해 `Linked file not found` 경고가 발생합니다. 리소스는 수동으로 삭제할 수 있습니다.
* 추가된 레이어는 자동으로 가져오지 않습니다. 새 레이어를 비트맵 리소스로 추출하기 위해 `.psd` 파일을 다시 가져올 수 있습니다.

## 라이브러리의 Photoshop 파일

Photoshop 파일은 [라이브러리에 추가되고](../../interface/preferences-window/project-settings/project-settings.md#library) 라이브러리 필터가 [검색 가능하도록 설정](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)된 위치에 있는 경우 Designer의 라이브러리에 나열될 수 있습니다.

프로젝트 설정에서 추가된 위치 목록 위에 **Photoshop 문서에서 레이어 표시** 설정이 있으면 Photoshop 파일의 레이어도 나열됩니다.
