---
title: 버전 16.1
description: Substance 3D Designer 버전 16.1의 릴리스 노트를 검토하여 새로운 기능, 개선 사항 및 버그 수정에 대해 알아보십시오.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# 버전 16.1

이 16.1 버전에서는 가독성을 높이기 위한 새로운 그래프 디자인, 호환되는 모든 파이프라인에서 재질을 사용하기 위한 기본 MaterialX 내보내기, 그래프에서 직접 벡터 아트워크를 재사용하기 위한 Illustrator 파일 가져오기를 제공합니다. 또한 비트맵에 대한 새로운 크기 조정 옵션이 도입되었습니다.

*출시일: 2026년 12월 8일*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Substance 3D Designer 버전 16.1 배너" style="margin-top: 32px; margin-bottom: 32px">


## 새로운 그래프 디자인

그래프는 모든 Designer 워크플로우의 핵심이며 방금 새로운 모양을 얻었습니다!

큰 그래프를 탐색하는 데 익숙하든 Designer을 시작하든 관계없이 노드, 커넥터 및 색상이 **쉽게 읽을 수 있도록** 다시 디자인되었습니다. 건축자재는 이렇게 좋은 느낌을 받은 적이 없었다.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Designer 16.0 및 16.1의 그래프 디자인" />

### 현대화된 느낌

* **노드**&#x200B;에는 이제 둥근 모서리, 더 얇은 테두리 및 더 선명한 제목이 있습니다.
* 축소, 그룹화 및 &#39;입력 추가&#39; 커넥터를 포함하여 **커넥터**&#x200B;가 다시 디자인되었습니다.
* **선택 및 마우스 오버 상태**&#x200B;가 다시 작업되어 상호 작용하는 내용을 항상 알 수 있습니다.
* **사용 안 함, 고정 및 비어 있는 노드**&#x200B;는 한눈에 식별할 수 있는 전용 모양을 가지고 있습니다.
* **새로 고친 색상 팔레트**&#x200B;를 사용하면 노드 유형을 빠르게 구분할 수 있으며 항목 상태 색상은 축소해도 완전히 표시됩니다.

새로운 설계는 모든 그래프 유형(Substance 그래프, 함수 그래프 및 FX-맵 그래프)에 적용됩니다.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Substance 그래프의 새로운 디자인" /><br><i>Substance 그래프</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="함수 그래프의 새로운 디자인" /><br><i>함수 그래프</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="FX-Map 그래프의 새로운 디자인" /><br><i>FX-맵 그래프</i>
        </td>
    </tr>
</table>

### 더 매끄러운 인터랙션

검색도 다시 적용되었습니다. [검색 막대](../../interface/the-graph-view/node-finder/node-finder.md)가 이제 그래프의 오른쪽 위 모서리에 있는 **항상 가까이에**&#x200B;이고 유사 항목 검색은 더 관련성이 높은 결과를 반환합니다.
또한 삶의 질이 약간 향상되어 일상적인 그래프 편집 속도가 더 빨라집니다.

* 바로 가기로 추가된 노드는 이제 **커서 위치**&#x200B;에 만들어집니다.
* 항목은 마우스를 위로 가져가면 강조 표시되고, 마우스 오버 노드는 겹치는 노드 위에 표시됩니다.
* `F` 키를 사용하여 프레임을 구성하면 선택한 연결이 무시되고 선택한 노드에 집중됩니다.
* **임의의 색상**&#x200B;으로 새 프레임을 만들 수 있습니다.
* 선택 상자를 그릴 때 `Alt`을(를) 길게 누르면 프레임이 선택 항목에서 제외됩니다.
* 이제 FX-Map 그래프에서 **커넥터 이름 표시** 옵션을 사용할 수 있습니다.


## MaterialX 내보내기

