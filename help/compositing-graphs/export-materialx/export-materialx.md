---
title: MaterialX로 내보내기
description: Designer > 합성 그래프 Substance > MaterialX로 내보내기
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---

# MaterialX로 내보내기


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer에서는 Substance 그래프의 출력을 MaterialX 파일로 내보낼 수 있습니다.

MaterialX는 3D 렌더러에서 음영으로 사용할 수 있는 교환 가능한 휴대용 형식으로 된 표면 또는 볼륨의 모양을 설명하기 위한 표준입니다.\
모양은 확장할 수 있는 표준 노드 라이브러리가 있는 그래프로 정의됩니다.

[XML](../../learning-tutorials/essentials/glossary/glossary.md#x) 형식을 사용하며 Autodesk Maya, Pixar RenderMan 및 NVIDIA Omniverse를 포함한 많은 응용 프로그램과 렌더러에서 지원됩니다.

자세히 알아보기: [공식 웹 사이트](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![MaterialX 로고](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## MaterialX로 내보내는 방법

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

MaterialX로 내보내기는 [출력 내보내기](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog) 대화 상자에서 수행됩니다.\
`MaterialX` 탭은 탐색기의 전용 동작을 통해 직접 액세스할 수 있습니다.

선택한 그래프 출력이 다음 요구 사항 중 *모두*&#x200B;를 충족하는 경우 내보낸 MaterialX 파일에 포함됩니다.

1. 출력이 활성화됩니다
2. 출력은 그래프의 노드에 연결됩니다
3. 출력에는 대상 재료 정의에 포함된 하나 이상의 정의된 사용량이 있습니다
4. 출력은 대상 재료 정의의 사용법에 의해 지원되는 유형 값을 제공합니다

이러한 요구 사항을 충족하지 않는 사용 가능한 출력에 대해 경고가 발생합니다. 문제에 대해 자세히 알아보려면 경고에 마우스를 가져다 댑니다.

요구사항 3과 4에 대해서는 다음 절에서 보다 자세히 설명하고 있다.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="탐색기의 MaterialX 내보내기 옵션" />

</td>
</tr>
</table>

### 내보내기 대화 상자

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

**출력 내보내기** 대화 상자의 `MaterialX` 탭에서는 선택한 그래프 출력을 MaterialX 파일로 내보내도록 설정할 수 있습니다.

내보내기 옵션은 다음과 같습니다.

`Outputs` 섹션에는 그래프 출력이 해당 그룹 아래에 중첩되어 나열됩니다.\
각 출력은 해당 식별자로 나열되며, 위에 나열된 요구 사항을 충족하지 않는 출력 옆에는 경고 아이콘이 표시됩니다. 아이콘을 마우스로 가리켜 문제에 대해 자세히 알아봅니다.

선택한 출력이 없거나 요구 사항에 맞는 출력이 없으면 `Export MaterialX` 단추가 비활성화됩니다.

`Textures` 및 `Batch textures` 탭과 마찬가지로 설정은 그래프를 호스팅하는 SBS 파일에 저장되므로 내보내기 옵션은 세션과 시스템에서 유지됩니다.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="MaterialX 내보내기 대화 상자" />

</td>
</tr>
</table>

| 옵션 | 설명 |
|:--|:--|
| **MaterialX 파일** | 내보낼 MaterialX 파일의 경로<br><br>필드가 수동으로 편집될 수 있으며 경로가 잘못되어 `Export MaterialX` 단추를 사용하지 않으면 오류가 발생합니다.<br>확장명 `.mtlx`이(가) 파일 이름에 자동으로 추가됩니다. |
| **지도 폴더** | 텍스처 맵을 내보낼 폴더의 이름입니다.<br>비어 있으면 기본적으로 MaterialX 파일의 이름을 따서 지정됩니다.<br><br>이 경로는 *상대*&#x200B;이며 다음 연산자를 지원합니다.<br>`/` 폴더 계층 구조에서 내려가고,<br>`../` 폴더 계층 구조에서 올라가고,<br>`.` 현재 위치를 지정합니다.<br><br>지정한 위치가 현재 없으면 자동으로 만들어집니다.<br>잘못된 경로에서 오류가 발생하여 `Export MaterialX` 단추를 사용하지 않도록 설정합니다. |
| **형식** | 내보낸 텍스처 맵의 파일 형식입니다. 텍스처에 필요한 전체 자릿수를 지원하는 형식을 선택해야 합니다. |
| **패턴** | 내보낸 텍스처 맵의 이름을 지정하는 데 사용되는 패턴입니다.<br><br>필드의 화살표 단추를 클릭하면 매크로를 사용할 수 있습니다.<br><br>기본적으로 설정된 `{usages}` 매크로는 밑줄 `_`로 구분된 모든 출력 사용을 추가합니다.<br><br>아래 **패턴** 필드는 확장명이 없는 내보낸 텍스처 이름의 미리 보기를 제공합니다. 파일 이름 미리 보기를 표시할 출력을 선택합니다. |

## 대상 재료 정의 준수

대상 렌더러와의 호환성을 보장하기 위해 내보낸 MaterialX 파일은 지정된 재질 정의를 준수하는 재질 속성을 정의해야 합니다.

각 출력에 대해 다음을 확인하여 강제 적용됩니다.

>[!INFO]
>
>현재 Designer *전용*&#x200B;은(는) MaterialX 내보내기의 재질 정의로 [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o)을(를) 지원합니다.

### 용도

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[출력 노드](../nodes-reference-for-com/atomic-nodes/output/output.md)에는 출력을 연결해야 하는 재질 속성을 정의하는 `Usages` 특성이 있습니다.

OpenPBR의 경우 이러한 속성의 사용 식별자가 [여기](../../interface/3d-view/material-properties/material-properties.md#openpbr)에 나열됩니다.

예를 들어, OpenPBR 재질의 &#39;Specular 거칠음 비등방성&#39; 속성에 출력을 연결하려면 `specularRoughnessAnisotropy` 사용이 있어야 합니다.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="MaterialX 내보내기 대화 상자의 출력 사용" />

</td>
</tr>
</table>

출력에 지원되는 *multiple* 사용이 있는 경우 해당 값 형식이 호환되면 내보낸 MaterialX 파일의 해당 속성에 모두 연결됩니다. (아래 참조)\
출력에 지원되는 사용이 *없음*&#x200B;인 경우 내보낸 MaterialX 파일에는 출력이 완전히 표시되지 않습니다.

여러 출력에서 *동일하게* 사용되는 경우 *먼저* 출력만 내보낸 MaterialX 파일의 해당 속성에 연결됩니다.\
출력 순서는 [그래프 속성](../graph-parameters/graph-parameters.md#outputs)에 정의되어 있습니다.

### 값 유형

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

출력 값은 연결된 노드에 의해 정의됩니다.

이 값의 형식은 출력이 연결된 재질 속성의 형식과 *호환*&#x200B;되어야 합니다.\
OpenPBR의 경우 이러한 유형은 [여기](../../interface/3d-view/material-properties/material-properties.md#openpbr)에 나열됩니다.

이미지의 경우 값은 다음 유형에 매핑할 수 있습니다.
* 색상: `float3`, `vector3`
* 회색 음영: `float`

원시 값(예: [상수](../nodes-reference-for-com/node-library/values/constant.md) 노드)의 경우 유형이 그대로 엄격하게 적용됩니다.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="MaterialX 내보내기의 출력 값 유형" />
<i>MaterialX 내보내기의 출력 값 형식: <code>Color</code>은(는) 기본 색상 형식에 매핑할 수 있고, <code>float</code>은(는) Metalness 형식에 일치하며, <code>Color</code>을(를) Specular 거칠기 형식에 매핑할 수 없으며 경고를 발생시킵니다.</i>

</td>
</tr>
</table>


## 기술 사양

Designer은 MaterialX **버전 1.38**&#x200B;을 사용합니다.

재질이 `surfacematerial` 루트 요소의 `surfaceshader` 분기에 정의되어 있습니다.

해당 분기에서는 `SurfaceShader_ND_open_pbr_surface_surfaceshader` 노드를 사용하여 OpenPBR 자료를 설명합니다.\
변위가 동일한 `surfacematerial` 루트 요소 [아래 참조](#displacement)의 전용 `displacementshader` 분기에 정의되어 있습니다.

+++ 표면 재질 루트 예

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### 텍스처 및 값

그래프의 출력은 [사용량](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes)에 따라 해당 노드의 입력에 연결됩니다. (사용과 OpenPBR 재질 속성 간의 매핑 목록은 [이 페이지](../../interface/3d-view/material-properties/material-properties.md#openpbr)를 참조하십시오.)

그래프 출력에 *텍스처*&#x200B;이 제공된 경우 해당 입력은 해당 텍스처를 참조하는 `SurfaceShader_ND_open_pbr_surface_surfaceshader` 하위 그래프의 `UsdUVTexture` 노드에 연결됩니다.

+++ 텍스처 입력 예

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

그래프 출력에 *원시 값*&#x200B;이 제공되면 해당 입력에 상수가 직접 제공됩니다.

+++ 값 입력 예

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### 변위

그래프에 `height` 사용량을 포함하는 출력이 있고 해당 값이 *텍스처*&#x200B;인 경우 &#39;재질&#39; `surfacematerial`은(는) `displacementshader` 입력을 사용하여 변위를 설명합니다.

해당 입력은 그래프의 **Height**(사용법:`height`) 및 **Height 크기**(사용법: `heightScale`) 출력을 제공하는 `geometry_height_displacement` 노드(정의: `ND_displacement_float`)에 연결되어 있습니다.
이러한 출력은 각각 노드의 `displacement` 및 `scale` 입력에 연결됩니다.

+++ 변위 입력 예

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

`displacement` 입력(Height 텍스처)이 `geometry_height_subtract` 노드(정의: `ND_subtract_float`)에 연결되어 그래프의 **Height 수준**(사용량:`heightLevel`) 출력을 Height 텍스처에 뺍니다.
해당 사용량의 출력이 그래프에 없으면 기본값 0.5가 사용됩니다.

+++ Height 빼기 예

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> 그래프에 &#39;Height&#39; 출력이 있는 한 `displacementshader` 분기가 MaterialX 파일에 있습니다.
> 
> 그러나 &#39;Height 비율&#39; 및 &#39;Height 수준&#39; 출력은 변위를 내보낼 때 *필요하지 않습니다*.\
> 이러한 경우 각각 1.0과 0.5의 기본값이 사용됩니다.
>
> * 그래프에 `heightScale`/`heightLevel` 사용량의 출력이 없습니다.
> * 그래프에 필요한 사용법을 포함하는 출력이 있지만 값이 *텍스처*&#x200B;이며 현재 지원되지 않습니다.

다음은 `height`, `heightScale` 및 `heightLevel` 사용을 통해 변위 설정을 명시적으로 설정하는 그래프 출력의 예입니다.

![materialx-export-Height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*`heightScale` 사용이 &#39;Height 비율&#39; 출력에 설정되어 있습니다.*

### 색상 관리

렌더러 간 시각적 일관성을 유지하기 위해 Designer에서 내보낸 MaterialX 파일은 텍스처 및 값의 색상 공간을 정의합니다.

#### 작업 색상 공간

헤더에 정의되어 있으며 명시적 색상 공간을 지정하지 않는 모든 입력에 사용됩니다.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### 텍스처 및 값의 색상 공간

대부분의 경우 입력은 값 또는 텍스처의 색상 공간을 지정하기 위해 `colorspace` 특성을 정의합니다.\
이 특성은 헤더에 정의된 작업 색상 공간을 재정의합니다.

**텍스처**&#x200B;의 경우 파일 경로 옆의 `UsdUVTexture` 입력 수준에서 정의됩니다.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

**값**&#x200B;의 경우 상수 값 옆의 `surfaceshader` 입력 수준에서, *렌더링된 색상만*&#x200B;의 경우 정의됩니다. `raw` 색상 공간이 생략되었습니다.

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### 색상 공간 및 색상 관리 시스템

*원시 데이터*(예: 보통, 거칠기, 금속성)을 나타내는지 또는 *렌더링된 색상*(예: 기본 색상, 방출 색상)을 나타내는지에 따라 텍스처 및 값에 사용되는 두 가지 기본 색상 공간이 있습니다.\
원시 데이터에 항상 `raw`이(가) 사용되지만 렌더링된 색상의 색상 공간은 Designer에서 사용되는 CMS(색상 관리 시스템)에 따라 다릅니다.

내보낸 MaterialX 파일에 사용된 색상 공간 요약:

| CMS | 작업 색상 공간 | 데이터 입력 | 색상 입력 |
|:--|:--|:--|:--|
| **레거시** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | 구성 파일에서 | `raw` | 구성 파일에서 |
