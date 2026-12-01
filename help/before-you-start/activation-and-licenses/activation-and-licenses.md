---
helpx_url: "https://helpx.adobe.com/kr/substance-3d-designer/getting-started/activation-and-licenses.html"
breadcrumb-title: ""
description: 모든 기능에 액세스하기 위해 Substance 3D Designer을 활성화하고 라이선스를 관리하는 방법에 대해 알아봅니다.
helpx_creative_field: ""
helpx_description: Designer > Getting started > Activation and licenses
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 활성화 및 라이선스
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 9463bc7f8ff0056e1c1b958251f69a70873b2885
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 0%
---

# 애플리케이션 유형별 활성화 프로세스

활성화 프로세스는 Designer을 구매했거나 액세스할 수 있는 위치에 따라 다릅니다.

| 에디션 | 활성화 프로세스 |
|:-----------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Creative Cloud 데스크탑(CCD) | CCD 앱에서 제품을 설치한 다음 실행합니다. 라이선스에 문제가 있는 경우 다음 페이지로 이동하십시오. [구독 오류로 인해 앱이 실행되지 않음](https://helpx.adobe.com/kr/creative-cloud/apps/troubleshoot/launch-issues/apps-wont-launch-due-to-subscription-error.html) / [계정, 플랜 및 결제 도움말](https://helpx.adobe.com/kr/account/individual.html) |
| 증기 | Steam 라이브러리에서 직접 제품을 실행합니다. |
| Substance(독립 실행형) | 아래에 설명된 활성화 프로세스를 참조하십시오. |

## 활성화 단계 (Substance 에디션)

### 활성화 마법사 사용

Designer을 처음 실행하면 활성화 마법사가 열리고 활성화 프로세스가 안내됩니다.

세 가지 옵션을 사용할 수 있습니다.

* <b>이 제품 평가</b>: 레거시 평가판을 더 이상 사용할 수 없습니다. 대신 각 Substance 3D 응용 프로그램에 대해 [여기](https://www.adobe.com/creativecloud/3d-augmented-reality.html) 또는 Creative Cloud 데스크톱을 사용하여 30일 체험판을 시작할 수 있습니다. 각 체험판은 다른 Substance 3D 애플리케이션과 별개이므로 한 번에 하나씩 또는 모두 시도해 볼 수 있습니다.
* <b>라이선스 파일을 사용하여 활성화</b>: 2022년 9월 30일 이전에 [Substance 3D 웹 사이트](https://store.substance3d.com/user)의 계정 페이지에서 다운로드한 라이선스 파일(<b>\*.key</b>)로 제품을 활성화하십시오.
* <b>내 계정을 사용하여 활성화</b>: 기존 Substance 계정은 더 이상 활성화에 사용할 수 없습니다.

>[!IMPORTANT]
>
> 활성화 마법사와 함께 라이선스 파일을 설치하려면 Designer을 관리자로 실행하고 안티바이러스를 일시적으로 비활성화해야 합니다.

![활성화 마법사](activation-and-licenses.resources/activation-wizard.png "활성화 마법사")

### 수동 활성화

다음 폴더에 license.key 파일을 넣어 Designer을 수동으로 활성화할 수 있습니다.

<table data-preserve-html="true" style="table-layout:auto">
    <tbody>
        <tr>
            <th style="text-align: left;">플랫폼</th>
            <th style="text-align: left;">버전</th>
            <th colspan="2" style="text-align: left;">경로</th>
        </tr>
        <tr>
            <td rowspan="4" style="text-align: left;"><b>Windows</b></td>
            <td rowspan="2" style="text-align: left;"><b>11.2</b> 이상</td>
            <td style="text-align: left;"><code>AppData&#92;Local</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Local&#92;Adobe&#92;Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><code>AppData&#92;Roaming</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Roaming&#92;Adobe&#92;Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>11.1</b> 이하</td>
            <td style="text-align: left;"><code>AppData&#92;Local</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Local&#92;Allegorithmic&#92;Substance Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><code>AppData&#92;Roaming</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Roaming&#92;Allegorithmic&#92;Substance Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>macOS</b></td>
            <td style="text-align: left;"><b>11.2</b> 이상<br/></td>
            <td colspan="2" style="text-align: left;"><code>/Users/&#91;username&#93;/Library/Application Support/Adobe/Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><b>11.1</b> 이하<br/></td>
            <td colspan="2" style="text-align: left;"><code>/Users/&#91;username&#93;/Library/Application Support/Allegorithmic/Substance Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>리눅스</b></td>
            <td style="text-align: left;"><b>11.2</b> 이상</td>
            <td colspan="2" style="text-align: left;"><code>/home/&#91;username&#93;/.local/share/Adobe/Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><b>11.1</b> 이하<br/></td>
            <td colspan="2" style="text-align: left;"><code>/home/&#91;username&#93;/.local/share/Allegorithmic/Substance Designer</code></td>
        </tr>
    </tbody>
</table>

>[!NOTE]
>
> 위에서 언급한 경로의 일부 디렉터리는 기본적으로 숨겨져 있을 수 있습니다. 파일 탐색기에서 경로를 수동으로 입력하거나 숨겨진 파일을 표시하여 확인합니다.

>[!IMPORTANT]
>
> 파일이 `license.key`(으)로 호출되었는지 확인하십시오. 그렇지 않으면 응용 프로그램에서 파일을 찾을 수 없습니다.

### 환경 변수

Designer에서 `license.key` 파일에 대해 확인하는 위치를 [환경 변수](../../pipeline-and-project-con/environment-variables/environment-variables.md)(으)로 재정의할 수 있습니다.
