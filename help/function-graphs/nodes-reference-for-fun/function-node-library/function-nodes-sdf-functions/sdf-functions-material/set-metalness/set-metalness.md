---
title: 금속 설정
description: SDF 장면 재질의 금속성을 설정합니다.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 4%
---

# 금속 설정

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![metalness 설정 아이콘](set-metalness.png "metalness 설정")

**내부:** 3D 함수 > 재질

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

SDF 장면 재질의 금속성을 설정합니다.

그런 다음 [모양 스플래터 v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)의 *SDF metalness* 출력에서 모든 스플래터 SDF 모양에 대해 이 값을 검색할 수 있습니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
|--------------------------|-----------------------------|
| **SDF 장면** *부동* | 입력 SDF 장면입니다. |
| **금속** *부동* | 설정할 금속도 값입니다. |
