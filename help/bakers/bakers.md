---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/bakers.html"
breadcrumb-title: ""
description: Substance 3D Designer 베이커를 사용하여 메시 기반 정보를 텍스처 파일로 계산하는 방법을 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Bakers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 베이커
user-guide-description: ""
user-guide-title: ""
source-git-commit: d570940b578528008f7924aa66dc339fb468e76a
workflow-type: tm+mt
source-wordcount: '597'
ht-degree: 0%
---

# 베이커

굽기는 **메시 기반 정보를 텍스처로 전송**&#x200B;하는 동작을 참조합니다. 그런 다음 이러한 정보를 음영 및/또는 Substance 필터로 읽어서 고급 효과 또는 텍스처를 생성합니다.

>[!NOTE]
>
> 굽기에 대해 자세히 알아보려면 [굽기 설명서](https://experienceleague.adobe.com/ko/docs/substance-3d/bakers/home)를 살펴보세요.

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

[탐색기](../interface/the-explorer-window/the-explorer-window.md) 창에서 메시 파일을 통해 베이킹 창에 액세스할 수 있습니다. 메쉬 이름을 마우스 오른쪽 단추로 클릭하고 &quot;**모델 정보 구울**&quot;을(를) 선택하여 구울 창을 엽니다.

</td>
<td width="30.00%" style="border: 0;" valign="top">

3D 장면 리소스의 컨텍스트 메뉴에서 ![&#39;베이크 모드 정보&#39; 옵션](bakers.resources/sd-mesh-right-click.png " 3D 장면 리소스의 컨텍스트 메뉴에서 ") &#39;베이크 모드 정보&#39; 옵션

</td>
</tr>
</table>

![베이킹 창](bakers.resources/sd-window-overview.png "베이킹 창")

## 개요

의 베이킹 창은 아래에 설명된 여러 개의 패널로 분할됩니다.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 분리할 요소

이 패널은 베이킹을 수행하는 데 사용할 저-폴리 메쉬 부분을 제어합니다.

이 창은 낮은 폴리 메시 파일 내부에 있는 형상을 나열합니다. 기본적으로 목록은 파일에 있는 개별 재질을 기반으로 하지만 관련된 경우 하위 메시로 전환할 수 있습니다. 베이킹 과정에서 무시되어야 하는 요소는 선택 해제할 수 있습니다.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-mesh-selection.png)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 출력

이 패널은 구워진 텍스처가 위치할 위치를 제어합니다.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-output.png)

</td>
</tr>
</table>

| *매개 변수* | *설명* |
| --- | --- |
| **메서드** | 구워진 텍스처가 Substance 패키지와 함께 저장되는 방식을 제어합니다.가능한 값:<ul data-preserve-html="true"><li data-preserve-html="true"><strong>임베드됨</strong> : 구워진 텍스처는 특정 이름을 사용하여 Substance 패키지 옆의 하위 폴더에 저장됩니다.</li><li data-preserve-html="true"><strong>연결됨</strong>(기본값) : 구운 텍스처는 정의된 폴더에 저장된 다음 패키지된 Substance에서 참조됩니다.</li></ul> |
| **폴더** | 저장 시 구워진 텍스처의 위치입니다. 세 개의 점 버튼을 클릭하여 파일 대화 상자를 열고 내보내기 폴더를 선택합니다.폴더가 실제로 존재하는지 여부를 나타내는 확인 표시가 오른쪽에 표시됩니다. |
| **이름** | 구운 텍스처의 이름 지정 규칙. 점 세 개 버튼을 클릭하여 드롭다운 메뉴를 열고 다른 자리 표시자(이름, 사용자 정의, 재질, 메시)를 삽입합니다. |
| **샘플** | 파일 이름을 시뮬레이션하여 이름 지정 규칙을 테스트합니다. |
| **메시 관련 폴더에 리소스 배치** | 활성화되면 구워진 텍스처가 메시 파일이라는 이름의 폴더 내에 저장됩니다. |

### HD 메시

이 패널은 하이 폴리 메쉬 목록 및 관련 설정을 제어합니다. 자세한 내용은 [공통 매개 변수](https://experienceleague.adobe.com/ko/docs/substance-3d/bakers/bakers-settings/common-parameters)를 참조하십시오.

![HD 메시](bakers.resources/sd-high.png "HD 메시")

### 기본값

자세한 내용은 [공통 매개 변수](https://experienceleague.adobe.com/ko/docs/substance-3d/bakers/bakers-settings/common-parameters)를 참조하십시오.

![기본값](bakers.resources/sd-default-values.png "기본값")

### 베이커 렌더링 목록 및 설정

**베이커 렌더링 목록**&#x200B;에서 생성할 구워진 텍스처를 선택할 수 있습니다. 기본적으로 목록은 비어 있습니다.

* **새 제빵사 추가:** &quot;제빵사 추가&quot; 단추를 클릭하세요.
* **제빵사 제거:** 목록에서 제빵사를 선택한 다음 &quot;제빵사 삭제&quot; 단추를 클릭합니다.
* **제빵사를 맨 위로 이동:** 목록에서 제빵사를 선택한 다음 &quot;맨 위로 당기기&quot; 단추를 클릭합니다.
* **제빵사 아래로 이동:** 목록에서 제빵사를 선택한 다음 &quot;누름&quot; 단추를 클릭합니다.

상속의 각 제빵사는 기본적으로 기본값을 상속합니다(위 참조). 예를 들어 크기(해상도)는 베이커 행의 셀을 클릭하여 재정의할 수 있습니다. 줄의 다른 설정에서도 마찬가지입니다.

목록에서 베이커를 클릭하면 베이커 매개변수 보기가 특정 매개변수로 업데이트됩니다.

특정 매개 변수에 대한 자세한 내용은 [베이커 설정](https://experienceleague.adobe.com/ko/docs/substance-3d/bakers/bakers-settings/bakers-settings)을 참조하세요.

![베이커 렌더링 목록](bakers.resources/sd-baker-list.png "베이커 렌더링 목록")
