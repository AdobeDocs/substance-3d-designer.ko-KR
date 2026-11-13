---
title: 교차 서피스
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 교차 표면
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 1%
---

# 교차 서피스

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![교차 표면 아이콘](./3d-sdf-op-intersection-surface.png "교차 표면")

<b>내부:</b> SDF 함수 > 연산자

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 설명

조정 가능한 Thickness을 사용하여 다른 SDF 모양으로 교차되는 기본 SDF 모양 부분의 표면을 반환합니다.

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
| <b>기본 SDF</b> *부동* | 결과 서피스의 기반이 되는 SDF 모양입니다. |
| <b>SDF 교차</b> *부동* | 기본 SDF 모양과 교차하는 SDF 모양. |
| <b>Thickness</b> *부동* | 결과 표면의 Thickness.<br><br><i>기본값: 0.02</i> |
