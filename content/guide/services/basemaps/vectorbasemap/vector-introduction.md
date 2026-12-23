+++
title = "ベースマップ スタイル サービスの概要"
description = "ベースマップ スタイル サービスについて紹介します"
Weight=2
aliases = ["/vector-introduction/"]
+++

出典：Mapping APIs and location services - [Introduction to the Basemap Styles service](
https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/
)

{{< callout type="info" >}}
このサービスをご利用いただくには、[ArcGIS Location Platform](https://location.arcgis.com/) または [ArcGIS Online](https://www.esri.com/en-us/arcgis/products/arcgis-online/overview) が必要です。
{{< /callout >}}

<br>

<iframe width="100%" height="400" id="DemoApp-gf1e4f0b9-39b1-23c1-aa14-4f83e29dbd4c" title="ArcGIS Developer Guide: Basemap layers" class="relative h-full w-full border-none bg-transparent" src="https://developers.arcgis.com/documentation/demo-apps/mapping-and-location-services-mapping-basemaps-code-basemap-services-intro-demo-8e9eb952535c8bcadb9aaac0267a5321.html"
></iframe>

## ベースマップ スタイル サービスとは

**ArcGIS Basemap Styles** サービス（**Basemap Styles** サービスとも呼ばれる）は、世界中のベースマップのスタイルとデータを提供するデータ ソースです。スタイル形式は [Mapbox スタイル](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/#style-response)または [ArcGIS Web マップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/#style-response)であり、データは使用されるスタイルに応じて、ベクター タイルおよび/またはマップ タイルとして提供されます。データは Web Mercator 空間参照系で提供されます。このサービスは、[ArcGIS ベースマップ スタイル](#スタイル-ファミリー)ファミリーおよび[オープン ベースマップ スタイル](#スタイル-ファミリー) ファミリーのスタイルを提供します。スタイルは、 streets、topography、satellite、reference、creative のカテゴリに分類されます。これには、streets、navigation、outdoor、imagery など、多くの人気のあるベースマップ スタイルが含まれています。また、このサービスでは、優先言語、worldview、または地名を指定して主要なスタイルを表示することもできます。

このサービスでは、以下のことができます
- 世界中のベースマップ スタイルを表示するマッピング アプリケーションの構築
- 地図の基盤となる視覚的および地理的なコンテキストの提供
- streets、navigation、light-gray、imagery などのスタイルの表示
- 信頼性の高いまたはオープン ソースのデータ プロバイダーを使用したスタイル群の表示
- ArcGIS Maps SDK およびオープン ソース ライブラリーを使用したスタイルへのアクセス
- ArcGIS Vector Tile Style Editor で作成した独自のカスタムスタイルの表示
- 特定の言語、worldview、または特定の場所を含むスタイルの表示

{{< callout type="info">}}
**ベストプラクティス** : ArcGIS ベースマップ スタイル サービスは、最も豊富なベースマップのスタイル、スタイル設定オプション、サーバー機能を提供し、あらゆるズーム レベルで最高の地図可視化を実現します。このサービスを利用することで、Mapbox スタイルや ArcGIS Web マップに対応したマッピング アプリケーションを構築できます。WebGL をサポートし、ベクター タイルやスタイルにアクセスできる最新のクライアントにおいて、このサービスは有用です。
{{< /callout >}}


{{< callout type="info" >}}
**Tips** : ArcGIS ベースマップ スタイル サービスと ArcGIS 静的ベースマップ タイル サービスの主な違いについては、[「ベースマップ サービスの種類」 > 「ベースマップ サービスの比較」](../../types-of-basemap-services/#ベースマップ-サービスの比較)をご覧ください。
{{< /callout >}}

## ベースマップ スタイル サービスの利用方法
ベースマップのスタイルをリクエストするには、Mapbox スタイルまたは ArcGIS Web マップ形式のいずれかをサポートするマッピング API を使用する必要があります。適切な[パス パラメーター](#パス-パラメーター)と[クエリー パラメーター](#クエリー-パラメーター)を含む[サービス URL](#サービス-url) を使用することで、スタイルを取得できます。パス パラメーターでは、スタイルのレスポンス、スタイル ファミリー、およびスタイル名を指定します。ArcGIS Maps SDK を使用する場合、ヘルパー クラスや列挙型を使用して各スタイルにアクセスできます。オープン ソースのライブラリーを使用する場合、通常はサービス URL とパス パラメーターを自分で定義する必要があります。また、[Esri とデータの出典表示](https://developers.arcgis.com/documentation/esri-and-data-attribution/)を手動で指定する必要がある場合もあります。クエリー パラメーターを使用すると、返されるスタイルの設定を指定することができます。

このサービスを利用するための手順は以下の通りです。
1. 適切な権限を持つ[アクセス トークン](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/#tokens)を取得します。
2. 適切なスタイルのレスポンス、スタイル ファミリー、およびスタイル名に対応する[サービス URL](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/#service-url) と[パス パラメーター](#パス-パラメーター)を定義します。
3. 特定の言語、worldview、および場所を表示するように[クエリー パラメーター](#クエリー-パラメーター)を設定します。

``` javascript
      const navigation = new Basemap({
        style: new BasemapStyle({
          id: "arcgis/navigation", //arcgis/navigation, //arcgis/topographic
        }),
      });

      const map = new Map({
        basemap: navigation,
        constraints: {
          snapToZoom: false,
        },
      });
```

{{< callout type="info" >}}
スタイルの選択についてサポートが必要な場合は、[ArcGIS ベースマップ スタイル](../arcgis-basemap-style/)と [オープン ベースマップ スタイル](../open-basemap-styles/)をご覧ください。
{{< /callout >}}

{{< callout type="info">}}
**ベスト プラクティス** : アプリケーションを構築する際のベストプラクティスや推奨される設計パターンについて詳しく知りたい場合は、[ベースマップ サービス>ベスト プラクティス](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/types-of-basemap-services/#best-practices)をご覧ください。
{{< /callout >}}

## サービス URL
```
https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2
```

## パス パラメーター
これらは、アクセスするスタイルを指定するために必要なパラメーターです。
```
https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}
```

| **パラメーター名** | **説明** | **例** |
|----|----|----|
| `{style_response}` | 	**必須** : レスポンスとして受け取る JSON 構造の形式 | `webmaps` or  `styles` |
| `{style_family}` | **必須** : データ ソース プロバイダーのタイプに対応する[スタイル ファミリー](#スタイル-ファミリー)の名前 | `arcgis` or `open` |
| `{style_name}` |	**必須** : 各スタイル ファミリー内の[スタイル](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/#style-names)名 | `	navigation` |

{{< callout type="info">}}
**ArcGIS REST API** : サポートされているクエリー パラメーターの詳細については、[ArcGIS Basemap Styles サービス](https://developers.arcgis.com/rest/basemap-styles/)をご覧ください。
{{< /callout >}}

## クエリー パラメーター
これらは、アクセスするスタイルを指定するために必要なパラメーターです。
```
https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}
```

| **パラメーター名** | **説明** | **例** |
|----|----|----|
| `language` | 	設定された優先言語でラベルを表示します。 | `language=en` |
| `worldview` | worldview の地理的境界線を表示します。 | `worldview=morocco` |
| `places` | スタイルを使用して場所を表示します。ArcGIS ベースマップのスタイル ファミリーおよび一部のスタイルでのみ利用可能です。 | `places=all` |
| `token` | サービスにアクセスするための[アクセス トークン](#トークン)。[認証ヘッダー](https://developers.arcgis.com/documentation/security-and-authentication/reference/http-authorization-headers/)を使用しない場合は**必須**です。「privilege:premium:user:basemaps」の権限が付与されている必要があります。 | `token=<YOUR_ACCESS_TOKEN>` or `X-Esri-Authorization: Bearer <YOUR_ACCESS_TOKEN>` |
| `echoToken` | レスポンスには、スタイル リソースにアクセスするためのトークンが埋め込まれています。デフォルトは **true** です。false の場合、クライアント API はすべてのスタイル リソースに対してトークンを提供する必要があります。 | `echoToken=false` |

{{< callout type="info">}}
**ArcGIS REST API** : サポートされているクエリー パラメーターの詳細については、[ArcGIS Basemap Styles サービス](https://developers.arcgis.com/rest/basemap-styles/)をご覧ください。
{{< /callout >}}

## トークン
ベースマップ サービスからスタイルを取得するには、アクセス トークンまたはセッション トークンが必要です。

### アクセス トークン
アクセス トークンを使用するには、まず何らかの認証方式を実装する必要があります。生成されるトークンには、`premium:user:basemaps` 権限が付与されている必要があります。アクセス トークンを直接使用してスタイルにアクセスすると、ベースマップ タイルの使用料が発生します。詳細については、[Basemap usage > Tile usage model](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/basemap-usage-styles/#tile-usage-model) をご覧ください。

{{< callout type="info" >}}
アクセス トークンの取得方法については、[API キーの作成](https://esrijapan.github.io/arcgis-dev-resources/guide/get-api-key/)または[Create OAuth credentials for user authentication](https://developers.arcgis.com/documentation/security-and-authentication/user-authentication/tutorials/create-oauth-credentials-user-auth/location-platform/)をご覧ください。
{{< /callout >}}

### セッション トークン
セッション トークンを使用するには、まずベースマップセッションを開始してトークンを取得する必要があります。これにより、ベースマップセッションの利用料金が発生します。詳細については、[Basemap usage > Session usage model](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/basemap-usage-styles/#session-usage-model) をご覧ください。

### トークンの使い方
ベースマップのスタイルに対するリクエストにトークンを含めるには、[クエリー パラメーター](#クエリー-パラメーター-1)または[認証ヘッダー](#authorization-ヘッダー)を使用できます。

#### クエリー パラメーター
`token` クエリー パラメーターの値として、アクセス トークンまたはセッション トークンを使用できます。
```
https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}?token=<YOUR_TOKEN>
```

#### Authorization ヘッダー
Authorization ヘッダーの値として使用できるのは、アクセス トークンのみです。
```
GET https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name} HTTP/1.1
  Host: basemapstyles-api.arcgis.com
  Authorization: Bearer <YOUR_TOKEN>
```

{{< callout type="info">}}
**ベストプラクティス** : Authorization ヘッダーを使用して、より安全なアプリケーションを構築しましょう。その方法については、[HTTP 認証ヘッダー](https://developers.arcgis.com/documentation/security-and-authentication/reference/http-authorization-headers/)をご覧ください。
{{< /callout >}}

### 帰属
ArcGIS API、SDK、サービス、コンテンツ、またはデータを使用するすべてのアプリケーションは、Esri とデータの出典を表示する必要があります。これは、ArcGIS ベースマップ サービスを使用するアプリケーションにも適用されます。ArcGIS Maps SDK を使用する場合、通常、地図上に正しい出典情報が自動的に表示されます。ただし、オープン ソースやその他のサードパーティ製ライブラリーを使用する場合は、ベースマップ サービスにアクセスし、Esri およびデータ提供者の出典情報を表示するために、追加の手順が必要になる場合があります。

{{< callout type="info" >}}
マッピング アプリケーションにおける出典表示の要件について詳しく知りたい場合は、[Esri とデータの帰属表示](https://esrijapan.github.io/arcgis-dev-resources/guide/services/attribution/)をご覧ください。
{{< /callout >}}

### Style response
style response とは、ベースマップのスタイルに対して返される JSON 構造のタイプです。

{{<tabs>}}

    {{<tab name = "Mapbox styles">}}
    `/styles` エンドポイントでは、[Mapbox style Specification](https://github.com/mapbox/mapbox-gl-js/blob/main/src/style-spec/reference/v8.json) に基づいたスタイルを JSON 形式で取得できます。これは通常、オープン ソースやサード パーティのライブラリーを使用する際に利用されます。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/{style_family}/{style_name}
    ```
    {{</tab>}}

    {{<tab  name = "ArcGIS web maps">}}
    `/webmaps` エンドポイントでは、[ArcGIS Web Map Specification](https://developers.arcgis.com/web-map-specification/objects/webmap/) に準拠したスタイルを JSON 形式で提供します。これは通常、ArcGIS Maps SDKs を使用する際に利用されます。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/webmaps/{style_family}/{style_name}
    ```
    {{</tab>}}
{{</tabs>}}

### スタイル ファミリー
スタイル ファミリーとは、同じデータ プロバイダーのセットを使用する一連のスタイルの総称です。

{{<tabs>}}

    {{<tab name = "ArcGIS ベースマップ スタイル">}}
    `/arcgis/{style_name}` エンドポイントでは、**TomTom、Garmin、FAO、NOAA、USGS、OpenStreetMap（OSM）の貢献者、および GIS ユーザー コミュニティ**が提供する ArcGIS Basemap のスタイルを利用できます。

    すべてのスタイルの一覧を取得するには、`/self` リクエストを使用してください。その際、`/arcgis/` で始まる名前をフィルタリングする必要があります。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/self
    ```

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/webmaps/self
    ```

    {{< callout >}}
    **コード例** : このファミリーに含まれるすべてのスタイルを取得する方法については、[ArcGIS ベースマップのスタイルの表示](../arcgis-basemap-style/#コード例)をご覧ください。
    {{< /callout >}}

    {{</tab>}}

    {{<tab  name = "オープン ベースマップ スタイル">}}
    `/open/{style_name}` エンドポイントを使用すると、**OpenStreetMap (OSM)、Microsoft、Esri Community Maps、およびその他のオープン データ ソース**が提供する Open Basemap スタイルにアクセスできます。

    すべてのスタイルの一覧を取得するには、`/self` リクエストを使用してください。その際、`/open/` という名前のものを除外する必要があります。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/self
    ```

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/webmaps/self
    ```

    {{< callout >}}
    **コード例** : このファミリーに含まれるすべてのスタイル名を確認するには、[オープン ベースマップのスタイルを表示](../open-basemap-styles/#コード例)をご覧ください。
    {{< /callout >}}
    
    {{</tab>}}
{{</tabs>}}

## スタイル名
スタイル名は、スタイル ファミリー内のスタイルの名前です。


{{<tabs>}}

    {{<tab name = "ArcGIS ベースマップ スタイル">}}
    `/{style_name}` エンドポイントは、スタイルの JSON を Mapbox スタイルまたは ArcGIS Web マップとして返します。

    このエンドポイントを使用して、ArcGIS ベースマップのスタイル ファミリーに属するスタイルを取得します。

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/{style_name}
    ```

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/webmaps/arcgis/{style_name}
    ```
    `/self` リクエストを使用して、スタイルのプロパティやサポートされているパラメーターを取得します。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}/self
    ```

    ### 例
    ### リクエスト
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/navigation
    ```

    ### レスポンス

    ```JSON
    {
  "glyphs": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/resources/fonts/{fontstack}/{range}.pbf?token={{ACCESS_TOKEN}}",
  "layers": [
      {
          "id": "Land",
          "type": "fill",
          "source": "esri",
          "filter": [
              "in",
              "_symbol",
              0
          ],
          "minzoom": 0,
          "layout": {},
          "paint": {
              "fill-color": {
                  "stops": [
                      [
                          0,
                          "#dce0ca"
                      ],
                      [
                          12,
                          "#F5F1E6"
                      ],
                      [
                          15,
                          "#F2F1E8"
                      ],
                      [
                          18,
                          "#edeae5"
                      ]
                  ]
              }
          },
          "source-layer": "Land"
      },
      {
          "id": "Hillshade/Shadow Base/1",
          "type": "fill",
          "source": "hillshade",
          "filter": [
              "==",
              "_symbol",
              6
          ],
          "layout": {},
          "paint": {
              "fill-antialias": false,
              "fill-color": {
                  "stops": [
                      [
                          3,
                          "#b8b7ab"
                      ],
                      [
                          12,
                          "#EAE5DA"
                      ],
                      [
                          14,
                          "#EAE5DA"
                      ],
                      [
                          15,
                          "#ECEBE1"
                      ],
                      [
                          18,
                          "#edeae5"
                      ]
                  ]
              }
          },
          "source-layer": "Hillshade"
      }
    // More layers
  ],
  "sources": {
      "contours": {
          "type": "vector",
          "url": "https://basemaps.arcgis.com/arcgis/rest/services/World_Contours_v2/VectorTileServer",
          "tiles": [
              "https://basemaps.arcgis.com/arcgis/rest/services/World_Contours_v2/VectorTileServer/tile/{z}/{y}/{x}?token={{ACCESS_TOKEN}}"
          ]
      },
      "hillshade": {
          "type": "vector",
          "url": "https://basemaps.arcgis.com/arcgis/rest/services/World_Hillshade_v2/VectorTileServer",
          "tiles": [
              "https://basemaps.arcgis.com/arcgis/rest/services/World_Hillshade_v2/VectorTileServer/tile/{z}/{y}/{x}?token={{ACCESS_TOKEN}}"
          ]
      },
      "esri": {
          "type": "vector",
          "url": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer",
          "attribution": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
          "copyrightText": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
          "maxzoom": 16,
          "minzoom": 0,
          "tiles": [
              "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/tile/{z}/{y}/{x}.pbf?token={{ACCESS_TOKEN}}"
          ]
      }
  },
  "sprite": "https://cdn.arcgis.com/sharing/rest/content/items/659e7c1b1e374f6c8a89eefe17b23380/resources/styles/../sprites/sprite",
  "version": 8
}
    ```

    {{< callout type="info">}}
    **コード例** : このファミリーに含まれるすべてのスタイルを取得する方法については、[ArcGIS ベースマップのスタイルの表示](../arcgis-basemap-style/#コード例)をご覧ください。
    {{< /callout >}}

    {{< callout type="info">}}
    **ベスト プラクティス** 
    - **スタイルの取得** ： スタイルをコピーしたり、アイテムの `root.json` を使用したりするのではなく、必ず ベースマップ スタイル サービス エンドポイントからスタイルの JSON をリクエストしてください。これにより、常に最新バージョンを取得できるようになります。

    - **データ ソース** ： 基盤となるスタイルのデータ ソース（ベクター タイル サービスおよびマップ タイル サービス）に直接アクセスすることは推奨されません。スタイル JSON を使用してください。
    {{< /callout >}}


    

    {{</tab>}}

    {{<tab  name = "オープン ベースマップ スタイル">}}
    `/{style_name}` エンドポイントは、スタイルの JSON を Mapbox スタイルまたは ArcGIS Web マップとして返します。

    このエンドポイントを使用して、オープン ベースマップのスタイル ファミリーに属するスタイルを取得します。

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/{style_name}
    ```

    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/webmaps/open/{style_name}
    ```
    `/self` リクエストを使用して、スタイルのプロパティやサポートされているパラメーターを取得します。
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/{style_response}/{style_family}/{style_name}/self
    ```

    ### 例

    ### リクエスト
    ```
    https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/open/streets
    ```

    ### レスポンス
    ``` JSON
    {
    "glyphs": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/resources/fonts/{fontstack}/{range}.pbf?token={{ACCESS_TOKEN}}",
    "layers": [
        {
            "id": "Land",
            "type": "fill",
            "source": "esri",
            "filter": [
                "in",
                "_symbol",
                0
            ],
            "minzoom": 0,
            "layout": {},
            "paint": {
                "fill-color": {
                    "stops": [
                        [
                            0,
                            "#dce0ca"
                        ],
                        [
                            12,
                            "#F5F1E6"
                        ],
                        [
                            15,
                            "#F2F1E8"
                        ],
                        [
                            18,
                            "#edeae5"
                        ]
                    ]
                }
            },
            "source-layer": "Land"
        },
        {
            "id": "Hillshade/Shadow Base/1",
            "type": "fill",
            "source": "hillshade",
            "filter": [
                "==",
                "_symbol",
                6
            ],
            "layout": {},
            "paint": {
                "fill-antialias": false,
                "fill-color": {
                    "stops": [
                        [
                            3,
                            "#b8b7ab"
                        ],
                        [
                            12,
                            "#EAE5DA"
                        ],
                        [
                            14,
                            "#EAE5DA"
                        ],
                        [
                            15,
                            "#ECEBE1"
                        ],
                        [
                            18,
                            "#edeae5"
                        ]
                    ]
                }
            },
            "source-layer": "Hillshade"
        }
        // More layers
    ],
    "sources": {
        "contours": {
            "type": "vector",
            "url": "https://basemaps.arcgis.com/arcgis/rest/services/World_Contours_v2/VectorTileServer",
            "tiles": [
                "https://basemaps.arcgis.com/arcgis/rest/services/World_Contours_v2/VectorTileServer/tile/{z}/{y}/{x}?token={{ACCESS_TOKEN}}"
            ]
        },
        "hillshade": {
            "type": "vector",
            "url": "https://basemaps.arcgis.com/arcgis/rest/services/World_Hillshade_v2/VectorTileServer",
            "tiles": [
                "https://basemaps.arcgis.com/arcgis/rest/services/World_Hillshade_v2/VectorTileServer/tile/{z}/{y}/{x}?token={{ACCESS_TOKEN}}"
            ]
        },
        "esri": {
            "type": "vector",
            "url": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer",
            "attribution": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "copyrightText": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "maxzoom": 16,
            "minzoom": 0,
            "tiles": [
                "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/tile/{z}/{y}/{x}.pbf?token={{ACCESS_TOKEN}}"
            ]
        }
    },
    "sprite": "https://cdn.arcgis.com/sharing/rest/content/items/659e7c1b1e374f6c8a89eefe17b23380/resources/styles/../sprites/sprite",
    "version": 8
    }
    ```

    {{< callout type="info">}}
    **コード例** : このファミリーに含まれるすべてのスタイル名を確認するには、[オープン ベースマップのスタイルを表示](../open-basemap-styles/#コード例)に移動してください。
    {{< /callout >}}


    {{< callout type="info">}}
    **ベスト プラクティス** 
    - **スタイルの取得** : スタイルをコピーしたり、アイテムの `root.json` を使用したりするのではなく、必ず ベースマップ スタイル サービス エンドポイントからスタイルの JSON をリクエストしてください。これにより、常に最新バージョンを取得できるようになります。

    - データ ソース : 基盤となるスタイルのデータ ソース（ベクター タイル サービスおよびマップ タイル サービス）に直接アクセスすることは推奨されません。スタイル JSON を使用してください。
    {{< /callout >}}



    {{</tab>}}
{{</tabs>}}


{{< callout type="info">}}
**ArcGIS REST API** : スタイル名エンドポイントおよびデータ プロバイダーについて詳しく知りたい場合は、[ArcGIS Basemap Styles サービス](https://developers.arcgis.com/rest/basemap-styles/)をご覧ください。
{{< /callout >}}











