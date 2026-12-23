+++
title = "静的ベースマップ タイル サービスの概要"
description = "静的ベースマップ タイル サービスについて紹介します"
Weight= 1
aliases = ["/introduction-static-basemap-tiles-service/"]
+++

出典：Mapping APIs and location services - [Introduction to the Static Basemap Tiles service](
https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-static-basemap-tiles-service/
)

{{< callout type="info" >}} 

このサービスをご利用いただくには、[ArcGIS Location Platform](https://location.arcgis.com/) が必要です。 

{{< /callout >}}
  

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="ArcGIS Developer Guide: Basemap layers" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-static-basemap-tiles-intro-demo-a05900bb0b7080d9d3dd2a3eec161c67.html"
></iframe>

## 静的ベースマップ タイル サービスとは？

[ArcGIS Static Basemap Tiles サービス](https://developers.arcgis.com/documentation/glossary/arcgis-static-basemap-tiles-service/) (静的ベースマップ タイル サービス) は、世界中の[ベースマップ](https://developers.arcgis.com/documentation/glossary/basemap/) データを、事前にレンダリングおよびスタイル設定された[マップ タイル](https://developers.arcgis.com/documentation/glossary/map-tile/)として提供するデータ ソースです。マップ タイルは 512 × 512 px の PNG ファイルであり、Web メルカトル[空間参照](https://developers.arcgis.com/documentation/glossary/spatial-reference/)をサポートします。このサービスでは、[ArcGIS ベースマップ スタイル](../../vectorbasemap/arcgis-basemap-style/)および [オープン ベースマップ スタイル](../../vectorbasemap/open-basemap-styles/) ファミリーのスタイルが提供されます。これらのスタイルは、streets, topography, satellite, reference, creative のカテゴリに分類されています。これには、streets, navigation, outdoor など、多くの人気のあるベースマップ スタイルが含まれています。また、このサービスでは、優先する言語や worldview に合わせて主要なスタイルを表示することも可能です。

このサービスでは、以下のことが可能です。

 - 世界中のタイルを表示するマッピング アプリケーションの構築
 - 地図の基盤となる視覚的および地理的なコンテキストの提供
 - streets、navigation、light-gray などのマップ タイル スタイルの表示
 - 信頼性の高いデータ プロバイダーを使用する主要な ArcGIS ベースマップ スタイルの表示
 - オープン ソースのデータ プロバイダーを使用するオープン ベースマップ スタイルの表示
 - ArcGIS Maps SDK およびオープン ソース ライブラリーを使用した、マップ用のデータへのアクセス
 - 言語および worldview の表示設定の指定 (ArcGIS ベースマップ スタイル ファミリーのみ)
 - WebGL 非対応および旧バージョンのクライアントをサポート

 {{< callout type="info">}}

ベスト プラクティス：静的ベースマップ タイル サービスは、ベースマップ スタイル サービスと比較して、ベースマップのスタイル、スタイル設定オプション、およびサーバー機能の一部を提供します。このサービスは、Mapbox スタイルや ArcGIS の Web マップに対応していない地図アプリケーションを構築する際に使用します。WebGL に対応していないクライアント、単一のデータ ソースからのマップ タイルを必要とするクライアント、または低帯域幅の環境で動作するクライアントにとって有用です。

{{< /callout >}}

 {{< callout type="info">}}

Tips : ArcGIS ベースマップ スタイル サービスと ArcGIS 静的ベースマップ タイル サービスの主な違いについては、[ベースマップ サービスの種類](../../types-of-basemap-services/) > ベースマップ サービスの比較をご覧ください。

{{< /callout >}}

## 静的ベースマップ タイル サービスの使い方

ベースマップをリクエストするには、タイル サービスにアクセスできるマッピング API を使用する必要があります。タイルのリクエストは、適切な[パス パラメーター](#パス-パラメーター)を指定した[サービス URL](#サービス-url)を使用して行います。パス パラメーターでは、*style family*、*style name*、*tile scheme* を指定します。ArcGIS Maps SDK を使用する場合、各スタイルにアクセスするためのヘルパー クラスや列挙型が利用できる場合があります。オープン ソース ライブラリーを使用する場合は、通常、サービス URL とパス パラメーターを自分で定義する必要があります。また、[Esri およびデータの帰属表示](https://esrijapan.github.io/arcgis-dev-resources/guide/services/attribution/)を明記する必要がある場合もあります。クエリー パラメーターを使用すると、返されるスタイルの設定を指定できます。

このサービスを使用する手順は次のとおりです。

1. 適切な権限を持つ[アクセス トークン](#アクセス-トークン)を取得する。
2. 適切な *style family* と *style name* に対する[サービス URL](#サービス-url) と[パス パラメーター](#パス-パラメーター)を定義する。
3. 優先する言語と worldview を表示するために[クエリー パラメーター](#クエリー-パラメーター)を設定する (利用可能な場合)。

**ArcGIS Maps SDK for JavaScript の例：**

```JavaScript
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

{{< callout type="info">}}

Tips : スタイルの選択に関するヘルプは、[ArcGIS ベースマップ スタイル(静的ベースマップ タイル)](../arcgis-styles-tiles) を参照してください。

{{< /callout >}}

{{< callout type="info">}}

ベスト プラクティス : アプリケーション構築時のベスト プラクティスと推奨される設計パターンについては、[ベースマップ サービスの種類 > ベスト プラクティス](../../types-of-basemap-services/) を参照してください。

{{< /callout >}}

## サービス URL

```
https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1
```

## パス パラメーター

アクセスするスタイルを指定するための必須パラメーターです。

```
https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style}/static/tile/{z}/{y}/{x}
```

| パラメーター名 | 説明 | 例 |
| --- | --- | --- |
| `{style_family}` | **必須：** データ プロバイダーのスタイル ファミリー名。 | `arcgis` または `open` |
| `{style_name}` | **必須：** スタイル名。すべての名称については [ArcGIS スタイル](../arcgis-styles-tiles/#スタイル)または[オープン スタイル](../open-styles-tiles/#スタイル)を参照してください。 | `navigation` |
| `{z}/{y}/{x}` | **必須：** タイルを取得するための[タイル スキーマ](#タイル-スキーマ)。形式は `{level}/{row}/{column}` です。 | `17/52333/22866` |

{{< callout type="info">}}

**ArcGIS REST API** : パス パラメーターの詳細については、[ArcGIS Static Basemap Tiles service](https://developers.arcgis.com/rest/static-basemap-tiles/) を参照してください。

{{< /callout >}}

## クエリー パラメーター

これらは、スタイルの設定やアクセス トークンを指定するためのオプションのパラメーターです。一部は特定のスタイルでのみ利用可能です。

| パラメーター名 | 説明 | 例 |
| --- | --- | --- |
| `language` | 優先言語設定に基づいてラベルを表示します。ArcGIS のスタイルのみ対応。 | `language=en` |
| `worldview` |worldview を表示します。現在、このサービスでは米国の worldview を提供しています。その他の worldview については、ベースマップ スタイル サービスの利用をご検討ください。ArcGIS スタイルのみ対応。 | `worldview=unitedStatesOfAmerica` |
| `token` | サービスにアクセスするためのトークン。[Authorization ヘッダー](https://developers.arcgis.com/documentation/security-and-authentication/reference/http-authorization-headers/)が使用されていない場合は必須です。「premium:user:staticbasemaptiles」の権限が付与されている必要があります。 | `token=<YOUR_ACCESS_TOKEN>` または `X-Esri-Authorization: Bearer <YOUR_ACCESS_TOKEN>`|

{{< callout type="info">}}

**ArcGIS REST API** : クエリー パラメーターの詳細については、[ArcGIS Static Basemap Tiles service](https://developers.arcgis.com/rest/static-basemap-tiles/) をご参照ください。

{{< /callout >}}

## トークン

### アクセス トークン

ベースマップ サービスからスタイルをリクエストするには、[アクセス トークン](https://developers.arcgis.com/documentation/glossary/access-token/)が必要です。アクセス トークンを使用するには、まずいずれかの認証方式を実装する必要があります。生成されるトークンには `premium:user:staticbasemaptiles` 権限が必要です。アクセス トークンを直接使用してスタイルにアクセスすると、[ベースマップ タイル使用料](https://developers.arcgis.com/documentation/glossary/basemap-usage/)が発生します。詳細については、[Basemap usage > Tile usage model](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/basemap-usage-styles/#tile-usage-model) を参照してください。

{{< callout type="info">}}

アクセス トークンの取得方法については、[API キーの取得](../../../../get-api-key/)または [Create OAuth credentials for user authentication](https://developers.arcgis.com/documentation/security-and-authentication/user-authentication/tutorials/create-oauth-credentials-user-auth/) をご参照ください。


{{< /callout >}}

### アクセス トークンの使い方

#### クエリー パラメーター
[アクセス トークン](https://developers.arcgis.com/documentation/glossary/access-token/)は、`token` クエリー パラメーターの値として使用できます。

```
https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style_name}/{z}/{y}/{x}?token=<YOUR_ACCESS_TOKEN>
```

#### Authorization ヘッダー

[アクセス トークン](https://developers.arcgis.com/documentation/glossary/access-token/)は、Authorization ヘッダーの値としても使用できます。これは推奨される方法です。

```
GET https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style_name}/{z}/{y}/{x} HTTP/1.1
  Host: basemapstyles-api.arcgis.com
  Authorization: Bearer <YOUR_ACCESS_TOKEN>
```
{{< callout type="info">}}

ベスト プラクティス : より安全なアプリケーションを構築するには、Authorization ヘッダーを使用してください。方法については、[HTTP authorization headers](https://developers.arcgis.com/documentation/security-and-authentication/reference/http-authorization-headers/) をご参照ください。

{{< /callout >}}

## 帰属

ArcGIS API、SDK、サービス、コンテンツ、またはデータを使用するすべてのアプリケーションは、Esri およびデータの帰属を表示する必要があります。これは、[ArcGIS Basemap services](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-services/) を使用するアプリケーションにも適用されます。ArcGIS Maps SDK を使用する場合、通常は正しい帰属表示がマップ内に自動的に表示されます。ただし、オープン ソースまたはその他のサードパーティー ライブラリーを使用する場合は、ベースマップ サービスにアクセスし、Esri およびデータ プロバイダーの帰属を表示するために追加の手順が必要になる場合があります。

{{< callout type="info">}}

マッピング アプリケーションの帰属表示要件の詳細については、[Esri and data attribution](https://developers.arcgis.com/documentation/esri-and-data-attribution/) をご参照ください。

{{< /callout >}}

## タイル スキーマ

タイルは 512 × 512 ピクセルで提供され、[ArcGIS MapServer](https://enterprise.arcgis.com/en/server/latest/publish-services/linux/what-is-a-map-service.htm) の仕様に基づいています。

{{< callout type="info">}}

Tips : サービスから返されるタイル形式は `{z}/{x}/{y}` ではなく `{z}/{y}/{x}` です。

{{< /callout >}}

#### 例

```
https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{style_family}/{style_name}/{z}/{y}/{x}
```

## スタイル ファミリーとスタイル名

このサービスは、ArcGIS ベースマップ スタイル およびオープン ベースマップ スタイル ファミリーのスタイルをサポートします。ArcGIS スタイル ファミリーのデータ プロバイダーには次が含まれます。

**TomTom、Garmin、FAO、NOAA、USGS、OpenStreetMap（OSM）のコントリビューター、および GIS ユーザー コミュニティー**

オープン スタイル ファミリーのデータ プロバイダーには次が含まれます。

**OpenStreetMap（OSM）、Microsoft、Esri Community Maps、およびその他のオープン データ ソース**

以下は、サポートされているスタイル ファミリーとスタイル名の一覧です。

- `arcgis/navigation`
- `arcgis/navigation-night`
- `arcgis/streets`
- `arcgis/streets-night`
- `arcgis/outdoor`
- `arcgis/light-gray`
- `arcgis/dark-gray`
- `arcgis/imagery-labels`
- `arcgis/oceans-labels`
- `arcgis/community`
- `arcgis/nova`
- `arcgis/midcentury`
- `arcgis/newspaper`
- `arcgis/human-geography`
- `arcgis/human-geography-dark`
- `open/osm-style`
- `open/navigation`
- `open/navigation-dark`
- `open/streets`
- `open/hybrid-detail`
- `open/light-gray`
- `open/dark-gray`

これらのスタイルを取得するためのサービスへのアクセス方法については、[ArcGIS ベースマップ スタイル (静的ベースマップ タイル)](../arcgis-styles-tiles/) または[オープン ベースマップ スタイル (静的ベースマップ タイル)](../open-styles-tiles/) を参照してください。

{{< callout type="info">}}

**ArcGIS REST API** : スタイル エンドポイントとデータ プロバイダーの詳細については、[ArcGIS Static Basemap Tiles service](https://developers.arcgis.com/rest/static-basemap-tiles/) を参照してください。

{{< /callout >}}