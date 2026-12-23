+++
title = "ArcGIS ベースマップ スタイル (静的ベースマップ タイル)"
description = "ArcGIS ベースマップ スタイル サービス (静的ベースマップ タイル) について紹介します"
Weight= 2
aliases = ["/arcgis-styles-tiles/"]
+++

出典：Mapping APIs and location services - [ArcGIS Basemap styles](
https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/arcgis-styles-tiles/
)

ArcGIS 静的ベースマップ サービスを使用して、ArcGIS Maps SDK やオープン ソース ライブラリーで [ArcGIS ベースマップ スタイル](https://developers.arcgis.com/documentation/glossary/basemap-style/)を表示します。

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="ArcGIS Developer Guide: Basemap layers" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-display-static-basemap-tiles-d6023479a1c2423b758264ddaecf8f81.html"
></iframe>

## ArcGIS ベースマップ スタイル

[ベースマップ スタイル サービス](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-styles-service/)は、[ArcGIS ベースマップ スタイル ファミリー](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-styles/)のスタイルに対応しています。これらのスタイルは、[Esri](https://www.esri.com/ja-jp/home) および TomTom、Garmin、FAO、NOAA、USGS、OpenStreetMap (OSM) コントリビューター、GIS ユーザー コミュニティーなどの信頼性の高いデータ プロバイダーのデータを参照しています。

スタイルは次のグループに分類されます。

- Streets : 道路網、都市、コミュニティーのフィーチャ。例: `arcgis/streets`、`arcgis/navigation`
- Topography : 自然地形、陸地、水域のフィーチャ。例: `arcgis/outdoor`、`arcgis/topographic`
- Satellite : 衛星画像とラベル。例: `arcgis/imagery-labels`
- Reference : 境界や地名ラベルなどの最小限の地理フィーチャ。例: `arcgis/light-gray`、`arcgis/dark-gray`
- Creative: 代替的なマップ デザイン。例: `arcgis/newspaper`

すべてのスタイルは[こちら](#スタイル)を参照してください。

## ArcGIS ベースマップ スタイルを表示する方法

ベースマップ スタイルを表示する一般的な手順は次のとおりです。

1. サービス URL、パス、クエリー パラメーターを設定します。

    - サービス URL : `https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style_name}/static/tile/{z}/{y}/{x}?{parameters}&token=<ACCESS_TOKEN>`
    - パス パラメーター :
      - スタイル ファミリー : `arcgis`
      - スタイル名 : 例えば `streets`、`navigation`、`topography`、`light-gray`、`outdoors` など。すべての名称は[スタイル](#スタイル)を参照してください。
    - クエリー パラメーター :
      - スタイルの設定 : `language` と `worldview`
      - アクセス トークン : `token`

2. アクセス トークンは Authorization ヘッダーまたはクエリー パラメーターのいずれかとして設定します。

3. クライアント API でスタイルを表示します。[コード例](#コード例)を参照してください。

4. Esri およびデータの帰属を表示します。

サービス パラメーター、アクセス トークン、帰属表示の要件の詳細については、[ArcGIS 静的ベースマップ タイル サービスの概要](../arcgis-styles-tiles/)を参照してください。

{{< callout type="info">}}

ベスト プラクティス : ベースマップ サービスを使用してマッピング アプリケーションを構築するための、これらのデザイン パターンと[ベスト プラクティス](../../types-of-basemap-services/#ベスト-プラクティス)を確認してください。

{{< /callout >}}

## スタイル

{{< tabs >}}

{{< tab name="Streets" >}}

Streets スタイルは、道路網、都市、およびコミュニティーのフィーチャを表示します。これらのスタイルは、通常、ジオコーディングおよびルーティング アプリケーションで使用されます。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| arcgis | navigation | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/78c096abedb9498380f5db1922f96aa0/info/thumbnail/thumbnail1659480881868.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-navigation-tile-get/) |
| arcgis | navigation-night | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/77073a29526046b89bb5622b6276e933/info/thumbnail/thumbnail1659480999259.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-navigation-night-tile-get/) |
| arcgis | streets | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/e3e6df1d2f6a485d8a70f28fdd3ce19e/info/thumbnail/thumbnail1626360997976.jpeg" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-streets-tile-get/) |
| arcgis | streets-night | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/b22e146f927e413c92f75b5e4614354a/info/thumbnail/thumbnail1659481791228.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-streets-night-tile-get/) |
| arcgis | community | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/184f5b81589844699ca1e132d007920e/info/thumbnail/thumbnail1659479749621.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-community-tile-get/) |

{{< /tab >}}

{{< tab name="Topography" >}}

Topography スタイルは、自然地形、陸地、および水域を表示します。これらは通常、自然地形や地表のフィーチャを表示するアプリケーションで使用されます。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| arcgis | outdoor | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/659e7c1b1e374f6c8a89eefe17b23380/info/thumbnail/thumbnail1658946460034.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-outdoor-tile-get/) |
| arcgis | oceans/labels | language, worldview | <img src="https://www.maps.arcgis.com/sharing/rest/content/items/549bc703f887476c9356a8756068767a/info/thumbnail/thumbnail1605305854401.jpeg" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-oceans-labels-tile-get/) |


