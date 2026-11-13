---
title: 재질 설정
description: SDF 장면 재질의 기본 색상, 거칠기 및 금속성을 설정합니다.
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '111'
ht-degree: 5%
---

# 재질 설정

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![재질 설정 아이콘](set-material.png "재질 설정")

<b>내부:</b> 3D 함수 > 재질

</td>
<td width="100.00%" style="border: 0;" valign="top">

## 설명

SDF 장면 재질의 기본 색상, 거칠기 및 금속성을 설정합니다.

그런 다음 [모양 스플래터 v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)의 출력에서 모든 스플래터 SDF 모양에 대해 이러한 값을 검색할 수 있습니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

|                            |                                  |
|----------------------------|----------------------------------|
| <b>SDF 장면</b> *부동* | 입력 SDF 장면입니다. |
| <b>기본 색상</b> *부동3* | 설정할 RGB 기본 색상 값입니다. |
| <b>금속성</b> *부동* | 설정할 금속도 값입니다. |
| <b>거칠음</b> *부동* | 설정할 거칠기 값입니다. |
