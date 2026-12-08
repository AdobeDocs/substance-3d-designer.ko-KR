---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer 함수 그래프의 함수 노드에 액세스하여 사용자 정의 함수 그래프를 호출하고 실행합니다.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 함수
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# 함수 노드

함수 변환은 그들이 나타내는 수학적 입력 값에 따른 함수이다.

입력 커넥터는 일반적으로 유형이 지정되지 않았지만 모든 값 유형을 지원하지는 않습니다.

## 노드 목록

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Pow 노드 아이콘](function-nodes.resources/Pow_Node.jpg "Pow 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**펑**

첫 번째 입력 값을 두 번째 입력 값 `X^Y` 값으로 반환합니다.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![2Pow 노드 아이콘](function-nodes.resources/2Pow_Node.jpg "2Pow 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

입력 값의 제곱으로 2를 반환합니다. `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![정사각형 루트 노드 아이콘](function-nodes.resources/SquareRoot_Node.jpg "정사각형 루트 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**제곱근**

입력 값의 제곱근을 반환합니다. `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![지수 노드 아이콘](function-nodes.resources/Exponential_Node.jpg "지수 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**지수**

해당 입력 값의 지수 값을 반환합니다. `e^X`\
`e`은(는) 2.7182818과(와) 거의 같습니다.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![로그 노드 아이콘](function-nodes.resources/Logarithm_Node.jpg "로그 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**로그**

해당 입력 값의 자연 로그를 반환합니다. `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![로그 기본 2 노드 아이콘](function-nodes.resources/LogarithmBase2_Node.jpg "로그 기본 2 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**로그 기준 2**

해당 입력 값의 밑이 2인 로그를 반환합니다. `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![절대 노드 아이콘](function-nodes.resources/Absolute_Node.jpg "절대 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**절대**

해당 입력의 절대값을 반환합니다. `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceil 노드 아이콘](function-nodes.resources/Ceil_Node.jpg "Ceil 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

입력 값을 올림합니다. X보다 작지 않은 가장 작은 정수 값을 반환합니다. `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Floor 노드 아이콘](function-nodes.resources/Floor_Node.jpg "Floor 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**Floor**

입력 값을 내림합니다. X보다 크지 않은 가장 큰 정수 값을 반환합니다. `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![선형 보간 노드 아이콘](function-nodes.resources/LinearInterpolation_Node.jpg "선형 보간 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**선형 보간**

부동 값의 함수인 `(1 - X) * A + X * B` 두 값 사이의 선형 보간을 반환합니다.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![최소 노드 아이콘](function-nodes.resources/Minimum_Node.jpg "최소 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**최소**

두 입력 값 중 가장 낮은 값을 반환합니다. `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![최대 노드 아이콘](function-nodes.resources/Maximum_Node.jpg "최대 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**최대**

두 입력 값 중 가장 큰 값을 반환합니다. `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![코사인 노드 아이콘](function-nodes.resources/Cosine_Node.jpg "코사인 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**코사인**

입력 값의 코사인을 라디안 단위로 반환합니다. `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![사인 노드 아이콘](function-nodes.resources/Sine_Node.jpg "사인 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**사인**

입력 값의 사인을 라디안 단위로 반환합니다. `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![접선 노드 아이콘](function-nodes.resources/Tangent_Node.jpg "접선 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**접선**

입력 값의 탄젠트를 라디안으로 반환합니다. `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![아크탄젠트 2 노드 아이콘](function-nodes.resources/ArcTangent2_Node.jpg "아크탄젠트 2 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**호 접선 2**

입력 2D 벡터와 가로 사이의 각도를 반환합니다.

**카티시안** 함수의 역수입니다.\
일반적인 `atan2` 함수와 같이 입력 벡터의 X 및 Y 구성 요소를 전환할 필요는 없습니다.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![절대 노드 아이콘](function-nodes.resources/Absolute_Node.jpg "절대 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**데카르트**

극좌표를 직교좌표로 변환합니다.

**Arc tangent 2** 함수의 역수입니다. `Length * Float2(cos(Angle), sin(Angle))`\
극좌표는 원점으로부터의 거리와 수평으로부터의 라디안 각도입니다.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![임의 노드 아이콘](function-nodes.resources/Random_Node.jpg "임의 노드 아이콘")

</td>
<td width="75%" style="border: 0;" valign="top">

**무작위**

0에서 입력 값 `X` 사이의 임의의 값을 반환합니다.

</td>
</tr>
</table>
