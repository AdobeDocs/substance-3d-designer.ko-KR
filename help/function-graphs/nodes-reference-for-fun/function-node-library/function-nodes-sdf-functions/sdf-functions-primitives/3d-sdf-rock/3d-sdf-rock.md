---
title: 록
description: Designer > Substance 합성 그래프 > Substance 합성 그래프의 노드 참조 > 노드 라이브러리 > SDF 함수 > 프리미티브 > 바위
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# 록

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![바위 아이콘](./3d-sdf-rock.png "바위")

**내부:** SDF 함수 > 기본

</td>
<td width="70%" style="border: 0;" valign="top">

## 설명

SDF 함수를 사용하여 빌드된 파라메트릭 및 임의화 가능한 바위 모양의 SDF 함수.

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 함수와 관련된 개념 및 작업 과정에 대해 자세히 알아보려면 전용 페이지로 이동하십시오. [SDF 함수 작업](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 입력

| 이름 | 설명 |
| :--- | :--- |
| <b>최대. 패싯</b> *정수* | 암석의 최대 면 수(최대 32개).<br><br><i>기본값: 8</i> |
| **Smoothness** *부동* | 바위의 가장자리에 적용된 둥근 호의 반경입니다.<br><br><i>기본값: 0</i> |
| **임의성** *부동* | 면의 방향과 중심까지의 거리를 불안정하게 합니다.<br>결과적으로 값이 클수록 바위가 작아집니다.<br><br><i>기본값: 0</i> |
| **시드** *부동* | <b>임의성</b> 매개 변수의 초기값입니다.<br><br><i>기본값: 0</i> |
| **크기 조절** *부동* | 바위 모양의 전체 비율입니다.<br><b>임의성</b> 후 및 <b>Smoothness</b> 전에 적용되었습니다.<br><br><i>기본값: 0.5</i> |
| **중앙 위치** *부동3* | 암석의 피벗의 세계 공간 위치입니다.<br><br><i>기본값: (0, 0, 0.5)</i> |
| **P** *부동 3* | 세계 우주 위치 <b>오프셋 P</b> 및 <b>회전 P</b> 노드를 사용하여 추가 변형을 적용하려면 이 입력을 사용합니다.<br><i>기본값: 변환되지 않은 월드 공간 위치.</i> |