{{< /tab >}}

{{< tab name="Satellite" >}}

Satellite imagery スタイルは、自然地形や地表のフィーチャを表示するために使用されます。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| arcgis | imagery/labels | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/e71216afee5045b59e015702a0169183/info/thumbnail/thumbnail1605214382152.jpeg" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-imagery-labels-tile-get/) |

{{< /tab >}}

{{< tab name="Reference" >}}

Reference スタイルは、境界や地名ラベルなどの地理的要素が最小限に抑えられており、アプリケーションが独自の要素やデータを強調できるようになっています。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| arcgis | light-gray | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/0f74af7609054be8a29e0ba5f154f0a8/info/thumbnail/thumbnail1659480444177.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-light-gray-tile-get/) |
| arcgis | dark-gray | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/7742cd5abef8497288dc81426266df9b/info/thumbnail/thumbnail1659479985387.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-dark-gray-tile-get/) |
| arcgis | human-geography | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/6a6bf92e7824417db632aa1d058a13b4/info/thumbnail/thumbnail1664546258111.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-human-geography-tile-get/) |
| arcgis | human-geography-dark | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/69b9605f8a734c6f861148bb8e5a1f40/info/thumbnail/thumbnail1664546284715.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-human-geography-dark-tile-get/) |

{{< /tab >}}

{{< tab name="Creative" >}}

Creative スタイルは、さまざまな種類のアプリケーション向けに、代替的なマップ デザインを提供します。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| arcgis | nova | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/90f86b329f37499096d3715ac6e5ed1f/info/thumbnail/thumbnail1659481192979.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-nova-tile-get/) |
| arcgis | midcentury | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/52d6a28f09704f04b33761ba7c4bf93f/info/thumbnail/thumbnail1659480642524.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-midcentury-tile-get/) |
| arcgis | newspaper | language, worldview | <img src="https://www.arcgis.com/sharing/rest/content/items/e3c062eedf8b487b8bb5b9b08db1b7a9/info/thumbnail/thumbnail1659481176432.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/arcgis-newspaper-tile-get/) |


