---
title: '빼기 부드럽게 '
description: 'Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 빼기 매끄럽게 '
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 1%
---

# 빼기 부드럽게

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![빼기 매끄럽게 아이콘](./3d-sdf-op-subtraction-smooth.png "빼기 매끄럽게 ")

<b>내부:</b> SDF 함수 > 연산자

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 설명

SDF 2 모양에서 SDF 1 모양의 볼륨을 뺍니다. 이 두 모양이 교차하는 지점에는 조정 가능한 스무딩이 적용됩니다.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

|  |  |
| :--- | :--- |
| <b>SDF 1</b> *부동* | 뺄 SDF 셰이프입니다. |
| <b>SDF 2</b> *부동* | SDF 1 모양에서 빼는 SDF 모양입니다. |
| <b>Smoothness</b> *부동* | 두 모양의 교차점에 적용된 매끄러움.<br><br><i>참고:</i> 뚜렷한 가장자리가 매끄러움 반경이 교차하는 곳에 나타날 수 있습니다. |
