---
title: 대칭
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 대칭
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '182'
ht-degree: 2%
---

# 대칭

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![대칭 아이콘](./3d-sdf-op-symmetry.png "대칭")

<b>내부:</b> SDF 함수 > 연산자

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 설명

거울 평면에서 SDF 모양을 뒤집어 복제한 다음 기본 SDF 모양과 복제한 모양의 합집합을 반환합니다.<br>대칭은 모든 축에 동시에 적용할 수 있습니다.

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
| <b>SDF</b> *부동* | 입력 SDF 셰이프입니다. |
| <b>평면 위치 미러링</b> *부동3* | 미러 평면 중앙의 세계 공간 위치입니다.<br>대칭이 여러 축에 적용된 경우 이 위치는 모든 미러 평면에서 공유됩니다.<br><br><i>기본값: (0, 0, 0)</i> |
| <b>미러링 축</b> *정수3* | 원하는 미러링 축을 설정합니다.<br><br>예: (1, 0, 0)은 X축에 대칭을 적용합니다.<br><br><i>기본값: (1, 0, 0)</i> |
| <b>축 뒤집기</b> *정수3* | 대칭 이동할 축을 설정합니다.<br><br>예: (1, 0, 0)은 X축의 대칭 방향을 대칭 이동합니다.<br><br><i>기본값: (0, 0, 0)</i> |
| <b>사전 오프셋</b> *부동3* | 대칭 연산자를 적용하기 전에 모양에 적용된 X, Y, Z축의 오프셋 |
