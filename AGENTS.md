---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

이 파일은 AI 에이전트 및 코드 지원을 위한 저장소 지침의 공유 소스입니다.

## Substance 3D Designer 설명서

이 저장소에는 Markdown으로 작성되고 [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en)에 게시된 Substance 3D Designer에 대한 설명서가 포함되어 있습니다. 응용 프로그램 빌드 단계가 없습니다. 작은 Python 제작 유틸리티와 해당 단위 테스트가 콘텐츠와 함께 포함됩니다.

## 저장소 구조

* `help/` — 문서 페이지, 재사용 가능한 포함 내용 및 미디어.
* `help/guide/TOC.md` — 목차. 페이지 항목은 저장소 루트 상대 링크(`/help/...`)를 사용합니다. 항목을 그룹화하면 섹션 앵커가 있는 일반 레이블이 될 수 있습니다. `TOC.md`은(는) 페이지 트리 메타데이터(`user-guide-title`, `breadcrumb-title`, `nudge`)도 전달합니다.
* `help/assets/` - 아이콘 및 템플릿을 포함한 공유 에셋과 레거시 이미지 페이지가 아닌 사용 중인 페이지의 `.resources` 폴더에 새 페이지별 미디어를 넣고 공유 에셋 및 해당 참조를 유지하십시오.
* `help/learning-tutorials/essentials/glossary/glossary.md` — `#a` 및 `#m`과 같은 문자 제목 앵커가 있는 용어집, 알파벳순으로 정리된 용어집입니다.
* `help/_includes/snippets.md` — `{{sample-<slug>}}`에서 참조된 샘플 카탈로그 행을 포함하여 재사용 가능한 스니펫.
* `metadata.md` — 리포지토리 수준 프런트 문제(클라우드/솔루션/제품 ID, `git-repo` 등) `TOC.md`마다 상속됩니다. 리포지토리 전체 메타데이터 변경을 위해서만 이 설정을 편집합니다. 페이지별 메타데이터는 해당 페이지의 자체 앞면에 포함됩니다.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` - 게시 파이프라인 구성(리디렉션, 링크 확인 예외, 린트 규칙 재정의, 파이프라인 옵션).
* `.agents/skills/` — Experience League 마크다운 및 노드 참조 페이지에 대한 리포지토리 로컬 작성 기술입니다.
* `scripts/generate-sample.py` - 샘플 스니펫을 추가하거나 바꾸고, 카탈로그 참조를 삽입하고, 해당 다운로드 및 일러스트레이션을 카탈로그의 리소스 폴더에 복사하는 Python 유틸리티입니다.
* `tests/test_generate_sample.py` — 샘플 생성기에 대한 단위 테스트입니다.
* `fix-image-names.py` — `help/assets` 이미지의 이름을 괄호 접미사(예: `foo(1).png` → `foo_1.png`)로 변경하고 일치하도록 모든 마크다운 참조를 다시 쓰는 일회용 유틸리티입니다. 일반 작업 과정에 포함되지 않습니다. 파일 이름이 다시 나타날 때만 수동으로 실행하십시오.

## 폴더/목차 규칙

목차 레이블에서 경로를 파생시키는 대신 기존 섹션의 폴더 레이아웃을 따릅니다. 일부 기존 디렉터리에는 단축 이름 또는 기록 이름이 사용되며, 일부 페이지는 섹션 폴더 내에 직접 저장됩니다.

* 새 독립 실행형 페이지는 일반적으로 `<page-name>/<page-name>.md`을(를) kebab의 대/소문자 이름과 함께 사용합니다.
* 노드 참조 페이지에서는 아래에 설명된 보다 엄격한 노드별 폴더 규칙을 사용합니다.
* 페이지별 미디어(이미지, GIF, 비디오)는 `<md-file-name>.resources/`의 마크다운 파일 옆에 있습니다.

탐색 가능한 페이지를 추가하거나 이동할 때 `help/guide/TOC.md`과(와) 영향을 받는 내부 링크를 함께 업데이트하십시오. 재사용 가능한 포함은 탐색 페이지가 아닙니다. 기존 게시 페이지의 경로를 변경하는 경우 `redirects.csv`을(를) 확인하십시오.

## 노드 참조 페이지

노드 라이브러리 트리(예: `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`)는 고유한 일관된 레이아웃을 가진 고유한 페이지 유형입니다. 아이콘/설명 HTML 테이블, 뒤에 고정된 `## Inputs` / `## Outputs` / `## Parameters` 테이블(`#inputs`/`#outputs`/`#parameters`) 및 `## Examples` 갤러리가 있습니다. `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`을(를) 모델로 하여 아래의 일반 콘텐츠 페이지 블록이 아닌 **최소** 앞면(`title` + `description`만)을 사용합니다. 포함된 미디어(아이콘, 예제 이미지/GIF)가 상대적으로 참조되는 페이지 옆의 형제 `<node-name>.resources/` 폴더에 있습니다. 전체 작성 템플릿에 `generate-node-documentation` 스킬(있는 경우)을 사용합니다.

