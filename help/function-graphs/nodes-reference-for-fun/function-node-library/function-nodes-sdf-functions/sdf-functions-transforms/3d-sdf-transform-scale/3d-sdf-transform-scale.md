---
title: 비율
description: 'Designer > Substance 합성 그래프 > 노드 참조: Substance 합성 그래프 > SDF 함수 > 노드 라이브러리 > 노드 비율 조정'
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# 비율

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![크기 조절 아이콘](./3d-sdf-transform-scale.png "크기 조절")

**SDF 함수:** 변환 >

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

SDF 모양의 비율을 균일하게 조정합니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **SDF** *부동* | 입력 SDF 셰이프입니다. |
| **크기 조절** *부동* | 균일 배율 계수입니다.<br><br><i>기본값: 1</i> |
| **피벗 위치** *부동3* | SDF 모양의 중심에 피벗을 배치하는 SDF 모양의 로컬 피벗의 세계 공간 위치입니다. <br>크기 조정의 원본을 정의합니다.<br><br><i>기본값: (0, 0, 0)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
