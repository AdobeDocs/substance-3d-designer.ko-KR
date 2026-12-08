---
title: 피라미드
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 프리미티브 > 피라미드
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# 피라미드

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![피라미드 아이콘](./3d-sdf-pyramid.png "피라미드")

**내부:** SDF 함수 > 기본

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

조정 가능한 Height, 베이스 크기 및 베이스 위치의 피라미드용 SDF 함수.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **Height** *부동* | 기본 피라미드의 꼭짓점의 Z-업 Height.<br><br><i>기본값: 1</i> |
| **기본 크기** *부동2* | X 및 Y에 있는 피라미드 기반의 크기입니다.<br><br><i>기본값: (1, 1)</i> |
| **기본 위치** *부동3* | 피라미드 기반의 월드 공간 위치입니다.<br><br><i>기본값: (0, 0, 0)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
