---
title: 셸
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 셸
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# 셸

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![셸 아이콘](./3d-sdf-op-shell.png "셸")

**내부:** SDF 함수 > 연산자

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

SDF 모양을 빈 공간으로 만들고 Thickness을 조정하여 결과 엔벨로프를 만들 수 있습니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :-- | :-- |
| **SDF** *부동* | 입력 SDF 셰이프입니다. |
| **Thickness** *부동* | 셸의 Thickness은 안쪽과 바깥쪽으로 모두 적용됩니다.<br>Thickness이 증가할 때 셸이 둥글게 됩니다.<br><br><i>기본값: 0.02</i> |
