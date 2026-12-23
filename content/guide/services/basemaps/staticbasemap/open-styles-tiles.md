+++
title = "オープン ベースマップ スタイル (静的ベースマップ タイル)"
description = "オープン ベースマップ スタイル (静的ベースマップ タイル) について紹介します"
Weight= 3
aliases = ["/open-styles-tiles/"]
+++

出典：Mapping APIs and location services - [Open Basemap styles](
https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/open-styles-tiles/
)

ArcGIS 静的ベースマップ タイル サービスを使用して、ArcGIS Maps SDK やオープン ソース ライブラリーでオープン ベースマップ スタイルを表示します。

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="Map with Open Basemap styles from the Static Basemap Tiles service" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-display-open-static-basemap-tiles-33131987e3ccf6e7dfd56a25d664e18f.html"
></iframe>

## オープン ベースマップ スタイル

静的ベースマップ タイル サービスは、オープン ベースマップ スタイル ファミリーのスタイルに対応しています。これらのスタイルは、Esri、Overture Maps Foundation、OpenStreetMap (OSM)、Microsoft、Esri Community Maps などの信頼性の高いデータ提供元や、その他のオープン データ ソースを参照しています。

スタイルは次のグループに分類されます。

- Streets : 道路網、都市、コミュニティーのフィーチャ。例: `open/streets`、`open/osm-style`
- Satellite : 衛星画像とラベル。例: `open/hybrid/detail`
- Reference : 境界や場所のラベルなどの最小限の地理フィーチャ。例: `open/light-gray`、`open/dark-gray`

