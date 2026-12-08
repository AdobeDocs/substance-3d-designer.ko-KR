---
title: 평면
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 프리미티브 > 평면
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# 평면

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![평면 아이콘](./3d-sdf-plane.png "평면")

**내부:** SDF 함수 > 기본

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

조정할 수 있는 방향, 위치 및 크기의 평면에 대한 SDF 함수.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **일반** *부동 3* | 평면의 방향을 제어하는 월드 공간 수직 벡터.<br>벡터가 정규화되었습니다.<br><br><i>기본값: (0, 0, 1)</i> |
| **크기** *부동2* | X 및 Y의 평면 크기입니다.<br><br><i>기본값: (1, 1)</i> |
| **Thickness** *부동* | 모든 방향으로 적용된 평면의 Thickness.<br>Thickness이 증가할 때 평면이 둥글게 됩니다.<br><br><i>기본값: 0</i> |
| **중앙 위치** *부동3* | 평면의 피벗의 세계 공간 위치입니다.<br><br><i>기본값: (0, 0, 0)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
