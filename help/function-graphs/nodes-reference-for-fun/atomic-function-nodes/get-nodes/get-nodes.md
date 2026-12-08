---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer 함수 그래프에서 노드 가져오기 를 액세스하여 변수 값과 데이터를 검색합니다.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 변수
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# 변수

변수는 **값을 저장**&#x200B;하여 나중에 가져오기(**가져오기**) 및/또는 수정(**설정**)하는 방법입니다.

![Substance 함수 그래프 - Get float](get-nodes.resources/assign-getfloat.gif "Substance 함수 그래프 - Get float"){width="80%" zoomable="yes" align="center"}

Get 노드가 기본적으로 수행하는 작업은 동적 변수를 가져와 함수에 사용하기 위해 Get Nodes의 출력에서 반환하는 것입니다. 이러한 Get 노드는 [그래프 매개 변수](../../../../compositing-graphs/graph-parameters/graph-parameters.md)에 정의된 입력 매개 변수와 [매개 변수 함수](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) 사이의 링크를 형성합니다.

Get 노드를 사용할 때마다 드롭다운 메뉴에서 사용 가능한 값을 선택해야 합니다. Get 노드는 **해당 형식의 값을 가져옵니다**. 즉, Get 노드의 메뉴에만 유효한 옵션이 표시되며 유효하지 않은 옵션은 선택할 수 없습니다. 변수를 사용할 수 없는 경우 유형 불일치가 있음을 의미합니다

많은 **기본 제공 변수**&#x200B;가 있습니다. 사전 정의된 특수 변수는 자신을 선언할 수 없습니다. 이는 매우 중요하며, 아래에 있는 노드에 대해서는 사용할 수 있는 시스템 변수가 나열되어 있습니다.

매개 변수가 [노출](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)인 경우 올바른 형식의 Get 노드만 포함하는 매개 변수 함수를 적용하는 것으로 구성됩니다.


## 가져오기

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Get float2 - Icon](get-nodes.resources/fn_variables_getfloat2.png "Get float2 - Icon"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

이러한 노드를 사용하면 *현재 범위*&#x200B;에 있는 변수 값을 가져올 수 있습니다.

가져올 변수의 이름은 속성 도크에서 설정됩니다.

</td>
</tr>
</table>

&#39;Get&#39; 노드에는 유의해야 하는 몇 가지 제한 사항이 있습니다.

* **형식이 지정되었습니다**. 따라서 변수가 노드와 동일한 형식의 값을 보유하는지 확인해야 합니다. 유형 불일치가 콘솔에 보고됩니다.
* **현재 범위에 변수**&#x200B;이(가) 있는지 확인하지 않습니다. Console에 찾을 수 없는 변수가 보고됩니다.
* Sequence와 같은 컨트롤 흐름 노드를 사용하는 복잡한 함수에서는 변수를 설정하고 가져오는 **순서**&#x200B;에 주의해야 합니다. Designer에서 &#39;설정하기 전에 받기&#39;의 사례를 감지하면 Console에 보고됩니다.

>[!NOTE]
>
> 여러 &#39;Get&#39; 노드는 현재 컨텍스트에 따라 기존 값에 액세스할 수 있는 내장 변수를 제공합니다(예: 노드의 현재 픽셀 위치, 픽셀 프로세서의 현재 타일링 모드 등).
> 
> 모든 기본 제공 변수는 [이 전용 페이지](../../../../function-graphs/variables/system-variables/system-variables.md)에 나열됩니다.

### 노드 가져오기

+++ 부동

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![부동 소수점 가져오기 - 아이콘](get-nodes.resources/fn_variables_getfloat.png "부동 소수점 가져오기 - 아이콘"){width="200px"}\
**부동 받기**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float2 - Icon](get-nodes.resources/fn_variables_getfloat2.png "Get float2 - Icon"){width="200px"}\
**부동 받기**

</td>
<td width="25%" style="border: 0;" valign="top">


![Get float3 - Icon](get-nodes.resources/fn_variables_getfloat3.png "Get float3 - Icon"){width="200px"}\
**부동 받기**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float4 - Icon](get-nodes.resources/fn_variables_getfloat4.png "Get float4 - Icon"){width="200px"}\
**부동 받기**

</td>
</tr>
</table>

+++

+++ 정수

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![정수 가져오기 - 아이콘](get-nodes.resources/fn_variables_getint.png "정수 가져오기 - 아이콘"){width="200px"}
**정수 가져오기**

</td>
<td width="25%" style="border: 0;" valign="top">

![정수2 가져오기 - 아이콘](get-nodes.resources/fn_variables_getint2.png "정수2 가져오기 - 아이콘"){width="200px"}\
**Integer2 가져오기**

</td>
<td width="25%" style="border: 0;" valign="top">

![정수 가져오기3 - 아이콘](get-nodes.resources/fn_variables_getint3.png "정수 가져오기3 - 아이콘"){width="200px"}\
**정수 가져오기3**

</td>
<td width="25%" style="border: 0;" valign="top">

![정수4 가져오기 - 아이콘](get-nodes.resources/fn_variables_getint4.png "정수4 가져오기 - 아이콘"){width="200px"}\
**Integer4 가져오기**

</td>
</tr>
</table>

+++

+++ 기타

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![부울 가져오기 - 아이콘](get-nodes.resources/fn_variables_getboolean.png "부울 가져오기 - 아이콘"){width="200px"}\
**부울 가져오기**

</td>
<td width="25%" style="border: 0;" valign="top">

![문자열 가져오기 - 아이콘](get-nodes.resources/fn_variables_getstring.png "문자열 가져오기 - 아이콘"){width="200px"}\
**문자열 가져오기**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## 설정

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![설정: 노드 아이콘](get-nodes.resources/fn_variables_set.png "설정: 노드 아이콘"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

설명을 아직 사용할 수 없습니다.

</td>
</tr>
</table>

## Is defined

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![정의됨: 노드 아이콘](get-nodes.resources/fn_variables_isdefined.png "정의됨: 노드 아이콘"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

설명을 아직 사용할 수 없습니다.

</td>
</tr>
</table>
