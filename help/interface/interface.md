---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: 보기, 패널, 사용자 정의 옵션 등 Substance 3D Designer 작업 영역 인터페이스에 대해 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 작업 영역
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# 작업 영역

작업 영역은 <b>도킹</b>이라는 별도의 영역으로 분할됩니다. 이 영역은 Designer 주 창의 [크기를 조정하고 이동하고 도킹을 해제](../interface/customizing-your-wor/customizing-your-workspace.md)하여 부동 도킹으로 만들 수 있습니다.

Designer의 기본 도킹 레이아웃은 다음과 같습니다.

![Substance 3D Designer 주 창](interface.resources/interface-main-window.jpg "Substance 3D Designer 주 창")

>[!NOTE]
>
> 인터페이스 비율
> 
> Designer은 OS *에서 사용자 인터페이스 요소*&#x200B;의 특정 크기를 획득합니다. 따라서 사용자 인터페이스의 비율 조정은 OS의 디스플레이 설정에서 수행해야 합니다.
> 
> Windows 시스템: Designer에서 디스플레이 설정이 올바르게 적용되도록 하려면 OS 사용자 세션의 *로그아웃*&#x200B;을 수행하고 설정을 변경한 후 다시 로그인하십시오.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## 기본 메뉴 및 도구 모음

기본 도구 모음을 사용하면 [환경 설정 창](../interface/preferences-window/preferences-window.md)과 같은 추가 메뉴에 액세스할 수 있으며 몇 개의 단추를 사용하여 새 Substance 그래프와 패키지를 빠르게 만들 수 있습니다.

</td>
<td style="border: 0;" valign="top">

![주 메뉴 및 도구 모음](interface.resources/interface-main-toolbar.png "주 메뉴 및 도구 모음")

</td>
</tr>
</table>

* <b>파일: </b>새 패키지와 리소스를 만들고 현재 작업 중인 패키지를 저장하고 닫을 수 있습니다. 이 메뉴의 기능은 이 도구 모음에서 빠른 단추로 사용할 수도 있습니다.
* <b>편집: </b>깊이 내 사용자 지정을 위해 실행 취소 및 다시 실행 기능(아래 빠른 단추로 사용 가능)과 [환경 설정](../interface/preferences-window/preferences-window.md)에 대한 액세스 권한을 제공합니다.
* <b>Substance 엔진:</b> 플러그 인 관리자를 제어하고 액세스할 수 있습니다.
* <b>창:</b> 창을 숨기거나 표시할 수 있습니다(일부는 기본적으로 숨겨짐). 창 레이아웃을 기본값으로 다시 설정할 수 있습니다.
* <b>도움말: </b>Substance 아카데미 또는 이 문서 웹 사이트와 같은 추가 정보와 온라인 리소스에 대한 액세스를 제공합니다.

## 기본 메뉴 및 도구 모음

![주 메뉴 및 도구 모음](interface.resources/interface-main-toolbar.png "주 메뉴 및 도구 모음")

기본 도구 모음은 [기본 설정](../interface/preferences-window/preferences-window.md)과 같은 여러 기능, 설정 및 정보에 대한 액세스 포인트입니다.

또한 기본 기능에 대한 몇 가지 버튼도 제공합니다.
* 새 Substance 그래프 만들기
* 패키지 로드
* 모든 패키지 저장
* 드롭다운 내역 스택을 사용하여 작업 실행 취소 및 다시 실행

>[!NOTE]
>
>**macOS**&#x200B;에서 주 메뉴가 macOS 메뉴 모음으로 이동합니다.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 탐색기

![탐색기](interface.resources/interface-explorer.png "탐색기"){zoomable="yes"}

탐색기 창은 [패키지](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md) 및 해당 [리소스](../resources/resources.md)를 관리하는 주요 방법입니다. 여기서 모든 작업 세션을 시작하고 종료합니다.

[자세히 알아보기 →](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## 라이브러리

![라이브러리](interface.resources/interface-library.png "라이브러리"){zoomable="yes"}

라이브러리 도크는 기본적으로 Designer 라이브러리에 포함된 모든 콘텐츠와 [사용자 지정 콘텐츠](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)에 대한 액세스를 제공합니다.

[자세히 알아보기 →](the-library/the-library.md)

</td>
</tr>
</table>


## 그래프 보기

그래프 보기 도크는 Substance 3D Designer에서 가장 중요한 창입니다. Designer에서 사용할 수 있는 모든 종류의 그래프의 노드 네트워크를 표시하고([Substance 그래프](../compositing-graphs/substance-compositing-graphs.md), [Substance 함수 그래프](../function-graphs/function-graphs.md), [FX-맵 그래프](../function-graphs/fxmaps/fxmaps.md)) 이를 빌드하고 편집할 수 있습니다.

[자세히 알아보기 →](the-graph-view/the-graph-view.md)

![그래프 보기](interface.resources/interface-graph-view.png "그래프 보기")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 2D 보기

2D 보기는 노드 및 비트맵 리소스의 출력을 보기 위한 뷰포트입니다. 여기에는 여러 가지 보기 모드와 검사 도구가 있습니다.

[자세히 알아보기 →](2d-view/2d-view.md)

![2D 보기](interface.resources/interface-2d-view.png "2D 보기"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## 3D 보기

3D 뷰는 다양한 조명 상태에 대해 스왑 가능한 환경을 이용하여, 재료를 미리 보기 위한 3D 장면의 시각화를 호스팅한다. 사내 3D 렌더러가 포함되어 있습니다.

[자세히 알아보기 →](3d-view/3d-view.md)

![3D 보기](interface.resources/interface-3d-view.png "3D 보기"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## 속성

속성 도크는 탐색기, 그래프 보기 및 3D 보기에서 콘텐츠의 속성을 검사하고 편집하기 위한 컨텍스트 기반 속성, 조정 가능한 매개 변수 및 원시 데이터 목록입니다.

[자세히 알아보기 →](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![속성](interface.resources/interface-properties.png "속성"){zoomable="yes"}

</td>
</tr>
</table>
