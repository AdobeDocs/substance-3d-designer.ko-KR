---
title: 교차 서피스
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 연산자 > 교차 표면
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# 교차 서피스

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![교차 표면 아이콘](./3d-sdf-op-intersection-surface.png "교차 표면")

**내부:** SDF 함수 > 연산자

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

조정 가능한 Thickness을 사용하여 다른 SDF 모양으로 교차되는 기본 SDF 모양 부분의 표면을 반환합니다.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| **기본 SDF** *부동* | 결과 서피스의 기반이 되는 SDF 모양입니다. |
| **교차 SDF** *부동* | 기본 SDF 모양과 교차하는 SDF 모양. |
| **Thickness** *부동* | 결과 표면의 Thickness.<br><br><i>기본값: 0.02</i> |
