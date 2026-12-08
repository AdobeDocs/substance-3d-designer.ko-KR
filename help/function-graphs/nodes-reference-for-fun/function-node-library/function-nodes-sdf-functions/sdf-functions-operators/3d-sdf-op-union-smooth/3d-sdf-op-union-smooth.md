---
title: 매끄럽게 합치기
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 합치기
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# 매끄럽게 합치기

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![합치기 매끄럽게 아이콘](./3d-sdf-op-union-smooth.png "합치기 매끄럽게")

**내부:** SDF 함수 > 연산자

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

두 SDF 모양의 추가된 볼륨을 반환하며 교차점의 가장자리를 매끄럽게 조정합니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| <b>SDF 1</b> *부동* | 첫 번째 SDF 모양입니다. |
| <b>SDF 2</b> *부동* | 두 번째 SDF 모양입니다. |
| **Smoothness** *부동* | 교차점의 가장자리에서 시작되는 매끄러움 반경입니다.<br><br><i>기본값: 0</i><br><br><i>참고:</i> 매끄러움 반경이 교차하는 곳에 뚜렷한 가장자리가 나타날 수 있습니다. |