## 페이지 앞면 문제

작업에 메타데이터 변경이 필요하지 않은 경우 기존 페이지의 기본 사항을 유지합니다. 새 페이지에는 `title` 및 `description`만 사용할 수 있습니다. 대부분의 일반 콘텐츠 페이지에는 이 레거시 블록이 유지됩니다.

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

`description`을(를) 정확하고 간결하게 유지합니다. SEO/검색 스니펫에 사용됩니다.

## 컨텐트 작성 규칙

* 영어는 진리의 원천이다; 다른 모든 언어는 그것으로부터 번역된다.
* 다른 문서 페이지에 대한 모든 링크는 **상대** 링크여야 하고 외부 리소스에 대한 모든 링크는 **절대** 링크여야 합니다.
* 콘텐츠는 Experience League의 사용자 지정 확장/변경 사항이 있는 GitHub 풍의 마크다운에 기록되며 [여기](https://experienceleague.adobe.com/ko/docs/contributor/contributor-guide/writing-essentials/markdown)에 문서화되어 있습니다. `help/`에서 페이지를 편집하기 전에 `.agents/skills/write-experience-league-markdown/SKILL.md`을(를) 읽습니다. 노드 참조 변경 내용은 `.agents/skills/generate-node-documentation/SKILL.md`을(를) 읽습니다.
* 제출된 모든 변경 사항은 CI에서 자동화된 린트 검사 및 링크 유효성 검사를 거칩니다(아래 참조). 규칙이 적용되거나 링크가 수정되어야 한다고 가정하기 전에 `markdownlint_custom.json` 및 `linkcheckexclude.json`을(를) 확인하십시오.

## 검증 / CI

* `.github/workflows/validate-articles.yml`은(는) `main`을(를) 대상으로 하는 PR에서 실행되며, `main`에 푸시하고, 수동 디스패치 및 `retest`이(가) 포함된 PR 댓글을 사용하며, 공유 `Adobe-Enterprise-Docs/workflows` 재사용 가능한 워크플로를 호출하여 마크다운을 린트하고 링크를 확인합니다. 이 문서에는 게시 유효성 검사에 해당하는 로컬 스크립트가 없습니다. CI는 이러한 검사에 대한 진실의 소스입니다.
* 샘플 생성기를 변경하려면 저장소 루트에서 `python3 -m unittest discover -s tests -p 'test_generate_sample.py'`을(를) 실행하십시오. 제네레이터와 테스트에는 PyYAML(`import yaml`)이 필요합니다. 종속성 매니페스트가 없습니다. 이러한 테스트는 문서 유효성 검사 작업 과정과 별개입니다.
* `.github/workflows/mirror.yml`은(는) 푸시 시 공용 리포지토리에 `main`을(를) 미러링합니다. 콘텐츠 변경 내용이 수정될 필요가 없는 인프라입니다.
* `markdownlint_custom.json`은(는) 공유 `markdownlint.json` 규칙 집합을 확장하고 Experience League의 사용자 지정 마크다운 확장(예: 인라인 HTML, 비표준 강조)과 충돌하는 여러 규칙(MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040)을 사용하지 않도록 설정합니다. 이러한 사용 안 함 규칙을 충족하기 위해 콘텐츠를 &quot;수정&quot;하지 마십시오.
* `linkcheckexclude.json`은(는) 링크 확인기가 건너뛰어야 하는 링크 패턴(현재 `example.com`/`example-end.com`)을 화이트리스트에 나열합니다.

## 작업 규칙

* 릴리스 노트 중심의 설명서입니다. 릴리스 노트는 `help/release-notes/` 아래에 있으며, 버전당 하나의 폴더(예: `version-16-0`)와 `all-changes` 및 `old-versions`개의 집계 페이지를 포함합니다. 새 릴리스를 추가할 때 기존 버전 폴더를 템플릿으로 따르십시오.
* 유틸리티를 사용하여 샘플을 추가하려면 `python3 scripts/generate-sample.py <sample.yml>`을(를) 실행하십시오. YAML에는 비어 있지 않은 문자열 필드 `Title`, `File`(`.sbs` 또는 `.zip`), `Description`, `Illustration`(`.png`, `.jpg` 또는 `.jpeg`) 및 `Minimum version`(`<int>.<int>.<int>`)이(가) 필요합니다. 에셋 경로는 YAML 파일을 기준으로 확인됩니다. 이 유틸리티는 기존 샘플 또는 에셋을 교체하기 전에 메시지를 표시합니다.
* `help/_includes/snippets.md`의 샘플 정의, `help/learning-tutorials/all-samples/all-samples.md`의 참조 및 `all-samples.resources/` 디렉터리의 에셋을 동기화합니다. `<!-- sample-item -->` 삽입 마커를 유지합니다.
