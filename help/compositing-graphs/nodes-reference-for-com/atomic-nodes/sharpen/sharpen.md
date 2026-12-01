---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/sharpen.html"
breadcrumb-title: ""
description: 선명 효과 노드를 사용하면 텍스처 세부 사항과 가장자리를 개선하여 뚜렷하고 정의된 표면 세부 사항을 만들 수 있습니다.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Sharpen
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 선명하게 하기
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '143'
ht-degree: 4%
---

# 선명하게 하기

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: Sharpen](../atomic-nodes.resources/comp_sharpen.png "Atomic node: Sharpen"){width="200px"}

<b>내부:</b> 원자 노드

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## 설명

선명 효과 노드는 입력에 대해 선명 효과 작업을 수행합니다. 이미지에 선명한 느낌을 마지막으로 적용하기 위한 유용한 노드입니다.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="sharpen.resources/sharpen-tooltip.gif" alt="선명 효과 도구 설명" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

명칭은 다르지만 수학적으로는 Photoshop의 언샵 마스크와 매우 유사하다. 이것은 기초색 지도와 같은 것에는 효과적이지만, 노멀 맵과 금속 지도와 같은 지도에서는 피해야 한다.

## 입력

<b>입력</b> *색상/회색 음영*(기본)\
선명하게 해야 하는 이미지입니다.

## 매개변수

<b>강도</b> *부동*\
선명하게 하기 효과의 강도를 설정합니다.

<b>펀치스루 Alpha</b> *부울*(색상 이미지가 <b>입력</b>에 연결된 경우 사용 가능)\
이미지의 알파 채널을 선명하게 할지, 아니면 그대로 유지할지 결정합니다.

## 예

![선명 효과 노드 - 예 1](sharpen.resources/sharpen-ex.png "선명 효과 노드 - 예 1")
