---
title: 원통
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 프리미티브 > 원통
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# 원통

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![원통 아이콘](./3d-sdf-cylinder.png "원통")

**내부:** SDF 함수 > 기본

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

조정 가능한 Height, 반경 및 모서리의 라운딩이 가능한 원통용 SDF 함수.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **Height** *부동* | 기준에서 실린더의 Z-up Height.<br><br><i>기본값: 1</i> |
| **반경** *부동* | 원통의 반경입니다.<br><br><i>기본값: 0.5</i> |
| **반올림** *부동* | 원통의 가장자리에 적용된 둥근 호의 반경.<br><br><i>참고:</i> 둥근 반경이 교차하는 위치에 하드 가장자리가 나타날 수 있습니다.<br><br><i>기본값: 0</i> |
| **피벗 위치(로컬)** *부동 3* | 원통의 로컬 피벗의 세계 공간 위치입니다. 여기서 (0, 0, 0)은 피벗을 원통의 중심에 배치합니다.<br><br><i>기본값: (0, 0, -0.5)</i> |
| **중앙 위치** *부동3* | 원통의 피벗의 세계 공간 위치입니다.<br><br><i>기본값: (0, 0, 0)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
