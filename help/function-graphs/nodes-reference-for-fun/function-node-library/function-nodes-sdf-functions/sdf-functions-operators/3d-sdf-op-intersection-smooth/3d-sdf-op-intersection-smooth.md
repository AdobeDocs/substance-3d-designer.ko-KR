---
title: 교차점 매끄럽게
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 교차 매끄럽게
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# 교차점 매끄럽게

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![교차점 매끄럽게 아이콘](./3d-sdf-op-intersection-smooth.png "교차점 매끄럽게")

**내부:** SDF 함수 > 연산자

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

두 SDF 모양에 공통적인 볼륨을 반환합니다. 두 모양이 겹치는 위치에서 생성된 볼륨을 효과적으로 반환하며 교차의 가장자리를 매끄럽게 조정합니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **SDF 1** *부동* | 첫 번째 SDF 모양입니다. |
| **SDF 2** *부동* | 두 번째 SDF 모양입니다. |
| **Smoothness** *부동* | 두 SDF 모양의 교차점에 있는 가장자리의 Smoothness.<br><br><i>참고:</i> 매끄러움 반지름이 교차하는 곳에 뚜렷한 가장자리가 나타날 수 있습니다.<br><br><i>기본값: 0</i> |