[MaterialX](https://materialx.org/)은(는) 풍부한 자료 및 외관 개발 콘텐츠를 표현하기 위한 개방형 표준으로, DCC, 게임 엔진 및 렌더러 전반에서 광범위하게 지원되며 USD을 통해 휴대할 수 있습니다.

Designer 16.0[&#128279;](../version-16-0/version-16-0.md#openpbr-support)에 도입된 OpenPBR 지원에 따라 이제 **Substance 그래프를 MaterialX 재질로 내보내기**&#x200B;할 수 있습니다. Designer에서 재질을 만든 다음 몇 번의 클릭만으로 MaterialX 파이프라인으로 가져올 수 있습니다.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Designer에서 MaterialX로 내보내고 다른 애플리케이션에서 렌더링한 재질" />

### 그래프를 MaterialX로 내보내기

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>탐색기에서 Substance 그래프를 마우스 오른쪽 단추로 클릭하고 <b>MaterialX로 내보내기</b>를 선택하거나 '출력 내보내기' 창에서 새 <a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX 탭</a>을 엽니다.</p>
            <p>Designer은 그래프의 모든 텍스처와 함께 <code>.mtlx</code> 파일을 생성합니다.</p>
            <ul>
                <li>텍스처 맵에 대한 <b>전용 폴더</b>를 선택합니다.</li>
                <li>내보낸 자료가 유효하도록 그래프의 <b>재질 모델</b>에 대해 출력이 확인되었습니다.</li>
                <li><b>변위</b>이(가) 지원됩니다.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="탐색기 컨텍스트 메뉴에서 MaterialX로 내보내기" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>새 탭을 위한 공간을 확보하기 위해 출력 내보내기 창의 기존 탭의 이름이 변경되었습니다. **그래프에서**&#x200B;는 이제 **텍스처**&#x200B;이고, **일괄 처리**&#x200B;는 이제 **일괄 처리 텍스처**&#x200B;입니다.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Designer에서 MaterialX로 내보내고 다른 애플리케이션에서 렌더링한 재질" />
<i>Designer에서 렌더링한 OpenPBR 재질을 .matx 파일로 내보낸 다음 Autodesk Maya에서 Arnold와 함께 렌더링했습니다.</i>


## Illustrator 파일 가져오기

벡터 아트워크를 Designer으로 바로 가져올 수 있습니다. 이제 Adobe Illustrator 파일(`.ai`)을 [Photoshop 문서](../../resources/psd-resource/psd-resource.md)와 같이 [비트맵 리소스로 사용](../../resources/ai-artboard-resource/ai-artboard-resource.md)할 수 있습니다.

로고, 데칼, 레이블, 패턴... Illustrator에서 디자인을 유지하고 아트워크를 끝없는 재질 베리에이션의 시작점으로 다시 사용하십시오.

### Illustrator 파일 연결

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>탐색기에서 <b>링크 &gt; Illustrator 파일</b>을 통해 <code>.ai</code> 파일을 <a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">연결</a>하거나 탐색기 또는 그래프에 파일을 끌어서 놓습니다.</p>
            <p>파일에 여러 아트보드가 포함되어 있는 경우 <b>이미지 선택</b> 대화 상자에서 필요한 아트보드를 선택할 수 있습니다. 각 아트보드는 자체 리소스가 되며 탐색기에서 <code>.ai</code> 파일 아래에 중첩되고 이제 Photoshop 문서의 레이어와 동일한 방식으로 표시됩니다.</p>
            <p><a href="../../interface/preferences-window/project-settings/project-settings.md"> 프로젝트 설정</a>의 '라이브러리' 섹션에 있는 <b>Photoshop 문서에서 레이어 표시</b> 옵션은 이제 Illustrator 아트보드에도 적용됩니다.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="탐색기의 Illustrator 아트보드" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Illustrator 파일의 아트보드가 나열된 이미지 선택 대화 상자" />

### 그래프에서 아트보드 사용

아트보드는 아트보드의 **기본 해상도**&#x200B;로 만든 비트맵 노드에서 래스터화되고 **노드 형식**&#x200B;을 사용하여 렌더링합니다. 새로운 [비트맵 크기 조정 옵션](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters)과 함께 아트워크는 원하는 방식으로 배치됩니다.

`.ai` 파일이 연결되면 Illustrator에 저장된 변경 내용이 Designer에서 **자동으로 다시 로드되므로** 다시 가져오지 않고도 아트워크를 반복할 수 있습니다. Photoshop 문서 레이어도 마찬가지입니다.

>[!NOTE]
>
>Illustrator 파일 가져오기는 Windows 및 macOS에서만 사용할 수 있습니다.


## 비트맵 크기 조정 옵션

비트맵이 그래프의 크기와 일치하는 경우는 거의 없습니다. 이제 [비트맵](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) 노드를 사용하면 비트맵을 출력에 맞추는 방식을 완전히 제어할 수 있으므로 로고, 데칼 및 기타 정사각형이 아닌 이미지의 비율을 그대로 유지할 수 있습니다.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="비트맵 노드: 크기 조정 모드" /><br><i>늘리다</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="비트맵 노드: 종횡비 크기 조정 모드 유지" /><br><i>종횡비 유지</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="비트맵 노드: 크기 조정 모드 없음" /><br><i>크기 조정 안 함</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>비트맵 노드에서 새 매개 변수를 사용할 수 있습니다.</p>
            <ul>
                <li><b>크기 조정 모드</b>는 비트맵의 크기를 출력 내에서 조정하는 방법을 제어합니다. <i>크기 조정 모드</i> 출력 비율이 이전 비헤이비어 및 기본 값으로 채워집니다. <i>종횡비 유지</i> 비트맵의 비율을 유지하면서 크기에 맞게 크기를 조정합니다. <i>크기 조정 안 함</i> 비트맵의 크기를 원래 크기로 유지합니다.</li>
                <li><b>맞춤</b>은 비트맵이 채워지지 않을 때 출력의 <i>중앙</i> 또는 <i>왼쪽 상단</i> 모서리에 비트맵을 배치합니다.</li>
                <li><b>패딩 색상</b>이 비트맵 주위의 빈 공간을 채웁니다.</li>
            </ul>
            <p><b>크기 조정 메서드</b> 매개 변수는 여전히 <i>매끄럽게</i> 및 <i>가장 가까운</i> 필터링 중에서 선택할 수 있으며 크기 조정이 수행되지 않으면 비활성화됩니다.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="직물" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Photoshop 레이어 및 Illustrator 아트보드에서 만든 비트맵 노드는 다른 비트맵과 마찬가지로 이제 레이어 또는 아트보드의 기본 해상도와 일치하는 두 가지 해상도의 기능을 사용합니다.


## 기타 변경 사항

### 벡터 그래픽 편집

SVG 리소스의 [벡터 편집 도구](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)가 향상된 모양 및 패스 생성기, 새로운 구성 펜 동작, 조정된 모양 및 패스 수정자, 모양의 종횡비를 잠글 수 있는 완전한 지원을 통해 향상되었습니다.

### 그래프 아이콘

이제 그래프 아이콘이 보다 정확한 미리 보기를 위해 새로운 사내 [3D 렌더러](../../interface/3d-view/3d-renderers/3d-renderers.md)에서 생성되었으며 [속성]에서 아이콘을 마우스로 가리키면 더 큰 미리 보기가 표시됩니다.


## 릴리스 정보

### 16.1.0

*(2026년 12월 8일 릴리스)*

### 추가됨

* [3D 보기] 카메라를 이동할 때 장면을 마우스 커서 아래에 둡니다
* [3D 보기] ASM 대신 OpenPBR 재질로 장면 파일 불러오기
* [3D 보기] &#39;GPU 패스트레이서&#39;의 이름을 &#39;GPU 경로 추적기&#39;로 바꿉니다.
* [비트맵] 비트맵 노드에 크기 조정 옵션 추가(크기 조정 모드, 맞춤, 패딩 색상)
* [비트맵] 비트맵 노드 매개 변수 설명 업데이트
* [엔진] 버전 9.7.0으로 업데이트
* [내보내기] Substance 그래프를 MaterialX로 내보내기
* [내보내기] 색상 공간 콤보 상자 숨기기
* [내보내기] &#39;Batch&#39; 탭의 이름을 &#39;Batch 텍스처&#39;으로 바꿉니다.
* [내보내기] &#39;그래프&#39;에서 &#39;텍스처&#39; 탭으로 이름을 바꿉니다.
* [그래프] 그래프의 모양 및 상호 작용 현대화
* [그래프] Substance 그래프 룩 업데이트
* [Graph] 함수 그래프 모양 업데이트
* [그래프] FX-Map 그래프 룩 업데이트
* [그래프] 단축키를 사용할 때 커서 위치에 노드를 추가합니다
* [그래프] 프레임 생성 시 임의의 색상(색조) 사용 허용
* [그래프] 축소하면 전체 항목 상태 색상이 표시됩니다.
* [그래프] 다른 노드 위에 마우스 오버 노드를 표시합니다.
* [그래프] Alt 키를 누를 때 선택 상자에 프레임을 포함하지 않음
* [그래프] 마우스를 위로 가져가면 항목 강조
* [그래프] &#39;F&#39; 키를 사용하여 오브젝트 프레임을 지정할 때 선택한 연결을 무시합니다.
* [그래프] 검색 막대는 항상 오른쪽 상단에 표시됩니다.
* [그래프] FX-Map 그래프에 대해 &#39;커넥터 이름 표시&#39; 그래프 정보 옵션을 활성화합니다.
* [가져오기] Illustrator .ai 파일을 가져와 비트맵 노드에서 아트보드를 래스터화합니다
* [가져오기] Illustrator 아트보드를 렌더링할 때 노드 형식을 사용합니다.
* [가져오기] UI에서 연결된 비트맵 리소스를 일관되게 만듭니다.
* [가져오기] &#39;Photoshop 문서에서 레이어 표시&#39; 설정을 Illustrator 아트보드로 확장합니다
* [가져오기] 부모/자식 리소스(Photoshop 레이어, Illustrator 아트보드)의 탐색기 레이아웃 개선
* [가져오기] 소스 파일이 변경되면 Illustrator 아트보드 및 Photoshop 레이어 리소스를 자동으로 다시 로드합니다
* [Parameters] 열거형 매개 변수에 대해 side-by-side 단추를 허용합니다.
* [Player] Illustrator 리소스 지원
* [속성] 더 큰 미리 보기를 위한 도구 설명을 그래프 아이콘에 추가
* [속성] 새로운 3D 보기 렌더러를 사용하여 그래프 아이콘을 생성합니다
* [Properties] &#39;NormalXYZ&#39; 색상 공간 특성의 이름을 &#39;DirectX/OpenGL&#39;로 바꿉니다.
* [검색] 검색 도구를 항상 그래프에 표시합니다.
* [SVG] 변형 기즈모에 대한 커서 피드백
* [SVG] 향상된 경로 생성기
* [SVG] 향상된 모양 생성기
* [SVG] 모양의 종횡비 잠금 기능 지원
* [서드파티] Qt 6.8.9로 업데이트
* [USD 내보내기] 텍스처의 원점을 사용하여 일반 이름 대신 내보낸 텍스처의 이름을 지정합니다

### 수정 사항

* [2D 보기] &#39;확대/축소 유지&#39; 옵션이 제대로 복원되지 않음
* [2D 보기] 사용할 수 없는 비트맵 세트의 UDIM을 전환할 때 충돌 발생
* [3D 보기] 0과 1의 &#39;레벨 미세 조정&#39; 값을 사용하면 동일한 결과가 나옵니다.
* [3D 보기] Designer을 닫을 때 충돌
* [3D 보기] 내보낸 GLB/GLTF 장면이 끊김
* [3D 보기] &#39;현재 장면에서 3D 리소스 만들기&#39;에서 만든 리소스가 &#39;&lt;pkg>/Resources&#39;에 배치되지 않음
* [3D 보기] 특정 경우에 초기화하는 동안 메모리 쓰레기가 포함된 뷰포트가 그려집니다.
* [접근성] 출력 내보내기 대화 상자에 상태 메시지가 자동으로 공지되지 않음(Windows만 해당)
* [액세스 가능성] &#39;패턴&#39; 옆의 메뉴 버튼에 출력 내보내기 대화 상자에 레이블이 없습니다(Windows만 해당).
* [Content] 높이 돌출: &#39;Normal format&#39; 매개 변수의 편집기 유형이 잘못되었습니다.
* [충돌] Python 기본 제공 모듈을 가져오는 동안 시작 충돌(Windows만 해당)
* [엔진] 혼합 노드: 편집된 자르기 영역이 있는 GPU 엔진에서 HDR 마스크가 클램핑됨
* [Explorer] &#39;새 &lt;리소스>&#39;는 클릭한 폴더와 관계없이 &#39;리소스&#39;에 리소스를 만듭니다.
* [내보내기] &#39;출력 내보내기&#39; 대화 상자를 열면 &#39;로드 실패&#39; 메시지가 표시됨
* [그래프] 크기 조정 메서드가 &#39;Nearest&#39;인 경우 두 개의 리소스가 있는 비트맵 노드에서 잘못된 결과
* [Graph] 이름을 바꾸지 않으면 고스트 인스턴스에서 경로 업데이트 대화 상자가 트리거될 수 있습니다
* [I/O] &#39;이미지 선택&#39; 대화 상자에 .webp 및 .surface 파일에 대한 축소판이 없습니다.
* [가져오기] 축소판이 &#39;이미지 선택&#39; 대화 상자의 가운데에 있지 않음(macOS만 해당)
* [라이브러리] 그래프 축소판을 계산할 때 임의 충돌
* [PSD] .psd로 가져올 수 없는 .PSD 확장명(대문자) 파일
* [리소스] 패키지를 리소스로 연결하면 해당 콘텐츠도 연결됩니다
* [검색] 퍼지 검색 문제 해결
* [SVG] 모양 및 패스 그리기 미리 보기에서 현재 채우기 및 선 색상이 무시됩니다
* [UI] &#39;플러그인 관리자&#39; 대화 상자에 제목 표시줄이 없으므로 이동할 수 없음(macOS만 해당)
* [UI] 컨텍스트에서 편집할 때 곡선 키가 멈춥니다
