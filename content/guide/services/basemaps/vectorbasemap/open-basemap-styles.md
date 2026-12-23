+++
title = "オープン ベースマップ スタイル"
description = "オープン ベースマップ スタイルについて紹介します"
Weight=4
aliases = ["/open-vector/"]
+++

出典：Mapping APIs and location services - [Open Basemap styles](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/open-styles/)

**ArcGIS ベースマップ スタイル サービス** を使用して、ArcGIS SDK およびオープン ソース ライブラリーでオープン ベースマップ スタイルを表示します。

<iframe width="100%" height="400" id="" title="Open Basemap Styles" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-open-styles-demo-d75ef458d650cb76b701b61afe7fb11e.html"
></iframe>

## オープン ベースマップ スタイル

ベースマップ スタイル サービスは、オープン ベースマップ スタイル ファミリーのスタイルをサポートしています。これらのスタイルは、[**Overture Maps**](https://overturemaps.org/)、および **OpenStreetMap (OSM)、Microsoft、Esri Community Maps、その他のオープン データ ソース**などのオープン ソース データ プロバイダーのデータを参照しています。

スタイルは、以下のグループに分類されます。

- [Streets](#スタイル)：道路網、都市、およびコミュニティーのフィーチャ。例：`open/streets`、`open/osm-style`、`open/navigation`
- [Satellite](#スタイル)：衛星画像およびラベル。例：`open/hybrid`
- [Reference](#スタイル)：境界や地名ラベルなどの最小限の地理的フィーチャ。例：`open/light-gray`、`open/dark-gray`
- [Creative](#スタイル)：代替的な地図デザイン。例：`open/blueprint`

すべてのスタイルは[以下](#スタイル)をご参照ください。

{{< callout type="info" >}}
非推奨の OSM スタイルを置き換えるには、オープン ベースマップ スタイルを使用します。方法については、[OSM スタイルからオープン スタイルへの移行](#osm-スタイルからオープン-スタイルへの移行)をご参照ください。
{{< /callout >}}

## オープン ベースマップ スタイルを表示する方法

ベースマップ スタイルを表示するための一般的な手順は次のとおりです。

1. サービス URL、パス、およびクエリー パラメーターを設定します。
   - サービス URL
     - `https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}?{parameters}&token=<ACCESS_TOKEN>`
   - パス パラメーター
     - スタイル レスポンス：`styles` または `webmaps`
     - **スタイル ファミリー**：`open`
     - **スタイル名**：たとえば、`osm-style`、`hybrid`、`navigation` などです。すべての名前は[以下](#スタイル)をご参照ください。
   - クエリー パラメーター
     - スタイル設定：`language`
     - アクセス トークン：`token`
2. アクセス トークンを認証ヘッダーまたはクエリー パラメーターとして設定します。
3. クライアント API を使用してスタイルを表示します。[コード例](#コード例)をご参照ください。
4. Esri およびデータの帰属を表示します。

サービス パラメーター、アクセス トークン、帰属表示の要件については、[ArcGIS ベースマップ スタイル サービス の概要](../vector-introduction/#サービス-url)をご参照ください。

{{< callout type="info">}}
ベースマップ サービスを使用してマッピング アプリを構築する場合は、設計パターンと[ベスト プラクティス](../../types-of-basemap-services/#ベスト-プラクティス)を確認してください。
{{< /callout >}}

## スタイル

{{< tabs >}}
{{< tab name="Streets" >}}

道路スタイルは、道路網、都市、およびコミュニティーのフィーチャを表示します。これらのスタイルは、通常、ジオコーディングおよびルーティング アプリで使用されます。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| open | osm-style | language | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/aa809b0ba7a14c61a3a25a6d1df3e6af/info/thumbnail/thumbnail1730084302882.png" alt="Open Basemaps Osm Style basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-osm-style-style-get/) |
| open | osm-style-relief | なし | <img src="https://www.arcgis.com/sharing/rest/content/items/2475bfbe9b13460a8095c905db799cf7/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Osm Style Relief basemap" width="150"> | ベクター タイルおよびマップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-osm-style-relief-style-get/) |
| open | osm-style-relief/base | なし | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/2475bfbe9b13460a8095c905db799cf7/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Osm Style Relief Base basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-osm-style-relief-base-style-get/) |
| open | navigation | language | <img src="https://www.arcgis.com/sharing/rest/content/items/6f3860ba2a314b4084f9241cf86c42ba/info/thumbnail/thumbnail1746613603106.png" alt="Open Basemaps Navigation basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-navigation-style-get/) |
| open | navigation-dark | language | <img src="https://www.arcgis.com/sharing/rest/content/items/b0c48730d6034260bc13e4d2c59566cb/info/thumbnail/thumbnail1746613859251.png" alt="Open Basemaps Navigation Dark basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-navigation-dark-style-get/) |
| open | streets | language | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/643f29ef5ab94511912dd337c9e1a13b/info/thumbnail/thumbnail1730084288363.png" alt="Open Basemaps Streets basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-streets-style-get/) |
| open | streets-relief | なし | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/dab094bba57c4b7fbbe98e53a383a584/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Streets Relief basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-streets-relief-style-get/) |
| open | streets-relief/base | なし | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/dab094bba57c4b7fbbe98e53a383a584/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Streets Relief Base basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-streets-relief-base-style-get/) |
| open | streets-night | language | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/1eeebc77049f4ab39c2f65209413ffb1/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Streets Night basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-streets-night-style-get/) |

{{< /tab >}}
{{< tab name="Satellite" >}}

衛星画像スタイルは、自然地形や地表のフィーチャを表示するために使用されます。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| open | hybrid | language | <img src="https://www.arcgis.com/sharing/rest/content/items/ae04a03962e4487c9bc0af644a472437/info/thumbnail/thumbnail1730084346175.png" alt="Open Basemaps Hybrid basemap" width="150"> | ベクター タイルおよびマップ タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-hybrid-style-get/) |
| open | hybrid / detail | language | <img src="https://www.arcgis.com/sharing/rest/content/items/30d6b8271e1849cd9c3042060001f425/info/thumbnail/thumbnail1580490461528.jpeg?v=1794515788000" alt="Open Basemaps Hybrid basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-hybrid-style-get/) |

{{< /tab >}}
{{< tab name="Reference" >}}

参照スタイルは、独自のフィーチャやデータを強調するアプリ向けに、境界や地名ラベルなどの最小限の地理的フィーチャを表示します。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| open | light-gray | language | <img src="https://www.arcgis.com/sharing/rest/content/items/5caf5cc6047c43a1ad68e7063fa0d980/info/thumbnail/thumbnail1734496216755.png" alt="Open Basemaps Light Gray basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-light-gray-style-get/) |
| open | light-gray/base | なし | <img src="https://www.arcgis.com/sharing/rest/content/items/54c598c51e3e44cd8fec4d371cacbf11/info/thumbnail/thumbnail1605216456226.jpeg?v=1756459696000" alt="Open Basemaps Light Gray Base basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-light-gray-base-style-get/) |
| open | light-gray/labels | language | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/94438110dfa2476cbeec545336125a61/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Light Gray Labels basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-light-gray-labels-style-get/) |
| open | dark-gray | language | <img src="https://www.arcgis.com/sharing/rest/content/items/2d2acb267d854c45a1a61d76412c678b/info/thumbnail/thumbnail1734492474046.png" alt="Open Basemaps Dark Gray basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-dark-gray-style-get/) |
| open | dark-gray/base | なし | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/07a80fa9a4904cc88061c17cc055a173/info/thumbnail/Thumbnail.jpg" alt="Open Basemaps Dark Gray Base basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-dark-gray-base-style-get/) |
| open | dark-gray/labels | language | <img src="https://esri.maps.arcgis.com/sharing/rest/content/items/81b5a8c8723e49dc84470c558966ca1a/info/thumbnail/thumbnail.jpg" alt="Open Basemaps Dark Gray Labels basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-dark-gray-labels-style-get/) |

{{< /tab >}}
{{< tab name="Creative" >}}

クリエイティブ スタイルは、さまざまな種類のアプリ向けに、代替的な地図デザインを提供します。

| スタイル ファミリー | スタイル名 | スタイル設定 | 例 | データ タイプ | データ プロバイダー |
| --- | --- | --- | --- | --- | --- |
| open | blueprint | language | <img src="https://www.arcgis.com/sharing/rest/content/items/80be160f0ca1413d898ad4e90d197278/info/thumbnail/thumbnail1567182316757.jpeg" alt="Open Basemaps Blueprint basemap" width="150"> | ベクター タイル | [Service API > Sources](https://developers.arcgis.com/rest/basemap-styles/openbasemap-blueprint-style-get/) |

{{< /tab >}}
{{< /tabs >}}

{{< callout type="info">}}
スタイルとデータ プロバイダーの詳細については、[ArcGIS Basemap Styles service](https://developers.arcgis.com/rest/basemap-styles/) をご参照ください。
{{< /callout >}}

## OSM スタイルからオープン スタイルへの移行

既存のアプリで非推奨の *OSM スタイル*を使用している場合は、以下の表を使用して、対応する*オープン スタイル*に更新します。

| OSM スタイル (非推奨) | オープン スタイル |
| --- | --- |
| OSM Blueprint | Open Basemaps Blueprint |
| OSM Hybrid | Open Basemaps Hybrid |
| OSM Navigation | Open Basemaps Navigation |
| OSM Navigation Dark | Open Basemaps Navigation Dark |
| OSM Standard | Open Basemaps OpenStreetMap Style |
| OSM Standard Relief | Open Basemaps OpenStreetMap Style Relief |
| OSM Standard Relief Base | Open Basemaps OpenStreetMap Style Relief Base |
| OSM Streets | Open Basemaps Streets |
| OSM Streets Relief | Open Basemaps Streets Relief |
| OSM Streets Relief Base | Open Basemaps Streets Relief Base |
| OSM Light Gray | Open Basemaps Light Gray |
| OSM Light Gray Base | Open Basemaps Light Gray Base |
| OSM Light Gray Labels | Open Basemaps Light Gray Labels |
| OSM Dark Gray | Open Basemaps Dark Gray |
| OSM Dark Gray Base | Open Basemaps Dark Gray Base |
| OSM Dark Gray Labels | Open Basemaps Dark Gray Labels |

## コード例

### すべてのスタイル名の取得

この例では、ArcGIS Basemap Styles service の `/self` リクエストを使用して、利用可能なすべてのスタイルを返します。ArcGIS Open スタイル ファミリーのスタイルを取得するため、`provider === "open"` でスタイルをフィルター処理します。

{{< tabs >}}
{{< tab name="リクエスト" >}}
```javascript
const selfCallURL = "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/self";
fetch(selfCallURL, { method: "GET" })
  .then((response) => response.json())
  .then((results) => {
    const openStyles = results.styles.filter((style) => style.provider === "open");
    console.log(openStyles);
  });
```
{{< /tab >}}
{{< tab name="レスポンス" >}}

```JSON
[
  {
    "complete": true,
    "name": "Open Basemaps Blueprint",
    "path": "open/blueprint",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/blueprint/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/blueprint{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/b426a8073b8c4a418d1b73ecbc40a0c2/info/thumbnail/thumbnail1746613581064.png"
  },
  {
    "complete": true,
    "labelsUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/labels/self",
    "name": "Open Basemaps Dark Gray",
    "path": "open/dark-gray",
    "provider": "open",
    "rootUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/base",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/2d2acb267d854c45a1a61d76412c678b/info/thumbnail/thumbnail1734492474046.png"
  },
  {
    "complete": false,
    "name": "Open Basemaps Dark Gray Base",
    "path": "open/dark-gray/base",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/base/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/base",
    "supportedLanguageCodes": [],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/07a80fa9a4904cc88061c17cc055a173/info/thumbnail/Thumbnail.jpg"
  },
  {
    "complete": false,
    "name": "Open Basemaps Dark Gray Labels",
    "path": "open/dark-gray/labels",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/labels/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/dark-gray/labels{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/81b5a8c8723e49dc84470c558966ca1a/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": true,
    "detailUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/hybrid/detail/self",
    "name": "Open Basemaps Hybrid",
    "path": "open/hybrid",
    "provider": "open",
    "rootUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/imagery/standard",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/hybrid/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/hybrid{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/ae04a03962e4487c9bc0af644a472437/info/thumbnail/thumbnail1730084346175.png"
  },
  {
    "complete": false,
    "name": "Open Basemaps Hybrid Detail",
    "path": "open/hybrid/detail",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/hybrid/detail/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/hybrid/detail{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/0769f07cc0c3453faec703e77dbb3459/info/thumbnail/thumbnail1730101634742.png"
  },
  {
    "complete": true,
    "labelsUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/labels/self",
    "name": "Open Basemaps Light Gray",
    "path": "open/light-gray",
    "provider": "open",
    "rootUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/base",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/5caf5cc6047c43a1ad68e7063fa0d980/info/thumbnail/thumbnail1734496216755.png"
  },
  {
    "complete": false,
    "name": "Open Basemaps Light Gray Base",
    "path": "open/light-gray/base",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/base/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/base",
    "supportedLanguageCodes": [],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/644f419d16d04b599ac3dc155f1ae9e2/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": false,
    "name": "Open Basemaps Light Gray Labels",
    "path": "open/light-gray/labels",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/labels/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/light-gray/labels{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/94438110dfa2476cbeec545336125a61/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": true,
    "name": "Open Basemaps Navigation",
    "path": "open/navigation",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/navigation/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/navigation{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/6f3860ba2a314b4084f9241cf86c42ba/info/thumbnail/thumbnail1746613603106.png"
  },
  {
    "complete": true,
    "name": "Open Basemaps Navigation Dark",
    "path": "open/navigation-dark",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/navigation-dark/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/navigation-dark{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/b0c48730d6034260bc13e4d2c59566cb/info/thumbnail/thumbnail1746613859251.png"
  },
  {
    "complete": true,
    "name": "Open Basemaps Streets",
    "path": "open/streets",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/643f29ef5ab94511912dd337c9e1a13b/info/thumbnail/thumbnail1730084288363.png"
  },
  {
    "complete": true,
    "name": "Open Basemaps Streets Night",
    "path": "open/streets-night",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-night/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-night{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/1eeebc77049f4ab39c2f65209413ffb1/info/thumbnail/thumbnail.jpg"
  },
  {
    "baseUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-relief/base/self",
    "complete": true,
    "name": "Open Basemaps Streets Relief",
    "path": "open/streets-relief",
    "provider": "open",
    "rootUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/hillshade/light",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-relief/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-relief{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/dab094bba57c4b7fbbe98e53a383a584/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": false,
    "name": "Open Basemaps Streets Relief Base",
    "path": "open/streets-relief/base",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-relief/base/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets-relief/base{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/dab094bba57c4b7fbbe98e53a383a584/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": true,
    "name": "Open Basemaps OpenStreetMap Style",
    "path": "open/osm-style",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/aa809b0ba7a14c61a3a25a6d1df3e6af/info/thumbnail/thumbnail1730084302882.png"
  },
  {
    "baseUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style-relief/base/self",
    "complete": true,
    "name": "Open Basemaps OpenStreetMap Style Relief",
    "path": "open/osm-style-relief",
    "provider": "open",
    "rootUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/hillshade/light",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style-relief/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style-relief{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://www.arcgis.com/sharing/rest/content/items/2475bfbe9b13460a8095c905db799cf7/info/thumbnail/thumbnail.jpg"
  },
  {
    "complete": false,
    "name": "Open Basemaps OpenStreetMap Style Relief Base",
    "path": "open/osm-style-relief/base",
    "provider": "open",
    "selfUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style-relief/base/self",
    "styleFamily": "open",
    "styleUrl": "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/osm-style-relief/base{?language}",
    "supportedLanguageCodes": [
      "global",
      "ar",
      "bs",
      "bg",
      "ca",
      "zh-HK",
      "zh-CN",
      "zh-TW",
      "hr",
      "cs",
      "da",
      "nl",
      "en",
      "et",
      "fi",
      "fr",
      "de",
      "el",
      "he",
      "hu",
      "id",
      "it",
      "ja",
      "ko",
      "lv",
      "lt",
      "nb",
      "no",
      "pl",
      "pt-BR",
      "pt-PT",
      "ro",
      "ru",
      "sr",
      "sk",
      "sl",
      "es",
      "sv",
      "th",
      "tr",
      "uk",
      "vi"
    ],
    "thumbnailUrl": "https://esri.maps.arcgis.com/sharing/rest/content/items/2475bfbe9b13460a8095c905db799cf7/info/thumbnail/thumbnail.jpg"
  }
]
```

{{< /tab >}}

{{< /tabs >}}

{{< callout type="info" >}}
動的アプリケーションでは、`self` エンドポイントのスタイル名を使用することで、最新のスタイルを確実に利用できるようにしてください。
{{< /callout >}}


### オープン ベースマップ スタイルの表示

この例では、オープン ベースマップ スタイル ファミリーの *OpenStreetMap スタイル*を使用し、サービスをベースマップのデータ ソースとして利用する方法を示します。
すべてのスタイルを確認するには、上の[スタイル](#スタイル)をご覧ください。

<iframe width="100%" height="400" id="" title="Open Basemap Styles" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-open-styles-display-a-basemap-style-2105dc7ee73b9a92398c49a7b62a7dc0.html"
></iframe>

##### コード例 : OpenLayers
```javascript
  const openStyle = new Basemap({
      style: new BasemapStyle({
        id: "open/osm-style"
      })
    });

  const map = new Map({
    basemap: openStyle,
    constraints: {
      snapToZoom: false,
    },
  });
```

### 地名ラベルの言語の変更

ベースマップ スタイル サービス では、デフォルトでグローバルな地名ラベルが表示されます。この例では、ローカライズされた地名ラベル、および言語を指定した地名ラベルを使用してスタイルを表示する方法を示します。

<iframe width="100%" height="400" id="" title="Open Basemap Styles" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-open-styles-change-language-labels-js-3bb707c39aca935b67cc64b297dab969.html"
></iframe>

##### コード例 : ArcGIS Maps SDK for JavaScript
``` JavaScript
  const updateLanguage = (languageCode) => {
    arcgisMap.basemap = new Basemap({
      style: new BasemapStyle({
        id: styleName,
        serviceUrl: baseStyleURL,
        language: languageCode, // e.g. "ar" for Arabic, "ja" for Japanese
      }),
    });
  };
```

### 手順
1. 地図を作成する。
2. ベースマップ スタイル サービスからスタイルを参照します。
3. スタイルの URL では、言語パラメーターに言語コードを指定してください。
4. ベースマップを地図に追加します。