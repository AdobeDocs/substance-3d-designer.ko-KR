---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Substance 3D Designer에서 점 노드와 포털 노드를 사용하여 연결 지점을 만들고 그래프 흐름을 구성할 수 있습니다.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 점 노드(포털도 포함)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# 점 노드(포털도 포함)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![그래프 항목: 점 노드(포털 포함)](../graph-items.resources/graphatomic_dot.png "그래프 항목: 점 노드(포털 포함)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

**점** 노드는 연결을 다시 라우팅하고 그룹화하여 그래프를 단순화하고 정리할 수 있는 도우미입니다. 이 옵션은 특히 다른 연결이나 노드에서 실행되는 긴 연결이 많은 그래프에 유용합니다.

점 노드 쌍을 **포털**(으)로 사용하여 장거리 또는 연결을 라우팅하기 어려운 위치에서 연결을 숨길 수 있습니다.

</td>
</tr>
</table>

## 점 노드 만들기

점 노드는 다음 방법 중 하나를 사용하여 그래프 유형에 추가할 수 있습니다.

+++ 링크에 삽입

**Alt** 키를 누른 상태에서 연결을 마우스로 가리키면 점 노드 미리 보기가 표시됩니다. 그런 다음 LMB를 클릭하여 해당 위치의 연결에 점 노드를 추가합니다.

![점 노드 삽입](dot-node.resources/dot-node-insert-optim.gif "점 노드 삽입"){zoomable="yes" align="center"}

+++

+++ 노드 커넥터

노드 커넥터에서 새 연결을 드래그하는 동안 **Alt** 키를 눌러 해당 위치에 점 노드를 삽입합니다.

계속해서 새 연결을 드래그하고 작업을 반복하여 원하는 방식으로 해당 연결을 라우팅할 수 있습니다.

![점: 커넥터에서 만들기](dot-node.resources/graph-dot_create-from-connector.gif "점: 커넥터에서 만들기"){width="80%" zoomable="yes" align="center"}

+++

+++ 노드 메뉴

**스페이스바**&#x200B;를 눌러 **노드 메뉴**&#x200B;를 표시한 다음 &#39;점&#39; 항목을 선택하거나 검색 필드에 `dot`를 입력하여 항목을 표시하고 더 빠르게 찾습니다.

![노드 메뉴의 점 노드](dot-node.resources/dot-node-insert-menu.png "노드 메뉴의 점 노드"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> 점 노드가 만들어지면 &#39;Name&#39; 속성에 자동으로 포커스가 할당되므로 노드 이름을 즉시 편집할 수 있습니다.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 링크 병합

점 노드와 같은 소스에서 시작된 링크 위로 점 노드를 이동하는 동안 **Alt**&#x200B;를 길게 눌러 함께 병합합니다.

</td>
<td width="40%" style="border: 0;" valign="top">

![링크 병합](dot-node.resources/dot-node-congrenate-links-optim.gif "링크 병합"){zoomable="yes"}

</td>
</tr>
</table>

## 포털

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![점 노드를 포털로 - 아이콘](dot-node.resources/dot-node-portal.png "점 노드를 포털로 - 아이콘")

</td>
<td width="85%" style="border: 0;" valign="top">

가독성을 떨어뜨리는 번거로운 긴 링크가 없어도 그래프에서 장거리에 걸쳐 데이터를 전송하기 위해 점 노드를 **포털**(으)로 사용할 수 있습니다. 이렇게 하면 점 노드 사이의 연결이 효과적으로 숨겨집니다.

</td>
</tr>
</table>

![점 노드를 포털로](dot-node.resources/dot-node-portal-demo.gif "점 노드를 포털로"){width="80%" zoomable="yes" align="center"}

### 포털 생성 중

송신기 점 노드의 이름이 지정되면 송신기와 수신기인 두 점 노드 사이에 포털이 자동으로 생성됩니다. 점 노드의 이름은 해당 **이름** 속성에서 고유한 식별자를 설정하여 지정합니다.

그래프에 이름이 지정된 점 노드가 하나 이상 있으면 다음을 통해 점 노드를 수신기로 연결할 수 있습니다.

* 수신기의 입력과 송신기의 출력 사이에 링크를 생성하는 행위
* 수신기의 **입력 포털** 속성에서 전송기의 이름을 선택합니다.

수신기를 복제하거나 복사하면 송신기에 대한 연결이 포털로 유지됩니다.

### 포털 식별 중

포털로 사용되는 점 노드에는 포털로 사용되는 커넥터 옆에 무선 신호 아이콘이 배치됩니다.

포털로 사용된 점 노드를 선택하면 다른 포털에 대한 숨겨진 연결이 점선으로 표시됩니다.

### 포털 삭제 중

전송자의 **이름**&#x200B;이 지워지거나 숨겨진 연결이 다음에 의해 삭제되면 포털이 삭제됩니다.

* 포털을 선택한 다음 숨겨진 연결을 선택하고 삭제합니다.
* 수신기를 선택하고 [속성]의 **입력 포털** 드롭다운 옆에 있는 **X** 단추를 누릅니다.

>[!IMPORTANT]
>
> [FX-맵 그래프](../../../../function-graphs/fxmaps/fxmaps.md)에서는 점 노드를 포털로 사용할 수 없습니다.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### 튜토리얼

Dot 노드에 대한 전용 튜토리얼을 포털로 제작했으며 축소판을 클릭하여 YouTube에서 볼 수 있습니다.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
