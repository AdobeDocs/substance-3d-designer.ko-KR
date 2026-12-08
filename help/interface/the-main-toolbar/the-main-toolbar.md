---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: 워크플로우의 일반적인 도구와 명령에 액세스할 수 있는 Substance 3D Designer의 기본 도구 모음에 대해 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 기본 툴바
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# 기본 도구 모음

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

기본 창 상단에 있는 Designer의 기본 도구 모음에는 기본 메뉴와 빠른 액세스 버튼이라는 두 가지 부분이 있습니다. 모든 빠른 액세스 단추 기능은 **파일** 및 **편집** 메뉴를 통해서도 액세스할 수 있습니다.

>[!NOTE]
>
> *macOS*&#x200B;에서 주 메뉴가 macOS 메뉴 모음으로 이동합니다.


## 빠른 액세스 버튼

| 아이콘 | 액션 | 설명 |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **새 Substance 그래프** | [새 그래프](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md) 창을 엽니다. |
| ![](the-main-toolbar.resources/open.png) | **열기** | 기존 [Substance 패키지(.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md)를 엽니다. |
| ![](the-main-toolbar.resources/saveall.png) | **모두 저장** | [탐색기](../../interface/the-explorer-window/the-explorer-window.md)에 나열된 모든 패키지를 저장합니다. |
| ![](the-main-toolbar.resources/undo.png) | **실행 취소** | 마지막 작업을 실행 취소합니다. |
| ![](the-main-toolbar.resources/redo.png) | **다시 실행** | 마지막으로 실행 취소된 작업을 다시 실행합니다. |

## 파일

| 액션 | 설명 |
|:--|:--|
| **새로 만들기** | 그래프 또는 패키지를 만들기 위한 하위 메뉴를 엽니다. <ul><li><b>새 Substance 그래프:</b> 새 <a href="../../compositing-graphs/substance-compositing-graphs.md">Substance 그래프</a>를 설정할 수 있는 <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">새 그래프</a> 창이 표시됩니다.</li><li><b>새 Substance 함수 그래프:</b> <a href="../../function-graphs/function-graphs.md">함수 그래프</a>를 사용하여 새 패키지를 만듭니다.</li><li><b>비어 있음:</b> 빈 패키지를 만듭니다.</li></ul> |
| **열기** | 기존 [Substance 패키지(.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md)를 엽니다. |
| **최근 패키지** | 최근에 열었던 패키지 목록을 표시합니다. 항목을 클릭하여 엽니다. |
| **마지막 세션 패키지 열기** | 마지막 세션이 종료되었거나 종료되었을 때 열려 있던 모든 패키지를 엽니다. |
| **모두 저장** | 백그라운드에서 로드된 패키지를 포함하여 열려 있는 모든 패키지를 저장합니다. |
| **모두 닫기** | 열려 있는 모든 패키지를 닫습니다. |
| **리소스 다시 로드** | Designer에서 비트맵과 SVG 데이터를 포함한 [모든 리소스를 다시 로드하도록 합니다](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). |
| **종료** | Substance 3D Designer을 닫습니다. |

## 편집

| 액션 | 설명 |
|:--|:--|
| **실행 취소** | 마지막 작업을 실행 취소합니다. |
| **다시 실행** | 마지막으로 실행 취소된 작업을 다시 실행합니다. |
| **환경 설정** | [기본 설정](../preferences-window/preferences-window.md)을 엽니다. |

## 도구

| 액션 | 설명 |
|:--|:--|
| **렌더링 취소** | Substance 엔진의 현재 작업을 중지합니다. 불필요한 작업을 중단하는 데 사용할 수 있습니다. |
| **엔진 일시 중단** | Substance 엔진을 일시 중지합니다. 이렇게 하면 복잡한 [Substance 그래프](../../compositing-graphs/substance-compositing-graphs.md)를 편집하는 속도가 빨라질 수 있습니다. |
| **엔진 전환** | 렌더링 엔진을 선택할 수 있는 창을 엽니다. 옵션은 다음과 같습니다.<ul><li><b>GPU 엔진:</b> DirectX(Windows)/OpenGL(macOS, Linux).</li><li><b>CPU 엔진:</b> NEON(Apple Silicon)/SSE(기타 모든 엔진)</li></ul> |
| **Substance Player** | Designer과 Substance Player 통합 관리: <ul><li><b>플레이어 찾기:</b> Designer에 플레이어가 설치된 위치를 알립니다.</li><li><b>플레이어 다운로드:</b> Substance Player 설명서의 <a href="https://helpx.adobe.com/substance-3d-player/home.html"> 페이지</a>를 엽니다. 여기에서 플레이어를 다운로드할 수 있습니다.</li></ul> |
| **플러그인 관리자** | Substance 3D Designer용 [Python 플러그인](../../scripting/scripting.md)을 설치, 로드 및 언로드할 수 있는 [플러그인 관리자](../../scripting/plugin-manager/plugin-manager.md) 창을 엽니다. |


## Windows

| 액션 | 설명 |
|:--|:--|
| **새 탐색기** | 새 탐색기 도크를 엽니다. 여러 개의 탐색기 도크를 열 수 있습니다. |
| **새 3D 보기** | 새 3D 보기 도크를 엽니다. 여러 개의 3D 보기 도크를 열 수 있습니다. |
| **새 라이브러리 보기** | 새 라이브러리 도크를 엽니다. 여러 라이브러리 도크를 열 수 있습니다. |
| **Python 편집기** | [스크립트 평가 및 만들기](../../scripting/scripting.md)에 사용되는 Python 편집기를 엽니다. |
| **레이아웃 재설정** | 작업 영역을 기본 레이아웃으로 재설정합니다. 모든 창이 다시 정렬되고 일부 창이 다시 숨겨질 수 있습니다. 프로그램 레이아웃에 문제가 있는 경우 사용합니다. |
| **창 최대화 안 함** | 패널이 *최대화*&#x200B;된 경우 이 옵션은 최대를 해제하고 레이아웃을 *이전* 상태로 복원합니다. 창이 최대가 되었습니다 |
| **탐색기** | [탐색기](../the-explorer-window/the-explorer-window.md) 표시/숨기기 |
| **그래프** | [그래프 창](../../interface/the-graph-view/the-graph-view.md)을 표시하거나 숨깁니다. |
| **매개 변수** | [속성](../properties/properties.md)을 표시하거나 숨깁니다. |
| **콘솔** | 콘솔 창을 표시하거나 숨깁니다. |
| **3D 보기** | [3D 보기](../../interface/3d-view/3d-view.md)을 표시하거나 숨깁니다. |
| **종속성 관리자** | [종속성 관리자](../../interface/dependency-manager/dependency-manager.md) 표시/숨기기 |
| **2D 보기** | [2D 보기](../2d-view/2d-view.md)을 표시하거나 숨깁니다. |
| **라이브러리** | [라이브러리 창 표시/숨기기](../../interface/the-library/the-library.md) |
| **기본 도구 모음** | 기본 도구 모음 표시/숨기기(빠른 액세스 버튼만 해당) |

>[!NOTE]
>
> Designer의 패널 관리, 사용자 정의 및 작업 과정 개선 기능에 대해 자세히 알아보려면 이 설명서의 [작업 영역 사용자 정의](../../interface/customizing-your-wor/customizing-your-workspace.md)페이지로 이동하십시오.

## 도움말

| 액션 | 설명 |
|:--|:--|
| **Tutorials** | [Substance 3D 튜토리얼](https://substance3d.adobe.com/tutorials/) 웹 사이트(이전의 Substance 아카데미)를 엽니다. |
| **릴리스 정보** | 최신 버전의 변경 로그가 있는 창을 엽니다. |
| **기술 요구 사항** | 응용 프로그램을 실행하기 위한 기술 요구 사항을 보여 줍니다. |
| **설명서** | [이 설명서](https://www.adobe.com/go/Substance-3D-doc-Designer_kr)에서 기본 웹 브라우저를 엽니다. |
| **스크립팅 문서** | 로컬 Python API 문서에서 웹 브라우저를 엽니다. |
| **포럼** | [지원 커뮤니티](https://forum.substance3d.com/) 포럼에서 웹 브라우저를 열어 커뮤니티에 연락하고 질문을 합니다. |
| **버그 보고** | 버그 보고 창을 엽니다. |
| **로그 내보내기** | 현재 로그 파일을 압축 파일(.zip)로 내보내 기술 지원을 제공합니다. |
| **피드백 제공** | Adobe [지원 커뮤니티](https://www.adobe.com/go/Substance-3D-feedback-Designer_kr) 홈 페이지에서 웹 브라우저를 엽니다. |
| **Substance 3D 에셋** | 구독자(이전의 Substance Source)를 위해 [프리미엄 3D 콘텐츠](https://substance3d.adobe.com/assets)를 찾아보세요. |
| **Substance 3D 커뮤니티 에셋** | [무료 커뮤니티 에셋](https://substance3d.adobe.com/community-assets/)&#x200B;(이전의 Substance share)을 검색할 수 있습니다. |
| **내 계정 관리** \* | Adobe 계정에 대한 웹 페이지를 엽니다. |
| **로그인/로그아웃** \* | Adobe 계정에 로그인/로그아웃할 수 있습니다. |
| **홈 화면** | [홈 화면](../../interface/home-screen/home-screen.md) 대화 상자를 표시합니다. |
| **새로운 기능** | Designer 최신 릴리스에 추가된 기능을 강조하는 화면을 표시합니다. |
| **시작 화면** \* | Designer의 목적과 [Substance 3D 에코시스템](https://helpx.adobe.com/kr/substance-3d.html)에서의 위치를 통해 새로운 사용자를 안내하는 화면을 표시합니다 |
| **파트너** | Designer에 있는 당사의 파트너가 제공하는 서드파티 통합의 법적 고지 사항 및 통지에 액세스할 수 있습니다. |
| **Substance 3D Designer 정보** | 버전 번호와 같은 응용 프로그램 및 해당 구성 요소에 대한 정보를 표시합니다. |

\*: 이러한 옵션은 [Adobe Creative Cloud 데스크탑](https://creativecloud.adobe.com/en/apps/download/creative-cloud)을(를) 통해 설치된 Designer 버전에서만 사용할 수 있으며, 여기에는 [Substance 3D 구독](https://www.adobe.com/kr/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar)이 필요합니다.
