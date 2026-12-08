---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: 노드를 효율적으로 연결하기 위한 Substance 3D Designer 그래프 보기의 링크 생성 모드에 대해 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 링크 생성 모드
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# 링크 생성 모드

Substance 그래프에서 다음 세 가지 모드 중 하나를 사용하여 노드를 연결할 수 있습니다.

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![링크 만들기 모드: 표준](link-creation-modes.resources/link-creation-mode-standard.gif "링크 만들기 모드: 표준"){zoomable="yes"}\
*확대하려면 클릭*

</td>
<td style="border: 0;" valign="top">

![링크 만들기 모드: 재질](link-creation-modes.resources/link-creation-mode-material.gif "링크 만들기 모드: 재질"){zoomable="yes"}\
*확대하려면 클릭*

</td>
<td style="border: 0;" valign="top">

![링크 만들기 모드: 소형 재질](link-creation-modes.resources/link-creation-mode-compact-material.gif "링크 만들기 모드: 소형 재질"){zoomable="yes"}\
*확대하려면 클릭*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **표준** (1)

조건이 적용되지 않습니다.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **재질** (2)

입력과 출력은 사용량에 따라 일치합니다.

둘 중 하나만 사용이 있는 경우 표준 모드에서와 같이 연결이 수행됩니다.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **컴팩트 재질** (3)

재질과 동일합니다.

동일한 *그룹*&#x200B;에 속한 입력과 출력이 축소되었습니다.

</td>
</tr>
</table>

그래프 도구 모음에서 ![](link-creation-modes.resources/link-creation-mode.png) **링크 만들기 모드** 버튼을 클릭하거나 위에 나열된 키보드 단축키를 사용하여 언제든지 모드 간에 전환할 수 있습니다.

**재질** 및 **압축 재질** 모드에서는 *일치하지 않는 사용*&#x200B;을 사용하는 입력과 출력 사이의 연결이 금지됩니다.

## 모드

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>재질 | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>컴팩트 재질 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **입력** | 모든 입력이 표시됩니다. | 모든 입력이 표시됩니다. | 그룹당 입력 1개만 |
| **출력** | 모든 출력이 표시됩니다. | 모든 출력이 표시됩니다 | 그룹당 1개의 출력만 |
| **링크** | 모든 링크가 표시됩니다. | 모든 링크가 표시됩니다. | 그룹당 링크 1개(녹색) |
| **연결** | 링크를 하나씩 연결합니다. | 일치하는 사용을 기반으로 여러 링크를 다중 링크 재질 그룹으로 연결합니다.<br>한 쪽 끝에 사용법이 있는 경우 연결은 표준 연결입니다. | 단일 링크 재질 그룹으로 링크를 함께 연결합니다. |

{style="table-layout:fixed"}

## 그룹 할당

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

**재질** 및 **압축 재질** 모드를 사용하려면 그래프의 **입력** 및 **출력** 노드에 그룹을 할당해야 합니다.

**그룹** 속성에 그룹 이름을 입력하여 노드의 **특성** 매개 변수에 그룹을 할당합니다. 그룹은 임의의 문자열 값이 될 수 있으며, 대/소문자를 구분하는 *정확히 동일한* 그룹 이름을 공유하는 경우 링크가 그룹화됩니다.

그래프의 그룹화된 입력 및 출력은 해당 그래프를 참조하는 노드 인스턴스에서 *어두운 캡슐에 둘러싸인 형태*&#x200B;로 시각적으로 표시됩니다.

</td>
<td width="25%" style="border: 0;" valign="top">

![노드의 그룹 캡슐](link-creation-modes.resources/link-creation-mode-group-node.png "노드의 그룹 캡슐"){zoomable="yes"}

</td>
</tr>
</table>

![그룹 특성](link-creation-modes.resources/link-creation-mode-group.png "그룹 특성"){zoomable="yes" align="center"}\
*확대하려면 클릭*

## 사용량과 링크 일치

링크를 그룹화하면 개별 입력을 출력과 일치시켜야 합니다. 이 작업은 **입력** 및 **출력** 노드의 **사용량** 특성을 통해 수행됩니다. 입력 및 출력 *일치* 사이의 사용인 경우 링크가 만들어집니다. 일치하는 사용이 없으면 링크가 만들어지지 않습니다.

![사용 특성](link-creation-modes.resources/link-creation-mode-usage.png "사용 특성"){zoomable="yes" align="center"}\
*확대하려면 클릭*