スタイルとデータ プロバイダーの詳細については、[ArcGIS Basemap Styles service](https://developers.arcgis.com/rest/basemap-styles/)を参照してください。

{{< /tab >}}

{{< /tabs >}}

{{< callout type="info">}}

ArcGIS REST API : スタイルやデータ プロバイダーの詳細については、[Static basemap tiles service](https://developers.arcgis.com/rest/static-basemap-tiles/)を参照してください。

{{< /callout >}}

## コード例

### すべてのスタイル名の取得

この例では、ArcGIS 静的ベースマップ タイル サービスの `/self` リクエストを使用して、ArcGIS ベースマップ スタイル ファミリーで利用可能なすべてのスタイルを返す方法を示します。

{{< tabs >}}

{{< tab name="リクエスト" >}}

```javascript
const selfCallURL = "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/self";

fetch(selfCallURL, {
  method: "GET",
  headers: {
    "Authorization": `Bearer ${YOUR_ACCESS_TOKEN}`
  },
})
  .then((response) => response.json())
  .then((result) => {
    const arcgisStyles = result.styles.filter(style => style.styleFamily === 'arcgis');
    console.log(arcgisStyles)
  })
  .catch((error) => console.error(error));
```
{{< /tab >}}

{{< tab name="レスポンス" >}}

```JSON
[
  {
    "name": "ArcGIS Navigation",
    "path": "/arcgis/navigation",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/ad3775594223464abc4addd501a0c5a8/info/thumbnail/thumbnail1605217390226.jpeg",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a custom navigation map style.",
    "complete": true
  },
  {
    "name": "ArcGIS Navigation Night",
    "path": "/arcgis/navigation-night",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation-night/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation-night/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/77073a29526046b89bb5622b6276e933/info/thumbnail/thumbnail1659480999259.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a custom navigation map style.",
    "complete": true
  },
  {
    "name": "ArcGIS Streets",
    "path": "/arcgis/streets",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/streets/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/streets/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/de26a3cf4cc9451298ea173c4b324736/info/thumbnail/thumbnail1561650886307.jpeg",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world symbolized with a classic Esri street map style.",
    "complete": true
  },
  {
    "name": "ArcGIS Streets Night",
    "path": "/arcgis/streets-night",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/streets-night/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/streets-night/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/b22e146f927e413c92f75b5e4614354a/info/thumbnail/thumbnail1659481791228.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a custom 'night time' street map style.",
    "complete": true
  },
  {
    "name": "ArcGIS Outdoor",
    "path": "/arcgis/outdoor",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/outdoor/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/outdoor/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/659e7c1b1e374f6c8a89eefe17b23380/info/thumbnail/thumbnail1658946460034.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap with an emphasis on the natural world. It includes rich cartographic styling with contours and hillshade.",
    "complete": true
  },
  {
    "name": "ArcGIS Light Gray",
    "path": "/arcgis/light-gray",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/light-gray/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/light-gray/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/8a2cba3b0ebf4140b7c0dc5ee149549a/info/thumbnail/thumbnail1561651296556.jpeg",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a light neutral background style with minimal colors, labels, and features.",
    "complete": true
  },
  {
    "name": "ArcGIS Dark Gray",
    "path": "/arcgis/dark-gray",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/dark-gray/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/dark-gray/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/7742cd5abef8497288dc81426266df9b/info/thumbnail/thumbnail1659479985387.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a dark neutral background style with minimal colors, labels, and features. This map is designed to be used with Dark Gray Canvas Reference.",
    "complete": true
  },
  {
    "name": "ArcGIS Imagery Labels",
    "path": "/arcgis/imagery/labels",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/imagery/labels/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/imagery/labels/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/e71216afee5045b59e015702a0169183/info/thumbnail/thumbnail1605214382152.jpeg",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed reference layer for the world designed to be overlaid on imagery.",
    "complete": false
  },
  {
    "name": "ArcGIS Oceans Labels",
    "path": "/arcgis/oceans/labels",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/oceans/labels/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/oceans/labels/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.maps.arcgis.com/sharing/rest/content/items/549bc703f887476c9356a8756068767a/info/thumbnail/thumbnail1605305854401.jpeg",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer is designed to be used as the reference layer for the World Ocean Base map.",
    "complete": false
  },
  {
    "name": "ArcGIS Community",
    "path": "/arcgis/community",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/community/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/community/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/184f5b81589844699ca1e132d007920e/info/thumbnail/thumbnail1659479749621.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world in a style that is optimized to display special areas of interest (AOIs) that have been created and edited by Community Maps contributors.",
    "complete": true
  },
  {
    "name": "ArcGIS Nova",
    "path": "/arcgis/nova",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/nova/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/nova/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/90f86b329f37499096d3715ac6e5ed1f/info/thumbnail/thumbnail1659481192979.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap for the world featuring a dark background with glowing blue symbology inspired by the ArcGIS.com splash screen.",
    "complete": true
  },
  {
    "name": "ArcGIS Midcentury",
    "path": "/arcgis/midcentury",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/midcentury/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/midcentury/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/52d6a28f09704f04b33761ba7c4bf93f/info/thumbnail/thumbnail1659480642524.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer is inspired by the art and advertising of the 1950's. This customized vector style presents a unique design option to the ArcGIS basemaps.",
    "complete": true
  },
  {
    "name": "ArcGIS Newspaper",
    "path": "/arcgis/newspaper",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/newspaper/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/newspaper/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/e3c062eedf8b487b8bb5b9b08db1b7a9/info/thumbnail/thumbnail1659481176432.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer presents a unique take on the Esri vector tile basemap. This Newspaper style tile layer is a black & white design with halftone patterns, red highlights, and stylized fonts.",
    "complete": true
  },
  {
    "name": "ArcGIS Human Geography",
    "path": "/arcgis/human-geography",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/human-geography/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/human-geography/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/6a6bf92e7824417db632aa1d058a13b4/info/thumbnail/thumbnail1664546258111.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap, featuring a monochromatic style with content adjusted to support Human Geography information.",
    "complete": true
  },
  {
    "name": "ArcGIS Human Geography Dark",
    "path": "/arcgis/human-geography-dark",
    "provider": "arcgis",
    "styleFamily": "arcgis",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/human-geography-dark/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/human-geography-dark/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/69b9605f8a734c6f861148bb8e5a1f40/info/thumbnail/thumbnail1664546284715.png",
    "supportedLanguageCodes": [
      "en",
      "nl",
      "da",
      "fi",
      "fr",
      "de",
      "nb",
      "no"
    ],
    "supportedWorldviewCodes": [
      "unitedStatesOfAmerica"
    ],
    "description": "This layer provides a detailed basemap, featuring a dark monochromatic style with content adjusted to support Human Geography information.",
    "complete": true
  }
]
```

{{< /tab >}}

{{< /tabs >}}

{{< callout type="info">}}

ベスト プラクティス : 最新のスタイルを確実に利用できるようにするため、動的なアプリケーションでは `self` エンドポイントのスタイル名を使用してください。

{{< /callout >}}

### ArcGIS ベースマップ スタイルの表示

この例では、サービスをベースマップのデータ ソースとして使用する方法を示します。すべてのスタイルを表示するには、[スタイル](#スタイル)を参照してください。

#### 手順

1. マップを作成します。
2. 静的ベースマップ タイル サービスのスタイルを参照します。
3. ベースマップをマップに追加します。

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="Map displaying the ArcGIS Navigation (static tile) style" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-display-static-basemap-tiles-jsapi-00c027740896589716ce79dfb43552a5.html"
></iframe>

例 : ArcGIS Maps SDK for JavaScript

```javascript
const basemapStyle = "arcgis/navigation";
// const basemapStyle = "arcgis/streets"
// const basemapStyle = "arcgis/outdoor"
// const basemapStyle = "arcgis/light-gray"
// const basemapStyle = "arcgis/dark-gray"

const basemap = new Basemap({
  baseLayers: [
    new TileLayer({
      url: `https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/${basemapStyle}/static`,
    }),
  ],
});

const map = new Map({
  basemap: basemap,
});

const view = new MapView({
  container: "viewDiv",
  map: map,
  center: [-91.2996, 37.1174], // USA (x, y)
  zoom: 4,
});
```

### 場所ラベルの言語の変更

この例では、静的ベースマップ タイル サービスを使用する際に、言語ラベルを変更する方法を示します。サポートされている言語コードを持つ `language` パラメーターを URL エンドポイントに渡すことができます。マップはスイスを中心に表示され、言語を切り替えるとラベルが変わるのが確認できます。

#### 手順
1. マップを作成します。
2. 静的ベースマップ タイル サービスのスタイルを参照し、`language` パラメーターを指定します。
3. ベースマップをマップに追加します。

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="Map displaying different language options for place labels" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-change-language-labels-for-static-basemap-tiles-jsapi-db606dd47e518c1c524d770cf2a3ce0f.html"
></iframe>

例 : ArcGIS Maps SDK for JavaScript

```javascript
function getLanguage() {
  const combo = document.getElementById("languageCombobox");
  const selected = combo.selectedItems;
  return selected.length > 0 ? selected[0].value : "fr"; // Default language is French
}

function updateBasemapLanguage() {
  const newLayer = new TileLayer({
    url: `https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/${basemapStyle}/static`,
    customParameters: {
      language: getLanguage(),
    },
  });
  if (basemapLayer) {
    map.remove(basemapLayer);
  }
  basemapLayer = newLayer;
  map.add(basemapLayer);
}
```

### worldview の表示

静的ベースマップ タイル サービスは、デフォルトのグローバル worldview を使用して国境と地名ラベルを表示します。この例では、米国の worldview に基づいてベースマップの境界やラベルを表示する方法を示します。

{{< callout type="info">}}

特定の worldview を選択した場合、それがその国以外の国際的な方針ではないことに注意してください。

{{< /callout >}}

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="Map displaying United States worldview" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-display-worldview-static-basemap-tiles-jsapi-242b9a4087ae131c2f130abd7689555e.html"
></iframe>

例 ArcGIS Maps SDK for JavaScript

```javascript
const basemapStyle = "arcgis/light-gray";

const basemap = new Basemap({
  baseLayers: [
    new TileLayer({
      url: `https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/${basemapStyle}/static`,
      customParameters: {
        worldview: "unitedStatesOfAmerica",
      },
    }),
  ],
});

const map = new Map({
  basemap: basemap,
});
```
[チュートリアル](https://developers.arcgis.com/maplibre-gl-js/maps/vector-tile-basemaps/display-basemap-places/)を参照