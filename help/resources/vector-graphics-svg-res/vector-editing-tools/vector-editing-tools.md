---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Substance 3D Designer에서 벡터 편집 툴을 사용하여 프로시저 텍스처로 SVG 그래픽을 만들고 수정할 수 있습니다.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 벡터 편집 도구
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# 벡터 편집 도구

이 페이지에서는 호환되는 벡터 그래픽에 대해 [2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널에서 사용할 수 있는 편집 도구에 대해 설명합니다.


## 개요

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널에서는 [Substance 3D Designer](https://www.adobe.com/kr/products/substance3d-designer.html) 내에서 직접 *수동으로* 벡터 그래픽을 만들거나 편집할 수 있는 기본 벡터 편집 도구를 제공합니다. 이러한 도구는 *마스크* 또는 *패턴*&#x200B;을 빠르게 만드는 데 특히 유용합니다.

이 도구는 펜 입력을 지원합니다. 펜 디스플레이를 활용하려면 [2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널을 [고정 해제](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace)한 다음 페인팅하기에 더 편리한 구성으로 배치하고 크기를 조정할 수 있습니다.

편집은 *개별적으로 실행 취소*&#x200B;할 수 있으며, [막대 그래프](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram) 패널, [타일식 표시](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) 및 [배경 이미지](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage)와 같은 벡터 이미지를 편집하는 동안 2D 보기 패널의 다른 모든 기능은 여전히 *사용 가능*&#x200B;합니다.

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> [새로 만들거나 가져온](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)인 [벡터 그래픽 리소스](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)만 편집할 수 있습니다.

>[!TIP]
>
> **Adobe Illustrator**&#x200B;에 대한 액세스 권한이 있는 사용자는 Illustrator에서 벡터 그래픽을 만든 다음 Illustrator 파일(`.ai`)을 Designer으로 가져와 그래프에서 직접 파일의 아트보드를 래스터화된 비트맵으로 사용할 수 있습니다.
>
> 전용 페이지에서 자세히 알아보기: [Illustrator 파일 가져오기](../../ai-artboard-resource/ai-artboard-resource.md)


## 벡터 편집 도구 사용

벡터 편집 도구는 벡터 그래픽 이미지와 관련된 다음 기준이 충족되면 [2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널에서 자동으로 활성화됩니다.

* 벡터 그래픽 이미지는 [새 리소스 또는 가져온 리소스](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)입니다.
* 비트맵이 [2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널에 표시됩니다

*새* 벡터 그래픽 이미지는 다음과 같은 방법으로 만들 수 있습니다.

* [탐색기](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window) 패널에서 *SBS 패키지*&#x200B;의 RMB 또는 패키지 내의 *폴더*&#x200B;를 클릭하여 상황별 메뉴를 연 다음 **새로 만들기** 하위 메뉴를 열고 **SVG** 옵션을 선택합니다
* [그래프](https://docs.substance3d.com/display/SDDOC/The+Graph+view)에서 [SVG 노드](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)를 만들고 상황에 맞는 메뉴에서 **새 리소스에서...** 옵션을 선택합니다.

새 벡터 그래픽 리소스의 *이름* 및 *해상도*&#x200B;를 설정할 수 있는 **새 벡터 데이터** 창이 열립니다.

>[!TIP]
>
> 벡터 편집 도구로 최상의 성능을 얻으려면 *2의 제곱*(예: 128, 256, 512, 1024)과 같은 해상도로 벡터 그래픽 이미지를 사용하는 것이 좋습니다.

### 다른 소프트웨어에서 벡터 그래픽 내보내기

Designer *전용*&#x200B;은(는) **SVG** 파일 형식을 사용하는 벡터 그래픽을 지원합니다.

Designer 및 편집 도구의 최상의 호환성과 안정성을 위해 모든 개체를 *윤곽선*(으)로 변환하고 *플랫 색상*&#x200B;을 사용하여 *개별* 개체로 그룹 해제하여 *다음 중 어느 것도 유지되지 않도록*&#x200B;하십시오.

* **텍스트**
* **그레이디언트**
* **패턴**(채우기 및 획 윤곽선 모두)
* **스타일**

**Adobe Illustrator** 사용자는 *내보내기 설정* SVG에 첨부된 이미지를 참조할 수 있습니다.

+++ Adobe Illustrator 내보내기 옵션

![SVG을 위한 Illustrator 내보내기 옵션](vector-editing-tools.resources/demo-svg.png "SVG을 위한 Illustrator 내보내기 옵션"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Designer의 다른 소프트웨어 및 SVG 속성에서 내보내는 SVG 제한에 대한 자세한 내용은 [벡터 그래픽(SVG) 리소스](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) 섹션을 참조하십시오.


## 도구

페인팅 도구와 옵션은 [2D 보기](https://docs.substance3d.com/display/SDDOC/2D+view) 패널 내의 *도구 모음*&#x200B;에 정렬되어 있습니다. 이러한 도구 모음은 패널의 *아무 면* 또는 *부동 도구 모음*&#x200B;으로 재배치할 수 있습니다. 이 도구 모음의 *핸들*&#x200B;에 있는 **LMB**&#x200B;를 클릭하여 누른 다음, 삼중선으로 표시한 다음 **LMB**&#x200B;를 원하는 위치에 놓습니다.

벡터 편집 도구가 활성화되면 두 개의 도구 모음이 표시됩니다.

* **도구 선택** **도구 모음**: *도구 선택*&#x200B;과 *채우기/윤곽선 색상*&#x200B;을 사용할 수 있으며 기본적으로 2D 보기 패널의 *왼쪽*&#x200B;에 있습니다
* **도구 옵션 도구 모음**: *현재 선택한 도구*&#x200B;에 대한 *옵션*&#x200B;을 설정할 수 있으며 기본적으로 2D 보기 패널의 *상단*&#x200B;에 배치됩니다.

키보드 단축키를 사용하면 도구에 빠르게 액세스할 수 있으며 도구/함수 이름 뒤 괄호 사이에 아래와 같이 표시됩니다.

+++ 색상 선택 항목

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) **색상 선택** *축소판*&#x200B;을 사용하면 벡터 모양에 대해 *채우기* 및 *윤곽선* 색상을 정의할 수 있습니다. 다음 방법으로 각 색상에 대한 **색상 편집기**&#x200B;를 열 수 있습니다.

* **채우기 색상:** *채우기* 색상 축소판(맨 위)을 클릭하거나 캔버스에서 LMB를 두 번 클릭합니다

* **윤곽선 색상:** *윤곽선* 색상 축소판(아래쪽)을 클릭하거나 *Ctrl*&#x200B;을 누른 채 캔버스에서 LMB를 두 번 클릭합니다.

그러면 설정된 색상이 *현재 선택한 모양*&#x200B;에 적용됩니다.

현재 *윤곽선* 색상이 *검정*&#x200B;인 경우(예: 광도 0 또는 RGB(0, 0, 0)) *윤곽선 색상 썸네일을 클릭할 때까지*&#x200B;선택한 모양에 적용되지 않습니다&#x200B;*.*

+++

+++ 변환

![변형 도구](vector-editing-tools.resources/2dview-vectorediting-transformation.png "변형 도구"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) **변형** 도구(V)는 모양을 선택할 수 있으며, 모양을 선택하면 변형 기즈모에 포함됩니다.\
이 gizmo를 사용하면 다음 작업을 수행할 수 있습니다.

| 액션 | 설명 |
| :-- | :-- |
| **이동** | gizmo *내부*&#x200B;에서 LMB를 길게 클릭합니다. |
| **크기 조절** | 기즈모를 따라 *정사각형 핸들*&#x200B;에서 LMB를 길게 클릭하여 개체를 가로, 세로 또는 양방향으로 *크기 조절*&#x200B;합니다. 기본적으로 크기 조절은 gizmo의 *반대* 쪽에 있는 핸들에 상대적으로 적용됩니다. Alt 키를 누르면 상대적으로 gizmo의 *중앙*&#x200B;에 대해 크기 조절을 수행할 수 있고, Shift 키를 누르면 *gizmo 너비/Height*&#x200B;비율&#x200B;*을 잠금*&#x200B;할 수 있습니다. |
| **회전** | gizmo를 따라 *정사각형 핸들* 옆에 있는 LMB를 길게 클릭한 다음 gizmo의 *바깥쪽*&#x200B;을 누릅니다. |

+++

+++ 노드

![노드 도구](vector-editing-tools.resources/2dview-vectorediting-node.png "노드 도구"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) **노드** 도구(A)를 사용하면 선택한 모양의 개별 정점(즉, 노드)을 선택하고 위치와 핸들을 편집하며 정점을 추가 및 제거할 수 있습니다. 모양을 선택하면 다음 작업을 수행할 수 있습니다.

| 액션 | 설명 |
| :-- | :-- |
| **정점 추가** | 모양 윤곽선의 Ctrl+LMB |
| **정점 제거** | 정점의 Ctrl+LMB |
| **정점 이동** | 정점에서 LMB 유지 |
| **정점 핸들 이동** | 핸들에서 LMB 유지 |
| **정점 핸들을 독립적으로 이동** | 핸들에서 Alt+LMB를 누릅니다. 핸들은 *다시 설정*&#x200B;이 될 때까지 이 지점을 지나면 *연결 해제*&#x200B;됩니다. |
| **핸들 재설정** | 정점에서 Alt+LMB를 클릭합니다. 핸들이 *정점 위치*(으)로 다시 설정됩니다 |
| **다시 설정된 정점 핸들 이동** | 정점에서 Alt+LMB를 누릅니다. *연결된* 핸들이 표시됩니다. |

+++

+++ 모양

![모양 도구](vector-editing-tools.resources/2dview-vectorediting-main.png "모양 도구"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) **모양** 도구(M)는 현재 *채우기* 색상을 사용하여 다음과 같은 기본 모양 세트를 제공합니다.

* 직사각형
* 타원형
* 둥근 사각형: 둥근 각도에는 잠금 반경이 있습니다.
* 다각형: 팔각형을 만듭니다.

프리미티브를 그리려면 캔버스의 *모퉁이*&#x200B;에서 임의의 위치에 LMB를 유지합니다. Alt+LMB를 누르고 *중앙*&#x200B;에서 모양을 그립니다.

+++

+++ 펜

![펜 도구](vector-editing-tools.resources/2dview-vectorediting-pen.png "펜 도구"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) **펜** 도구(P)를 사용하면 현재 *채우기* 색상을 사용하여 새 사용자 지정 모양을 그릴 수 있습니다. 두 가지 모드를 사용할 수 있습니다. **경로** 및 **자유형**.

**경로**

모양은 한 번에 하나의 정점으로 그려집니다. 다음과 같은 컨트롤을 사용할 수 있습니다.

| 액션 | 설명 |
| :-- | :-- |
| **직선 시작/직선 종료 정점 추가** | LMB 를 클릭합니다. |
| **곡선 시작/곡선 종료 정점 추가**(정렬된 접선) | LMB 키를 누른 상태에서 드래그 |
| **곡선 시작/곡선 종료 정점 추가**(정렬되지 않은 접선) | LMB 키를 누른 상태에서 드래그한 다음 Alt+LMB 키를 누릅니다 |
| **곡선 시작/직진 정점 추가** | 곡선 시작/곡선 종료 정점(정렬되지 않은 접선)과 동일하지만, 종료 선은 *새 정점 상단*&#x200B;에 배치해야 합니다. |
| **직선 시작/곡선 종료 정점 추가** | Alt+LMB를 누른 상태에서 드래그 |
| **다음 정점에서 모양 닫기** | Ctrl 키 |
| **현재 정점에서 모양 닫기** | Enter 키를 누르거나 현재 모양의 *첫 번째 정점*&#x200B;에서 LMB를 클릭합니다 |

**자유형**

LMB를 누른 상태에서 캔버스를 가로질러 펜을 드래그하여 모양을 직접 그릴 수 있습니다.

정점은 선을 따라 *자동으로 배치*&#x200B;되므로 결과 패스는 가능한 한 획과 일치합니다. 모양이 선이 끝날 때 *자동으로 닫힘*&#x200B;되어 첫 번째 정점과 선의 마지막 정점을 연결합니다.

+++

+++ 돌출

![돌출 도구](vector-editing-tools.resources/2dview-vectorediting-extrude.png "돌출 도구"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) **돌출** 도구(E) *선택한*&#x200B;그리기 모드&#x200B;*를 사용하여 경로를 따라 그려진*&#x200B;설정된 직경&#x200B;*의 모양을 함께 추가*&#x200B;하고, 옵션 도구 모음에 설정된 *병합 모드* 다음에 캔버스에 결과를 적용합니다.

다음과 같은 그리기 모드를 사용할 수 있습니다.

| 드로잉 모드 | 설명 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **자유형** | LMB를 누른 상태에서 캔버스를 가로질러 펜을 드래그하여&#x200B;*직접 모양을 그립니다*.<br>모양이 획이 끝나면 함께 추가됩니다. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **다각형** | LMB를 클릭하여 각도를 추가하여 *한 번에 한 개의 면*&#x200B;을 그립니다.<br>Enter 키를 누르면 모양이 함께 추가됩니다.<br><br>그려진 모양은 다음 매개 변수를 사용하여 제어할 수 있습니다.<ul><li><b>크기</b>: 커서 위치에 그려진 방사형 모양의 직경을 제어합니다.</li><li><b>Smoothness</b>: 선 끝에 함께 추가할 때 그린 모양이 *다듬어지고 단순해지는* 정도를 제어합니다.</li></ul> |

그리기가 완료되면 모양이 함께 추가되고 사용 가능한 *병합 모드* 중 하나를 사용하여 현재 선택한 모양과 병합됩니다.

| 병합 모드 | 설명 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **병합 안 함** | 선택한 셰이프의 *위*&#x200B;에 *별도의 개체*(으)로 셰이프가 그려집니다. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **연합** | 선택한 셰이프에 *추가*&#x200B;되었습니다. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **빼기** | 모양은 선택한 모양 중 *잘라내기*&#x200B;입니다. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **교차** | 새 모양과 선택한 모양의 *겹치는* 부분만 남아 있습니다. |

+++


## 모양 작업

![모양 작업](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "모양 작업"){zoomable="yes"}

위에 나열된 도구 외에도 RMB를 클릭할 때 사용할 수 있는 컨텍스트 메뉴를 사용하여 *선택한 모양*&#x200B;에 대해 여러 작업을 수행할 수 있습니다. 이러한 작업은 거의 모두 키보드 단축키(아래 괄호 안)가 다음 범주로 구성되어 있습니다.

+++ 모양 추가 및 제거

| 액션 | 단축키 | 설명 |
| :-- | :-- | :-- |
| **선택 영역 복사** | Ctrl + C | 선택한 모양을 클립보드에 복사 |
| **선택 영역 잘라내기** | Ctrl + X | 선택한 모양을 클립보드에 복사하고 모양을 *제거* |
| **붙여넣기** | Ctrl + V | *커서 위치*&#x200B;에서 현재 클립보드에 복사한 모양을 만듭니다. |
| **제자리에 붙여넣기** | Ctrl + Shift + V | *복사된 모양 위치*&#x200B;에서 현재 클립보드에 복사된 모양을 만듭니다. |
| **선택 영역 삭제** | 삭제 | 선택한 모양 제거 |

+++

+++ 모양 배열

모양은 캔버스에 있는 모양의 *순서*&#x200B;를 설정하는 *스택*&#x200B;에 정렬됩니다. 즉, 맨 위에 있습니다. 기본적으로 캔버스의 *상단*&#x200B;에 새 모양이 만들어지며, 다음 컨트롤을 사용하면 이러한 배열을 변경할 수 있습니다.

| 액션 | 단축키 | 설명 |
| :-- | :-- | :-- |
| **맨 앞으로 가져오기** | 홈 | 선택한 모양을 모양 스택의 *위쪽*(으)로 *올리기* |
| **앞으로 가져오기** | Page up | 모양 스택에서 선택한 모양을 *한 수준*&#x200B;씩 *올리기* |
| **뒤로 보내기** | Page down | 모양 스택에서 선택한 모양을 *한 수준*&#x200B;씩 *낮춥니다*. |
| **맨 뒤로 보내기** | 종료 | 선택한 모양을 모양 스택의 *아래쪽*(으)로 *내립니다* |

+++

+++ 새 SVG 이미지로 보내기

현재 이미지의 모양을 사용하여 현재 [패키지](../../../before-you-start/overview/overview.md)에서 *새 [SVG 리소스](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)*&#x200B;를 만들 수 있습니다. 이와 관련하여 다음 작업을 수행할 수 있습니다.

| 액션 | 설명 |
| :-- | :-- |
| **선택 영역을 새 SVG에 복사** | 새 SVG 리소스를 만들고 선택한 모양을 이 새 이미지에서 *제자리에* 복사합니다. |
| **선택 영역을 새 SVG으로 잘라내기** | 새 SVG 리소스를 만들고 선택한 모양을 이 새 이미지에서 *원래 위치*&#x200B;에 복사하고 *현재 이미지*&#x200B;에서 *제거*&#x200B;합니다. |

+++
