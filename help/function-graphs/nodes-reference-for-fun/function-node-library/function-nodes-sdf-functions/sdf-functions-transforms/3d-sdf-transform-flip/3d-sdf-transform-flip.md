---
title: 뒤집기
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 합성 그래프 > SDF 함수 > 노드 라이브러리 > 뒤집기
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '119'
ht-degree: 3%
---

# 뒤집기

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![아이콘 뒤집기](./3d-sdf-transform-flip.png "뒤집기")

<b>SDF 함수:</b> 변환 >

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 설명

입력 SDF 모양에 미러 변환을 적용합니다.<br>기본적으로 선택한 축에서 음수 배율을 수행합니다.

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
| <b>미러링 축</b> *정수3* | Integer3을 사용하여 원하는 미러링 축을 설정합니다.<br>예: (1, 0, 0)은 X축을 미러링합니다.<br><br><i>기본값: (1, 0, 0)</i> |
| <b>P</b> *부동3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
