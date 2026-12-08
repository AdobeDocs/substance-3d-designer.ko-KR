---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Substance 3D Designer에서 재질 프로젝트를 위한 리소스를 가져오고, 연결하고, 새 리소스를 만드는 방법을 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 가져오기, 연결, 새 리소스
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# 가져오기, 연결, 새 리소스

Designer은 프로젝트에서 사용할 리소스를 가져오거나 만드는 3가지 모드를 지원합니다.

모든 메서드는 탐색기의 패키지 또는 폴더 항목의 컨텍스트 메뉴에서 액세스할 수 있습니다.

[지원되는 리소스](../resources.md#resource-types)를 패키지에 놓아 가져오기 프로세스를 트리거할 수도 있습니다.
리소스를 가져올 수 있는 경우 가져오기 모드를 선택하라는 메시지가 표시됩니다. 그렇지 않으면 리소스가 연결됩니다.

지원되지 않는 리소스이거나 [추출](#extracted-resources)을 지원하지 않는 파일은 [일반 리소스](../resources.md#resource-types)(으)로 연결되어 있습니다.


## 새 리소스

새 리소스를 작성하면 패키지의 리소스가 처음부터 작성됩니다.

여기에는 비트맵, 벡터 그래픽 및 3D 장면 리소스가 포함됩니다. 새 리소스가 패키지에 만들어지고 Designer에서 편집할 수 있습니다.

생성된 비트맵과 벡터 그래픽은 가져온 리소스와 동일하게 작동합니다. 비트맵의 경우 Designer은 패키지 옆에 있는 `<package_name>.resources`에 파일을 만듭니다.

`Scene > Create 3D resource from current scene` 동작을 사용하여 3D 보기에서 3D 장면 리소스를 만들 수 있습니다.\
해당 리소스는 3D 장면 및 텍스처와 같은 외부 파일을 참조할 수 있는 장면 설명으로 패키지 데이터에만 저장됩니다.


## 가져온 리소스

리소스를 가져오면 원본 파일이 `<package_name>.resources` 폴더(비트맵)의 SBS 파일 옆에 복사되거나 패키지 데이터(벡터 그래픽)로 바로 직렬화됩니다.
복사본은 패키지의 리소스로 사용됩니다.

가져온 비트맵은 2D 보기에서 [비트맵 페인팅 도구](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)를 사용하여 Designer에서 편집할 수 있습니다. [벡터 편집 도구](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)를 사용하여 가져온 SVG 파일도 마찬가지입니다.

가져온 리소스는 원본 소스 파일에 **더 이상 연결되지 않음**&#x200B;입니다. 원본 파일에 대한 변경 내용은 가져온 복사본으로 전달되지 않습니다.

[AxF 파일](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)의 경우 프로세스가 좀 더 복잡합니다. Substance 그래프와 비트맵 리소스는 AxF 패키지에서 생성됩니다. 그러나 이러한 모든 편집자는 해당 편집자(그래프 보기 또는 2D 보기)에서 편집할 수 있습니다.

>[!WARNING]
>
> 새 패키지의 경우 패키지를 저장할 때까지 가져온 리소스 및 새 리소스가 디스크에 저장되지 않습니다. 그때까지 모든 것이 임시 위치에 보관되며 Designer이 닫히면 손실됩니다.


## 연결된 리소스

리소스를 연결하면 Designer이 디스크의 원래 위치에서 소스 파일을 참조합니다. 해당 원본 파일은 **읽기 전용**&#x200B;이며 리소스에 자물쇠 아이콘으로 표시됩니다.

연결된 리소스는 원본 파일과 **동기화 유지**&#x200B;됩니다. 원본 파일이 수정되면 Designer에서 자동으로 패키지의 리소스를 다시 로드하고 업데이트합니다.

따라서 edited in Photoshop 중인 비트맵, Illustrator에서 편집 중인 벡터 그래픽 또는 3D 애플리케이션에서 편집 중인 3D 장면은 패키지에 연결할 수 있으며 소스 파일이 저장되면 Designer에서 자동으로 업데이트됩니다.


## 추출된 리소스

일부 파일은 Designer으로 가져올 수 있으며, 해당 파일의 내용은 패키지에 사용할 수 있는 리소스로 추출됩니다.

여기에는 다음과 같은 사항이 포함됩니다.

* [Photoshop 파일(PSD)](../../resources/psd-resource/psd-resource.md): 레이어의 비트맵 리소스.
* [Illustrator 파일(AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): 아트보드의 비트맵 리소스.
* [AxF 파일](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): 재질 데이터와 텍스처의 Substance 그래프와 비트맵 리소스입니다.


## 리소스 삭제

패키지에서 리소스를 삭제할 때 **항목 제거 확인** 대화 상자가 표시됩니다. [Substance 그래프](../../compositing-graphs/substance-compositing-graphs.md)에 사용된 [그래프 인스턴스](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) 및 [비트맵 리소스](../../resources/bitmap-resource/bitmap-resource.md)와 같은 *다른 리소스에서 참조하는 항목*&#x200B;이 제거되는 과정의 항목인 경우 대화 상자에 이러한 항목의 *경고 및 목록*&#x200B;이 포함됩니다.

>[!WARNING]
>
> Designer은 *현재 로드되지 않은* 다른 패키지의 리소스에 대한 참조를 추적할 수 없습니다.
>
> 따라서 리소스를 삭제하고 다른 패키지의 종속성이 손상되지 않도록 조치를 취하는 데 유의하는 것이 좋습니다.
> 이러한 작업에는 삭제 전에 이러한 리소스의 *모든 사용 제거*&#x200B;가 포함됩니다.

![&#39;사용 중인 삭제된 리소스&#39; 경고](importing-linking-and-new-resources.resources/confirm-item-removal.png "&#39;사용 중인 삭제된 리소스&#39; 경고"){width="512px" align="center" zoomable="yes"}