すべてのスタイルは[こちら](#スタイル)を参照してください。

## オープン ベースマップ スタイルを表示する方法

ベースマップ スタイルを表示する一般的な手順は次のとおりです。

1. サービス URL、パス、クエリー パラメーターを設定します。

    - サービス URL: `https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style_name}/static/tile/{z}/{y}/{x}?{parameters}&token=<ACCESS_TOKEN>`
    - パス パラメーター:
      - スタイル ファミリー : `open`
      - スタイル名 : 例えば `open/osm-style`、`open/light-gray` など。すべての名称は[スタイル](#スタイル)を参照してください。
    - クエリー パラメーター :
      - スタイルの設定 : 利用不可
      - アクセス トークン : `token`

2. アクセス トークンは認可ヘッダーまたはクエリー パラメーターのいずれかとして設定します。

3. クライアント API でスタイルを表示します。[コード例](#コード例)を参照してください。

4. Esri およびデータの帰属を表示します。

サービス パラメーター、アクセス トークン、帰属表示の要件の詳細については、[ArcGIS 静的ベースマップ タイル サービスの概要](../static-introduction)を参照してください。

{{< callout type="info">}}

ベスト プラクティス : ベースマップ サービスを使用してマッピング アプリケーションを構築するための、これらのデザイン パターンと[ベスト プラクティス](../../types-of-basemap-services/#ベスト-プラクティス)を確認してください。

{{< /callout >}}

## スタイル

{{< tabs >}}

{{< tab name="Streets" >}}

Streets スタイルは、道路網、都市、およびコミュニティーのフィーチャを表示します。これらのスタイルは、通常、ジオコーディングおよびルーティング アプリケーションで使用されます。

| スタイル ファミリー | スタイル名 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- |
| open | osm-style | <img src="https://www.arcgis.com/sharing/rest/content/items/afa007556f2e4d66831d1e9b693e023e/info/thumbnail/thumbnail1730084162828.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-osm-style-tile-get/) |
| open | navigation | <img src="https://www.arcgis.com/sharing/rest/content/items/f886634ab3f349f18199bf554bf75ee3/info/thumbnail/thumbnail.jpg" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-navigation-tile-get/) |
| open | navigation-dark | <img src="https://www.arcgis.com/sharing/rest/content/items/92966c7ebc3d4ddaac34050560568bad/info/thumbnail/thumbnail1654817755687.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-navigation-dark-tile-get/) |
| open | streets | <img src="https://www.arcgis.com/sharing/rest/content/items/bcefe41ce33943ac81d2fd801edd452c/info/thumbnail/thumbnail1659481742697.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-streets-tile-get/) |


{{< /tab >}}

{{< tab name="Satellite" >}}

Satellite imagery スタイルは、自然地形や地表のフィーチャを表示するために使用されます。

| スタイル ファミリー | スタイル名 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- |
| open | hybrid/detail | <img src="https://www.arcgis.com/sharing/rest/content/items/30d6b8271e1849cd9c3042060001f425/info/thumbnail/thumbnail1580490461528.jpeg" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-hybrid-detail-tile-get/) |


{{< /tab >}}

{{< tab name="Reference" >}}

Reference スタイルは、境界や場所のラベルなどの地理的要素が最小限に抑えられており、アプリケーションが独自のフィーチャやデータを強調できるようになっています。

| スタイル ファミリー | スタイル名 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- |
| open | light-gray | <img src="https://www.arcgis.com/sharing/rest/content/items/983b312ebd9b4d15a02e00f50acdb1c1/info/thumbnail/thumbnail1659481691967.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-light-gray-tile-get/) |
| open | dark-gray | <img src="https://www.arcgis.com/sharing/rest/content/items/7371ca07df4047eaa5f02d09ef12b1a0/info/thumbnail/thumbnail1659481675722.png" alt="ArcGIS Navigation basemap" width="150"> | マップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/static-basemap-tiles/open-dark-gray-tile-get/) |

{{< /tab >}}

{{< /tabs >}}

{{< callout type="info">}}

ArcGIS REST API : スタイルやデータ プロバイダーの詳細については、[Static basemap tiles service](https://developers.arcgis.com/rest/static-basemap-tiles/)を参照してください。

{{< /callout >}}

## コード例

### すべてのスタイル名の取得

この例では、ArcGIS 静的ベースマップ タイル サービスの `/self` リクエストを使用して、オープン ベースマップ スタイル ファミリーで利用可能なすべてのスタイルを返す方法を示します。

{{< tabs >}}

{{< tab name="リクエスト" >}}

```javascript
const selfCallURL = "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/self";


fetch(selfCallURL, {
  method: "GET",
  headers: {"Authorization": `Bearer ${YOUR_ACCESS_TOKEN}`},
})
  .then((response) => response.json())
  .then((result) => {
    const openStyles = result.styles.filter(style=>style.styleFamily === 'open');
    console.log(openStyles)}
  )
  .catch((error) => console.error(error));

```
{{< /tab >}}

{{< tab name="レスポンス" >}}

```JSON
[
  {
    "name": "Open Basemap Dark Gray",
    "path": "/open/dark-gray",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/dark-gray/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/dark-gray/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/2d2acb267d854c45a1a61d76412c678b/info/thumbnail/thumbnail1734492474046.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "This Open Basemap Dark Gray Canvas Base map style is symbolized with a dark gray, neutral background style with minimal colors, content, and labels that is designed to draw attention to your thematic content.",
    "complete": true
  },
  {
    "name": "Open Basemap Hybrid Detail",
    "path": "/open/hybrid/detail",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/hybrid/detail/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/hybrid/detail/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/0769f07cc0c3453faec703e77dbb3459/info/thumbnail/thumbnail1730101634742.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "The Open Basemap Hybrid Reference map style provides a global reference overlay with cartography designed as an overlay on top of imagery, featuring highways, major and minor roads, railways, water features, cities, parks, landmarks, administrative boundaries and map labels.",
    "complete": false
  },
  {
    "name": "Open Basemap Light Gray",
    "path": "/open/light-gray",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/light-gray/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/light-gray/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/5caf5cc6047c43a1ad68e7063fa0d980/info/thumbnail/thumbnail1734496216755.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "This Open Basemap Light Gray Canvas Base map style is symbolized with a light gray, neutral background style with minimal colors, content, and labels that is designed to draw attention to your thematic content.",
    "complete": true
  },
  {
    "name": "Open Basemap Navigation",
    "path": "/open/navigation",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/navigation/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/navigation/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/6f3860ba2a314b4084f9241cf86c42ba/info/thumbnail/thumbnail1746613603106.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "The Open Basemap Navigation map style provides a detailed basemap symbolized in a navigation map style, emphasizing the road network and urban landscape for day-time use.",
    "complete": true
  },
  {
    "name": "Open Basemap Navigation Dark",
    "path": "/open/navigation-dark",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/navigation-dark/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/navigation-dark/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/b0c48730d6034260bc13e4d2c59566cb/info/thumbnail/thumbnail1746613859251.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "The Open Basemap Navigation Dark map style provides a detailed basemap symbolized in a navigation map style, emphasizing the road network and urban landscape for night use or low-light environments.",
    "complete": true
  },
  {
    "name": "Open Basemap OSM Style",
    "path": "/open/osm-style",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/osm-style/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/osm-style/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/aa809b0ba7a14c61a3a25a6d1df3e6af/info/thumbnail/thumbnail1730084302882.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "The OpenStreetMap Style map style provides a global basemap with cartography representative of the OpenStreetMap style for Open Basemaps.",
    "complete": true
  },
  {
    "name": "Open Basemap Streets",
    "path": "/open/streets",
    "provider": "open",
    "styleFamily": "open",
    "url": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/streets/static",
    "templateUrl": "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/open/streets/static/tile/{z}/{y}/{x}",
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/643f29ef5ab94511912dd337c9e1a13b/info/thumbnail/thumbnail1730084288363.png",
    "supportedLanguageCodes": [],
    "supportedWorldviewCodes": [],
    "description": "The Open Basemap Streets map style provides a detailed basemap symbolized in a street map style, emphasizing the road network and urban landscape.",
    "complete": true
  }
]
```

{{< /tab >}}

{{< /tabs >}}

{{< callout type="info">}}

ベスト プラクティス : 最新のスタイルを確実に利用できるようにするため、動的なアプリケーションでは `self` エンドポイントのスタイル名を使用してください。

{{< /callout >}}

### オープン ベースマップ スタイルの表示

この例では、サービスをベースマップのデータ ソースとして使用する方法を示します。すべてのスタイルを確認するには、[スタイル](#スタイル)を参照してください。

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="Map displaying the Open ArcGIS Navigation (static tile) style" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-display-static-basemap-tiles-jsapi-open-7cd46c505abc4fc101c0963cadcf4d7b.html"
></iframe>

例 : ArcGIS Maps SDK for JavaScript

```javascript
      //const basemapStyle = "open/osm-style"
      const basemapStyle = "open/navigation";
      // const basemapStyle = "open/navigation-dark"
      // const basemapStyle = "open/streets"
      // const basemapStyle = "open/light-gray"
      // const basemapStyle = "open/dark-gray"
      // const basemapStyle = "open/hybrid/detail"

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
        center: [-43.4227, -22.8283], // Brazil (x, y)
        zoom: 9,
      });
```