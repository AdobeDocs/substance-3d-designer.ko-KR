---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# 도도


## 일반

### 도구

* [ 디렉터리 페이지에 대한 ]개 템플릿 + 현재 계층 구조를 기반으로 페이지를 업데이트하는 스크립트
* [ ] 기존 노드 페이지를 제공된 템플릿으로 업데이트

### 추가

* [ ] 그래프 범례
* [ ] 자습서 링크(반복 중, ...)
* [ ] 바로 가기: macOS에 대한 터치패드 바로 가기 추가
* [ AdobeDocs의 Python API 설명서에 대한 ] 진입점
* [ &#39;설명서 팝업&#39; 페이지의 ]개 예
* [ ] 기술 문제 > 응용 프로그램이 시작되지 않음: Windows에서 VC Redist 수동 설치
* [ ] 용어집:
  * [ ] HDR
  * [ ] 금속/금속
  * [ ] HDR
  * [ ] Specular
  * [ ] 높이 맵
  * [ ] 불투명도
  * [ ] Frustum
  * [ ] 탄젠트 공간
  * [ ] 초기값/임의값
  * [ ] FX-Map
  * [ ] 픽셀 프로세서
  * [ ] 사전 설정
  * [ ] 래스터화
* [ ] 관리할 AGENTS.md 및 스킬 업데이트:
  * [ ]개 이미지: 가운데 배치, 확대/축소
  * [ ] 표: 자동/고정 레이아웃, 텍스트 정렬
* [ ] DESIGNER-12465: 높이 맵이 없거나 균일할 때 `Refine level` 매개 변수가 비활성 상태입니다.
* [ ] DESIGNER-12652: 사용자가 OpenGL 렌더러에 대한 성능 문제 해결 안내서를 참조하도록 지정
* [ ] DESIGNER-11866: 톤 매핑 함수
* [ ] DESIGNER-10655: 픽셀 프로세서 및 FX-Maps에 대한 샘플 프로젝트에 예제 + 참조를 추가합니다.

### 변경 사항

* [ ] [스플라인을 사용한 작업](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md)을 다시 구성하여 스플라인의 우선 순위를 지정합니다.
* [ ] `values-in-compositing-graphs` 페이지를 업데이트하여 새 상수 값 노드를 계상하고 노란색 윤곽선 언급 제거
* [X] [inheritance-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)에서 노드 커넥터 시각적 개체 업데이트
* [ ] [navigation-page.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) 및 [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) 핀 모두에서 내비게이션 핀 gif를 반복할지 또는 그 중 하나에만 표시할지 결정합니다.
  * [ ] 작업이 완료되면 핀 페이지에서 [이전 gif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif)를 제거합니다.
* [ ] [3d-scene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) 페이지 업데이트(오래된 gif, 메시, 장면의 UDIM 상태에서 사용되지 않는 정보)
* [ ] &#39;P&#39; 입력&#39; 섹션에서 [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) 페이지를 업데이트하십시오. GIF이 변경되었으며 그에 따라 설명을 업데이트해야 합니다.
* [ ] 노드 참조 페이지의 [새로 고침] 패널 시각적 개체(노드가 아님)에서 이 시각적 개체는 기계적으로 사용되지 않지만 매우 오래된 것처럼 보입니다(특히 [그레이디언트] 및 [레벨] 등).

### 수정 사항

* [ ] [overview.md](help/getting-started/overview/overview.md)에서 아이콘의 크기 수정
* [ ] `BnW spots 2` 페이지에서 끊어진 이미지 수정
* [ ] 노드 페이지의 첫 번째 예제 이미지에 대한 링크를 수정합니다(예: 새 소음)
* [X] [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)의 끝에 빈 열이 있어야 하는지 확인합니다.

### 인스펙트

* [ ] 이전/이후 구성 요소


## 버전 16.1

### 그래프 재디자인

* [X] 합성 그래프
  * [X] 원자 노드
  * [ ] 관련 페이지
* [ ] 함수 그래프:
  * [ ] Atomic nodes
  * [ ] 범주 색상
* [ ] FX-Maps
* [X] 그래프 보기 시각적 개체
* [X] 그래프 항목
* [X] 노드 찾기 도구

### 학습 허브(`learning` 분기)

- [X] SBS 파일 다운로드가 차단되는 내용을 이해합니다([여기](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379)에 질문).
- [X] 공용 페이지가 아니거나 ToC에 포함되지 않고 페이지를 실시간 테스트하는 방법을 이해합니다.
  - Page: `hold: true`을(를) 첫 번째 내용에 추가
  - ToC: ToC 항목에 `{hide-from-toc}` 태그 추가
- [X] 샘플 목록에 대한 필터링 옵션 탐색: 마이크로사이트 ([예](https://experienceleague.adobe.com/ko/tools/campaign-error-codes))
  - 인앱 라이브러리가 있는지 평가
- [ ] 빌드 샘플 항목 자동화
  - [ ] 파일에서 메타데이터 수집(JSON, YAML, ...) —> SBS 정보 사용(있는 경우 그래프 속성 + 메타데이터 사용)
  - [ ] SBS 버전에서 최소 버전 채우기
    - [ ] Designer 버전별 SBS 버전에 대한 참조 설정 및 쿼리
  - [X] 인라인 축소판(확대하려면 클릭)
  - [X] `Beginner-friendly` 마커
- [ ] 샘플 작성자에게 SBS 유효성 검사 도구 제공
- [X] 3D 에셋(활성 구독 포함)에서 다운로드 가능한 SBS 파일에 대해 언급합니다.

#### 추가

* [X] 랜딩 페이지

용어집 마이크로사이트?

### `.ai`개 파일 가져오기

* [X] `.ai` 리소스 페이지 추가
* [X] `.psd` 리소스 페이지 추가
* [X] 업데이트 `bitmap-resource` 페이지
* [X] 업데이트 `vector-graphics` 페이지
* [X] 업데이트 `resources` 페이지

### MaterialX 내보내기

* [X] `export-materialx` 페이지 추가
* [X] 업데이트 `exporting-bitmaps` 페이지
* [X] 업데이트 `glossary` 페이지
* [X] 색상 공간 처리에 대한 자세한 정보

### 기타

* [X] 새 매개 변수를 포함하도록 `bitmap` atomic node 페이지 업데이트
* [X] 선택 윤곽 선택에서 프레임을 무시하도록 `frame` 페이지를 새 한정자로 업데이트합니다.
* [X] `version-16-1` 페이지에서 새 콘텐츠에 대한 링크 추가
* 무작위 프레임 색상 환경 설정의 [X] 새 옵션
* [ ] 새 상호 작용 시각화를 사용하여 `vector-editing-tools` 페이지 시각 효과 업데이트
* [X] &#39;GPU 패스트레이서&#39;의 이름을 &#39;GPU 경로 추적기&#39;로 바꾸기
