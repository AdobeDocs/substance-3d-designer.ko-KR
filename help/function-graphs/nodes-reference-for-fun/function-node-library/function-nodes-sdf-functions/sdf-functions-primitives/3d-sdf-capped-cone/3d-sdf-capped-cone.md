---
title: 뚜껑이 있는 원뿔
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 프리미티브 > 닫힌 원추
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# 뚜껑이 있는 원뿔

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![닫힌 원뿔 아이콘](./3d-sdf-capped-cone.png "닫힌 원뿔")

**내부:** SDF 함수 > 기본

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

조정 가능한 베이스 및 상단 반지름의 원추형 SDF 함수.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **반경 기준** *부동* | 닫힌 원뿔의 기준선의 반경입니다.<br><br><i>기본값: 0.5</i> |
| **반경 위쪽** *부동* | 닫힌 원뿔의 위쪽 반경입니다.<br><br><i>기본값: 0.2</i> |
| **Height** *부동* | 기준에서 닫힌 원뿔의 Z-up Height.<br><br><i>기본값: 1</i> |
| **중앙 위치** *부동3* | 닫힌 원뿔의 피벗의 세계 공간 위치입니다.<br><br><i>기본값: (0, 0, 0)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
