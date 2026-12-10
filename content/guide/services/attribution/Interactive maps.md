+++
title = "対話的マップ"
Weight=6
aliases = ["/Esri-and-data-attribution/"]
+++

出典：Mapping APIs and location services - [Esri and data attribution](https://developers.arcgis.com/documentation/esri-and-data-attribution/interactive-maps/)
 



 このトピックでは、インタラクティブな地図を表示するアプリケーションにおける、[Esri の帰属表示](#esri-の帰属表示)および[データの帰属表示](#データの帰属表示)に関する要件について説明します。

 <iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-basemap-styles-service-jsapi-4d74d4fa4758e0bc9a3d86b7a51c0d14.html">
 </iframe>    
 
<div style="text-align: center;">
<em>ArcGIS Basemap Styles サービスを使用したインタラクティブマップのクレジット表記例</em>
</div>

 ## Esri の帰属表示
 [Esri の帰属表示](https://developers.arcgis.com/documentation/glossary/esri-attribution/)とは、[ArcGIS APIs](https://developers.arcgis.com/documentation/glossary/arcgis-api/)、[SDKs](https://developers.arcgis.com/documentation/glossary/arcgis-maps-sdks/)、オープン ソース ライブラリー、[サービス](https://developers.arcgis.com/documentation/glossary/service/)、またはデータを利用する際に、***Powered by Esri*** というテキストを表示する要件のことです。多くの ArcGIS SDKs や Esri がサポートするプラグインでは自動的に表示されますが、自動表示されない場合は手動で表示する必要があります。




 ### 表示要件
 **要件**
 - テキストは、地図、アプリケーション、またはメニューやボタンからアクセスできるウィンドウ上に、はっきりと表示されなければなりません。
 - テキストは、他の UI 要素によって隠されたり、視認を妨げられたりしてはなりません。
 - テキストは、容易に見つけられるものでなければなりません。

 **推奨事項**
 - テキストをメイン アプリケーションの右下に配置してください。
 - Esri という単語には、[https://www.esri.com](https://www.esri.com/en-us/home) へのリンクを設定してください。
 - Esri のデータ帰属表示のデザインに従ってください。
    - Font family: `"Avenir Next W00","Helvetica Neue", Helvetica,Arial,sans-serif;`
    - Font color: `#323232` (100% opacity)
    - Background color: `#ffffff` (65% opacity)
    - Font size: 12px  以上

 {{< callout type="info" >}}
  コード例:
 ArcGIS Maps SDKs では、地図の右下に ***Powered by Esri*** というテキストが自動的に表示されます。Esri への追加の帰属表示は必要ありません。ただし、オープン ソースやサードパーティーのライブラリーを使用している場合は、手動でテキストを表示する必要がある場合があります。MapLibre GL JS、OpenLayers、または CesiumJS を使用する際にこのテキストを追加する方法については、[コード例](#コード例)をご覧ください。
 {{< /callout >}}

 ### 例
 インタラクティブな地図を含むアプリケーションにおいて、 Esri の帰属を表示する際の適切な例は以下の通りです。

| デフォルト | 結合 |
|----------|----------|
| ![Default](https://developers.arcgis.com/documentation/static/4cad585b8e572dda588fbd15c27364b6/74cfa/esri-attribution-map.png) | ![Joined](https://developers.arcgis.com/documentation/static/58d209dfdd97a842febc5cf537a3d860/74cfa/esri-attribution-map-2.png)

| コントロール内 | ポップアップ内 |
|----------|----------|
| ![In a control](https://developers.arcgis.com/documentation/static/82fd30195f302a50fe818827ae965a93/74cfa/esri-attribution-map-control.png) | ![In a pop-up ](https://developers.arcgis.com/documentation/static/9537943e4fa4881608a747c40341b9a7/74cfa/esri-attribution-popup.png)





 {{< callout type="info" >}}

 アプリケーションで地図を表示し、さらに [ArcGIS サービス](https://developers.arcgis.com/documentation/glossary/service/) を利用している場合でも、 *Powered by Esri*  というテキストを複数回表示する必要はありません。
 {{< /callout >}}

 ## データの帰属表示
  [データの帰属表示](https://developers.arcgis.com/documentation/glossary/data-attribution/)とは、ArcGIS ベースマップおよびデータ サービスのすべてのデータ ソース提供者の名称を表示するという要件のことです。これは、ほとんどの ArcGIS SDK および Esri がサポートするプラグインによって自動的に表示されますが、そうでない場合は手動で取得して表示する必要があります。

 データの帰属表示は、データへのアクセスに使用する API の種類にかかわらず必須です。たとえば、あらゆる ArcGIS Maps SDK、オープン ソース ライブラリー、またはサードパーティー API の使用に適用されます。

 アプリケーションで、以下のいずれかを含む地図を表示する場合は、データの帰属表示を含める必要があります。
 - [ArcGIS Basemap Styles service](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-styles-service/)、[ArcGIS Static Basemap Tiles service.](https://developers.arcgis.com/documentation/glossary/arcgis-static-basemap-tiles-service/)。
 - ベクター タイル サービス、マップ タイル サービス、画像サービスなどの ArcGIS [データ サービス](https://developers.arcgis.com/documentation/glossary/data-services/)。
 - ArcGIS [ホスト レイヤー](https://developers.arcgis.com/documentation/glossary/hosted-layer/)またはコンテンツ [アイテム](https://developers.arcgis.com/documentation/glossary/hosted-layer/)。
 - ArcGIS Online または ArcGIS Living Atlas 上の [ArcGIS サービス](https://developers.arcgis.com/documentation/glossary/service/)。
 - ArcGIS Enterprise 上の [ArcGIS サービス](https://developers.arcgis.com/documentation/glossary/service/)。

 ### 表示要件
  **要件**
 - 名称を、常に表示されるように、マップ上またはマップの下部に直接表示します。
 - マップ内のすべての ArcGIS [ベースマップ レイヤー](https://developers.arcgis.com/documentation/glossary/basemap-layer/)および[データ レイヤー](https://developers.arcgis.com/documentation/glossary/data-layer/)の名称を表示します。
 - マップからアクセスされるすべての ArcGIS サービス、[アイテム](https://developers.arcgis.com/documentation/glossary/item/)、およびその他のデータ ソースの名称を表示します。
 - 画面が小さいためすべての名称を表示できない場合、名称をすべて表示できる展開可能な UI を提供してください。
 - 他のロゴや視覚的要素によって名称が隠れないようにしてください。
 - データ ソースの提供元が変更される可能性があるため、名称を頻繁に確認してください。

 **推奨事項**
 - 名称をマップの下部に配置する。
 - 名称の先頭に`Sources: Name A, Name B...`を付記する。
 - ズーム レベルの変化に応じて名称を動的に表示する。
 - [アクセシビリティー ガイドライン](https://www.esri.com/ja-jp/legal/accessibility/accessibility-overview)に準拠したフォントと色を使用する。
 - Esri のデータの帰属表示デザインを採用する。
    - Font family: `"Avenir Next W00","Helvetica Neue", Helvetica,Arial,sans-serif;`
    - Font color: `#323232` (100% opacity)
    - Background color: `#ffffff` (65% opacity)
    - Font size: 12px or larger.

 以下は、複数のデータ ソース名を含む文字列の例です。<br>
  `Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community`

 {{< callout type="info" >}}
  ArcGIS Maps SDKs では、すべてのレイヤーのデータ ソース プロバイダー名が、マップの右下に自動的に表示されます。*追加のデータの帰属表示の記載は必要ありません*。ただし、オープン ソースやサードパーティーのライブラリーを使用している場合は、その名称を手動で取得して表示する必要があります。
 {{< /callout >}}


 ### サービスから帰属表示を取得

 ArcGIS サービスは、データ ソース プロバイダーの一覧を含むデータの帰属表示テキスト文字列を返します。サービスによっては、この文字列は `copyrightText` プロパティ、または（利用可能な場合は）`attribution` プロパティから取得できます。

 データの帰属表示テキストを取得する手順は次のとおりです。
 1. ArcGIS サービス エンド ポイントまたはメタデータに対してリクエストを送信します。
 2. `copyrightText` または `attribution` プロパティからテキストを取得します。ただし、ほとんどのサービスでは `copyrightText` のみがサポートされています。
 3. 取得したテキストをマップ上に表示します。

 {{< callout type="warning" >}}
 帰属表示は頻繁に変更されることがあります。データの帰属表示を手動でコピーしてアプリに貼り付ける場合は、アプリ内の情報が最新のものになっているか確認するため、サービスやアイテムを定期的に見直すようにしてください。
 {{< /callout >}}
 
 以下に、さまざまな ArcGIS サービスからデータの帰属表示を取得する方法の例を示します。

  


{{< tabs >}}

	{{< tab name="ベクター タイル サービス" >}}
  ベクター タイル サービスには、[ベースマップ スタイル サービス](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-styles-service/)、[ArcGIS ベクター タイル スタイル エディター](https://vtse.arcgis.com/)で作成されたカスタム[ベースマップ スタイル](https://developers.arcgis.com/documentation/glossary/basemap-style/)、および Esri が所有するその他の[ベクター タイル レイヤー](https://developers.arcgis.com/documentation/glossary/vector-tile-layer/)が含まれます。

  1. リクエスト<br>
      **Basemap styles service:**<br>
     
     ```{filename="cURL"}
     curl -X GET "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/streets?token=<ACCESS_TOKEN>"
     ```

     ```{filename="HTTP"}
      GET /arcgis/rest/services/styles/v2/styles/arcgis/streets?token=<ACCESS_TOKEN> HTTP/1.1
      Host: basemapstyles-api.arcgis.com

     ```
     
     <br>
  2. レスポンス<br>
  **Basemap styles service:**


     ```
      {
        "glyphs": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/resources/fonts/{fontstack}/{range}.pbf?token=...",
        "layers": [...],
        "sources": {
          "esri": {
            "attribution": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "copyrightText": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "maxzoom": 16,
            "minzoom": 0,
            ...
          }
        },
        "sprite": "https://cdn.arcgis.com/sharing/rest/content/items/de26a3cf4cc9451298ea173c4b324736/resources/styles/../sprites/sprite",
        "version": 8
      }
     ```

{{< /tab >}}



{{< tab name="マップ タイル サービス" >}}
マップ タイル サービスには、静的なベースマップ タイル サービス、画像ベースマップ、および Esri が所有するその他の[ホスト マップ タイル レイヤー](https://developers.arcgis.com/documentation/glossary/hosted-map-tile-layer/)が含まれます。
 
  1. リクエスト<br>
      **Static basemap tiles service:**<br>
     ```{filename="cURL"}
        curl -X GET "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation/static?token=<ACCESS_TOKEN>" \ -H 'Accept: application/json'
     ``` 


      ```{filename="HTTP"}
      GET /arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation/static?token=<ACCESS_TOKEN> HTTP/1.1
      Host: static-map-tiles-api.arcgis.com
      Accept: application/json
      ```
       
      **Imagery basemap:**<br>
      ```{filename="cURL"}
      curl -X GET "https://basemapstyles-api.arcgis.com/arcgis/rest/services/styles/v2/styles/arcgis/imagery?token=<ACCESS_TOKEN>"
      ```

      ```{filename="HTTP"}
      GET /arcgis/rest/services/styles/v2/styles/arcgis/imagery?token=<ACCESS_TOKEN> HTTP/1.1
      Host: basemapstyles-api.arcgis.com
      ```

  2. レスポンス<br>
      **Static basemap tiles service:**
      ```
      {
         "serviceDescription": "The static basemap tiles service gives you access to Esri's vector basemap styles as rasterized (.png) map tiles.",
         "mapName": "ArcGIS Navigation",
         "description": "This layer provides a detailed basemap for the world featuring a custom navigation map style.",
         "copyrightText": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
         "supportsDynamicLayers": false,
         "spatialReference": {
            "wkid": 102100,
            "latestWkid": 3857
         },
         ...
      }
      ```


      **Imagery basemap:**
      ```
      {
        "glyphs": "https://basemaps-api.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer/resources/fonts/{fontstack}/{range}.pbf?token=...",
        "layers": [...],
        "sources": {
          "10df2279f9684e4a9f6a7f08febac2a9": {
            "attribution": "Source: Esri, Vantor, GeoEye, Earthstar Geographics, CNES/Airbus DS, USDA, USGS, AeroGRID, IGN, and the GIS User Community",
            "copyrightText": "Source: Esri, Vantor, GeoEye, Earthstar Geographics, CNES/Airbus DS, USDA, USGS, AeroGRID, IGN, and the GIS User Community",
            "maxzoom": 23,
            "minzoom": 0,
            ...
          },
          "esri": {
            "attribution": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "copyrightText": "Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community",
            "maxzoom": 16,
            "minzoom": 0,
            ...
          }
        },
        "sprite": "https://cdn.arcgis.com/sharing/rest/content/items/30d6b8271e1849cd9c3042060001f425/resources/styles/../sprites/sprite",
        "version": 8
      }
      ```
      
{{< /tab >}}


{{< tab name="フィーチャ サービス" >}}
フィーチャ サービスには、[ArcGIS Living Atlas](https://livingatlas.arcgis.com/ja/home/) に含まれる Esri が所有するコンテンツ、および Esri が所有するその他の[フィーチャ レイヤー](https://developers.arcgis.com/documentation/glossary/feature-layer-client-side/)が含まれます。

1. リクエスト <br>
**フィーチャ レイヤー アイテム (パブリック):** <br>
    ```{filename="cURL"}
      curl -X GET "https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/USA_Counties_Generalized_Boundaries/FeatureServer?f=pjson"
    ```

    ```{filename="HTTP"}
      GET /P3ePLMYs2RVChkJx/arcgis/rest/services/USA_Counties_Generalized_Boundaries/FeatureServer?f=pjson HTTP/1.1
      Host: services.arcgis.com
    ```


 2. レスポンス <br>
 **フィーチャ レイヤー アイテム (パブリック):** <br>
    ```
      {
          "currentVersion": 11.2,
          "serviceItemId": "3c164274a80748dda926a046525da610",
          "serviceDescription": "This layer presents the counties (or county equivalents) of the United States in the 50 states and the District of Columbia. ",
          "hasVersionedData": false,
          "supportsDisconnectedEditing": false,
          "hasStaticData": false,
          "hasSharedDomains": false,
          "maxRecordCount": 2000,
          "supportedQueryFormats": "JSON",
          "supportsVCSProjection": false,
          "supportedExportFormats": "csv,shapefile,sqlite,geoPackage,filegdb,featureCollection,geojson,kml,excel",
          "supportedConvertFileFormats": "JSON,PBF",
          "supportedConvertContentFormats": "LayerEditCollection",
          "capabilities": "Query,Extract",
          "description": "...",
          "copyrightText": "Esri; U.S. Department of Commerce, Census Bureau; U.S. Department of Commerce (DOC), National Oceanic and Atmospheric Administration (NOAA), National Ocean Service (NOS), National Geodetic Survey (NGS)",
          ...
      }
    ```

{{< /tab >}}

{{< /tabs >}}
    <br>


### アイテムから帰属表示を取得
サービスから帰属表示が取得できない場合は、ArcGIS の[アイテム](https://developers.arcgis.com/documentation/glossary/item/) ページから帰属テキストを取得できます。

テキストを取得する手順は次のとおりです。

1. そのサービスが含まれている [ArcGIS ポータル](https://developers.arcgis.com/documentation/glossary/arcgis-portal/)にアクセスしてください。（例：[ArcGIS Online](https://www.arcgis.com/sharing/oauth2/authorize?client_id=arcgisonline&response_type=code&state=%7B%22portalUrl%22%3A%22https%3A%2F%2Fwww.arcgis.com%22%2C%22uid%22%3A%2203Lg-BQfh5vENGayBmeD95uwWmha7j8kvhtmPW60UgU%22%2C%22useLandingPage%22%3Atrue%2C%22clientId%22%3A%22arcgisonline%22%7D&expiration=20160&locale=ja&redirect_uri=https%3A%2F%2Fwww.arcgis.com%2Fhome%2Faccountswitcher-callback.html&force_login=true&redirectToUserOrgUrl=true&code_challenge=s6inKxUSmEzvJ-a8wnJyO12G_t2d7GFsvLnrPQ5wLuw&code_challenge_method=S256&display=default&hideCancel=true&showSignupOption=true&canHandleCrossOrgSignIn=true&signuptype=esri&allow_verification=true)）
2. ポータル内で項目を探すには、**検索**機能をご利用ください。*ヒント*：レイヤー タイプで絞り込むと、検索結果をさらに絞り込むことができます。
3. アイテム詳細ページで、**使用許諾**セクションのテキストを取得します。
4. アプリケーション内に適切なデータの帰属を表示してください。[コード例](#コード例)を参照してください。
 
以下は、米国国勢調査の「州」アイテムからデータの帰属テキストを取得する例です。

https://www.arcgis.com/home/item.html?id=e6f74a58bee742a2a040f80d99c36bb9

![USA States](https://developers.arcgis.com/documentation/static/d92b548cc1d6fec15ef1c421b15f72a7/5112c/usa-census-states-item.jpg)


 {{< callout type="warning" >}}
 帰属表示は頻繁に変更されることがあります。データの帰属表示を手動でコピーしてアプリに貼り付ける場合は、アプリ内の情報が最新のものになっていることを確認するため、サービスやアイテムを定期的に確認するようにしてください。
 {{< /callout >}}

 <br>

 ### 例
 地図上でデータの帰属を表示する際、以下のような例が適切です。



| デフォルト | 結合 |
|----------|----------|
| ![Default](https://developers.arcgis.com/documentation/static/3169a8d90e3cbf48198053698ddab5ba/74cfa/data-attribution-map-1.png) | ![Joined](https://developers.arcgis.com/documentation/static/6741d93d69e8db360b453708871f5fdc/74cfa/data-attribution-map-2.png)

| 折りたたみ | 展開 |
|----------|----------|
| ![Collapsed](https://developers.arcgis.com/documentation/static/67d4038a72911d46eb2fea1b55a8cc48/74cfa/data-attribution-map-collapsed.png) | ![Expanded](https://developers.arcgis.com/documentation/static/44287dff1a8ee5922470725e10b68f89/74cfa/data-attribution-map-expanded.png)

| メニューから | ポップアップから |
|----------|----------|
| ![From a menu](https://developers.arcgis.com/documentation/static/6847d789609abcdbda15df88e3caa1dd/74cfa/data-attribution-map-menu.png) | ![In a popup](https://developers.arcgis.com/documentation/static/2f79bc430c0fc78ff9f62d7c27f98ed3/74cfa/data-attribution-map-popup.png)



 ## コード例
 以下の例では、Esri の帰属表示とデータの帰属表示の両方を正しく表示する方法を示しています。必要な手順は、使用している API によって異なります。

 ### ベースマップ サービスを使用する地図に帰属を表示



 {{< tabs >}}
{{< tab name="ベースマップ スタイル サービス" >}}

### ArcGIS Maps SDK for JavaScript
ArcGIS Maps SDK for JavaScript では、Esri およびデータの帰属表示が自動的に表示されます。追加の帰属表示作業は必要ありません。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-basemap-styles-service-jsapi-4d74d4fa4758e0bc9a3d86b7a51c0d14.html">
 </iframe>    

```
 const map = new Map({
 basemap: "arcgis/navigation",
 });
```


### ArcGIS Maps SDKs for Native Apps
ArcGIS Maps SDK for Native Apps では、Esri およびデータの帰属表示が自動的に表示されます。帰属表示の追加作業は必要ありません。

![ArcGIS Maps SDKs for Native Apps](https://developers.arcgis.com/documentation/static/523c61532b1019f3559e84515d89f4c6/4cdf7/native-sdk-attribution.png)

- ArcGIS Maps SDK for .NET
```
        MainMapView.Map = new Map(BasemapStyle.ArcGISNavigation);
```

- ArcGIS Maps SDK for Kotlin
```
        ArcGISMap(BasemapStyle.ArcGISNavigation).apply {
            initialViewpoint = Viewpoint(latitude = 30.0, longitude = -80.0, scale = 100000000.0)
        }
```

- ArcGIS Maps SDK for Swift
```
        let map = Map(basemapStyle: .arcGISNavigation)
```

- ArcGIS Maps SDK for Java
```
        ArcGISMap map = new ArcGISMap(BasemapStyle.ARCGIS_NAVIGATION);
```

- ArcGIS Maps SDK for Qt
```
  m_map(new Map(BasemapStyle::ArcGISNavigation, this))
```

- ArcGIS Maps SDK for Flutter
```
    // Authenticate with an API key access token or user authentication
    // during app initialization to access a basemap style.
    // ArcGISEnvironment.apiKey = 'YOUR_ACCESS_TOKEN';
    ArcGISMap map = ArcGISMap.withBasemapStyle(BasemapStyle.arcGISNavigation);

    map.initialViewpoint = Viewpoint.withLatLongScale(
      latitude: 30.0,
      longitude: -80.0,
      scale: 100000000.0,
    );

    mapViewController.arcGISMap = map;
```

### Leaflet
Esri Leaflet プラグインは、Esri およびデータの帰属を自動的に表示します。追加で帰属表示を記載する作業は必要ありません。

 <iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-basemap-styles-service-esri-leaflet-e35ca1e6b7e8bf1decfd3d280576e70f.html">
 </iframe>    


```
      L.esri.Vector.vectorBasemapLayer(basemapEnum, {
        token: accessToken,
      }).addTo(map)
```


### MapLibre GL JS
MapLibre の ArcGIS プラグインは、ベースマップとフィーチャ レイヤーの両方に、Esri およびデータの帰属を自動的に表示します。追加の手順は一切必要ありません。



<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-maplibre-gl-js-f9fa36f3c4b24d70c334cd056c53dfef.html">
 </iframe>   


```
    const map = new maplibregl.Map({
      container: "map", // the id of the div element
      zoom: 1, // starting zoom
      center: [-10, 30], // starting location [longitude, latitude]
    })

    const basemapStyle = maplibreArcGIS.BasemapStyle.applyStyle(map, {
      style: 'arcgis/navigation',
      token: accessToken
    });
```

### OpenLayers
OpenLayers では、ベースマップのデータ帰属が表示されます。レイヤーのアイテムページから、Esri およびデータ帰属表示のテキストを手動で追加する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-openlayers-532b7fb1652296c331d228c8fb52374f.html">
 </iframe>   



```
        const source = map.getLayers().item(0).getSource()
        source.setAttributions(
          "Powered by <a href='https://www.esri.com/en-us/home' target='_blank'>Esri</a> | "
        )
```


### CesiumJS
CesiumJS では、ベースマップのデータ帰属が表示されます。レイヤーのアイテムページから、Esri および帰属表示のテキストを手動で追加する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-cesiumjs-b6ce1af6c0d1cf47f2bcb73b74e1e535.html">
 </iframe>   



```
      const poweredByEsri = new Cesium.Credit(
        "Powered by <a href='https://www.esri.com/en-us/home' target='_blank'>Esri</a>",
        true
      )
      viewer.creditDisplay.addStaticCredit(poweredByEsri)
```
{{< /tab >}}



{{< tab name="静的 ベースマップ タイル サービス" >}}


### ArcGIS Maps SDK for JavaScript
ArcGIS Maps SDK for JavaScript では、Esri およびデータの帰属が自動的に表示されます。帰属表示の追加作業は不要です。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-static-basemap-tiles-service-jsapi-e5685330640c1005218673c17cd9a550.html">
 </iframe>


```
      const basemapStyle = "arcgis/navigation";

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
```

### ArcGIS Maps SDKs for Native Apps
ArcGIS Maps SDK for Native Apps では、Esri およびデータの帰属が自動的に表示されます。帰属表示の記載に関する追加作業は不要です。


![ArcGIS Maps SDKs for Native Apps](https://developers.arcgis.com/documentation/static/7b229a6f983f0dd355f02ec817436d0e/4cdf7/native-sdk-static-basemap.png)


- ArcGIS Maps SDK for .NET
```
    string basemapEnum = "arcgis/navigation";
    Uri serviceUri = new Uri(
        $"https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/{basemapEnum}/static");
    ArcGISTiledLayer tileLayer = new ArcGISTiledLayer(serviceUri);
```

- ArcGIS Maps SDK for Kotlin
```
    val basemapEnum = "arcgis/navigation"
    val tiledLayer = ArcGISTiledLayer("https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/$basemapEnum/static")
```

- ArcGIS Maps SDK for Swift
```
        let basemapEnum = "arcgis/navigation"
        let serviceUrl = "https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/\(basemapEnum)/static"
        let tileLayer = ArcGISTiledLayer(url: URL(string: serviceUrl)!)
```

- ArcGIS Maps SDK for Qt
```
    // Define the QUrl to the static ArcGIS tiled map service.
    QUrl qUrlArcGISTiledLayer = QUrl("https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/arcgis/navigation/static");

    // Create a new ArcGIS tiled layer using the QUrl.
    ArcGISTiledLayer* arcgisTiledLayer = new ArcGISTiledLayer(qUrlArcGISTiledLayer, this);
```

 - ArcGIS Maps SDK for Flutter
 ```
    const basemapEnum = 'arcgis/navigation';
    final serviceURI = Uri.parse(
      'https://static-map-tiles-api.arcgis.com/arcgis/rest/services/static-basemap-tiles-service/v1/$basemapEnum/static',
    );
    final tileLayer = ArcGISTiledLayer.withUri(serviceURI);
 ```

### Leaflet
Esri Leaflet プラグインは、Esri およびデータの帰属を自動的に表示します。別途帰属表示の記載作業は必要ありません。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-static-basemap-tiles-service-leaflet-bbb50f82079d90428e636de28d0fcc05.html">
 </iframe>



```
      L.esri.Static.staticBasemapTileLayer("arcgis/navigation", {
        token: accessToken,
      }).addTo(map)
```


### MapLibre GL JS
MapLibre GL JS では、サービスのメタデータから copyrightText を取得し、その後に Esri およびデータの帰属表示テキストを、帰属表示コントロールに手動で表示する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-static-basemap-tiles-service-maplibre-ec6a870b61920d614d0b45ccd81dafc8.html">
 </iframe>



```
      fetch(`${baseUrl}/${basemapEnum}/static?token=${accessToken}`)
        .then((response) => response.json())
        .then((data) => {
          map._controls[0]._innerContainer.innerText +=
            " | Powered by Esri | " + data.copyrightText
        })
```

### OpenLayers
OpenLayers では、サービスのメタデータから copyrightText を取得し、その上で、Esri およびデータの帰属表示文を、帰属表示コントロールに手動で表示する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-static-basemap-tiles-service-openlayers-8a34efb9090d63bce40bf18500812371.html">
 </iframe>



```
      fetch(`${basemapURL}/${basemapId}/static?token=${accessToken}`)
        .then((response) => response.json())
        .then((data) => {
          tileLayer
            .getSource()
            .setAttributions(
              "Powered by <a href='https://www.esri.com/en-us/home' target='_blank'>Esri</a> | " +
                [data.copyrightText]
            )
        })
```

### CesiumJS
CesiumJS では、サービスのメタデータから `copyrightText` を取得し、その後に Esri およびデータの帰属表示を、帰属表示コントロールに手動で表示する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-static-basemap-tiles-service-cesiumjs-f2620f963c9bf2cde4a6f8d8ef5bb30b.html">
 </iframe>

 

```
      fetch(`${baseUrl}?token=${accessToken}`)
        .then((response) => response.json())
        .then((data) => {
          const basemapAttribution = new Cesium.Credit(
            data.copyrightText,
            false
          )
          viewer.creditDisplay.addStaticCredit(basemapAttribution)
        })
      const poweredByEsri = new Cesium.Credit(
        "Powered by <a href='https://www.esri.com/en-us/home' target='_blank'>Esri</a>",
        true
      )
      viewer.creditDisplay.addStaticCredit(poweredByEsri)
```
{{< /tab >}}

{{< /tabs >}}




### ベースマップおよびデータサービスを使用する地図に帰属を表示する
[ベースマップ](https://developers.arcgis.com/documentation/glossary/arcgis-basemap-services/)および[データ サービス](https://developers.arcgis.com/documentation/glossary/data-services/)を含むアプリケーションでは、マップ内のすべてのレイヤーおよびデータ ソースにデータの帰属を表示する必要があります。

### ArcGIS Maps SDK for JavaScript
ArcGIS Maps SDK for JavaScript では、ベースマップとフィーチャ レイヤーの両方に、Esri およびデータの帰属が自動的に表示されます。追加の作業は必要ありません。


<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-jsapi-efa8a65ab3fe61070ae09cca6d5f3df6.html">
 </iframe>

```
      const layer = new FeatureLayer({
        portalItem: {
          id: "e6f74a58bee742a2a040f80d99c36bb9",
        },
      })
      map.add(layer)
```

### ArcGIS Maps SDKs for Native Apps
ArcGIS Maps SDK for Native Apps では、ベースマップとフィーチャ レイヤーの両方に、Esri およびデータの帰属が自動的に表示されます。追加の作業は必要ありません。
![ArcGIS Maps SDKs for Native Apps](https://developers.arcgis.com/documentation/static/e7b1505e7d9d072c13c03ac4dfe23177/4cdf7/feature-service-sdks.png)


- ArcGIS Maps SDK for .NET
```
    PortalItem portalItem = await PortalItem.CreateAsync(portal, "e6f74a58bee742a2a040f80d99c36bb9");
    FeatureLayer layer = new FeatureLayer(portalItem, 0);
    Map.OperationalLayers.Add(layer);
```

- ArcGIS Maps SDK for Kotlin
```    val featureLayer = FeatureLayer.createWithItem(portalItem)
    return ArcGISMap(BasemapStyle.ArcGISLightGray).apply{
        initialViewpoint = Viewpoint(
            latitude = 38.02,
            longitude = -100.805,
            scale = 60000000.0
        )
        operationalLayers.add(featureLayer)
    }
```

- ArcGIS Maps SDK for Swift
```
   let layer = FeatureLayer(featureServiceItem: portalItem, layerID: 0)
   map.addOperationalLayer(layer)
```

- ArcGIS Maps SDK for Qt
```
    // Create a new portal item using the default constructor.
    Portal* portal = new Portal(this);

    // Define the QString item id for a portal item.
    const QString qStringItemId("e6f74a58bee742a2a040f80d99c36bb9");

    // Create a new portal item using the inputs of a portal and portal item id.
    PortalItem* portalItem = new PortalItem(portal, qStringItemId, this);

    // Create a new feature layer using the inputs of a portal item, and the service layer id (0).
    FeatureLayer* featureLayerParcels = new FeatureLayer(portalItem, 0, this);

    // Get the layer list model from the map's operational layers.
    LayerListModel* layerListModel = m_map->operationalLayers();

    // Add the feature layer to the layer list model.
    layerListModel->append(featureLayerParcels);
```

- ArcGIS Maps SDK for Flutter
```
    final item = PortalItem.withPortalAndItemId(
      portal: portal,
      itemId: 'e6f74a58bee742a2a040f80d99c36bb9',
    );

    FeatureLayer layer = FeatureLayer.withItem(item: item, layerId: 0);

    map.operationalLayers.add(layer);
```

### Leaflet
Esri Leaflet プラグインは、ベースマップとフィーチャ レイヤーの両方に、Esri およびデータの帰属を自動的に表示します。追加の設定は一切必要ありません。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-leaflet-7235563e0bb2194e609867f2b9d72c49.html">
 </iframe>



```
      L.esri
        .featureLayer({
          url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/USA%20States/FeatureServer/0",
          style: function (feature) {
            return {
              fillColor: "rgba(255, 211, 127, 0.6)",
              color: "rgba(110, 110, 110, 0.6)",
              weight: 1,
              fillOpacity: 0.6,
            }
          },
```

### MapLibre GL JS
MapLibre の ArcGIS プラグインは、ベースマップとフィーチャ レイヤーの両方に、Esri およびデータの帰属を自動的に表示します。追加の作業は必要ありません。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-maplibre-gl-js-f9fa36f3c4b24d70c334cd056c53dfef.html">
 </iframe>



```
      const parcels = await maplibreArcGIS.FeatureLayer.fromPortalItem('e6f74a58bee742a2a040f80d99c36bb9', {
        token: accessToken
      });
      parcels.addSourcesTo(map);
```


### OpenLayers
OpenLayers では、ベースマップのデータ帰属が表示されますが、レイヤーの[アイテム ページ](https://developers.arcgis.com/documentation/glossary/item-page/)から、Esri およびデータ帰属表示のテキストを手動で追加する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-openlayers-532b7fb1652296c331d228c8fb52374f.html">
 </iframe>



```
          source: new ol.source.Vector({
            format: new ol.format.GeoJSON(),
            url: `https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/USA%20States/FeatureServer/0/query?f=pgeojson&where=1=1&outFields=*&&returnGeometry=true`,
            attributions: [
              "Esri; U.S. Department of Commerce, Census Bureau; U.S. Department of Commerce (DOC), National Oceanic and Atmospheric Administration (NOAA), National Ocean Service (NOS), National Geodetic Survey (NGS)",
            ],
            // retrieved from https://www.arcgis.com/home/item.html?id=e6f74a58bee742a2a040f80d99c36bb9
          }),
```

### CesiumJS
CesiumJS では、ベースマップのデータ帰属が表示されますが、レイヤーの[アイテム ページ](https://developers.arcgis.com/documentation/glossary/item-page/)から、Esri およびデータ帰属表示のテキストを手動で追加する必要があります。

<iframe width="100%" height="400"
 src="https://developers.arcgis.com/documentation/demo-apps/code-basemap-attribution-examples-feature-service-cesiumjs-b6ce1af6c0d1cf47f2bcb73b74e1e535.html">
 </iframe>



```
          const data = Cesium.GeoJsonDataSource.load(response, {
            clampToGround: true,
            credit: new Cesium.Credit(
              "Esri; U.S. Department of Commerce, Census Bureau; U.S. Department of Commerce (DOC), National Oceanic and Atmospheric Administration (NOAA), National Ocean Service (NOS), National Geodetic Survey (NGS)",
              false
            ), // retrieved from https://www.arcgis.com/home/item.html?id=e6f74a58bee742a2a040f80d99c36bb9
          })
```



## リソース
**地図および位置情報サービス**<br>
 ベースマップ サービスに関する詳細については、以下をご覧ください。
- [Basemap Styles service の概要](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-basemap-styles-service/)
- [ Static Basemap Tiles service の概要](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-static-basemap-tiles-service/)
- [Basemap Styles service > ArcGIS basemap styles](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/arcgis-styles/)
- [Basemap Styles service > Open styles](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/open-styles/)
- [Static Basemap Tiles service > ArcGIS basemap styles](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/arcgis-styles-tiles/)
- [Static Basemap Tiles service > Open basemap styles](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/open-styles-tiles/)


**ポータルおよびデータサービス**<br>
フィーチャ サービス、ベクター タイル サービス、マップ タイル サービスなどのデータ サービスの使用方法に関する詳細については、以下をご覧ください。

- [データサービスの概要](https://developers.arcgis.com/documentation/portal-and-data-services/data-services/introduction/)
- [ホスト フィーチャ レイヤー アイテムおよびサービスの管理](https://developers.arcgis.com/documentation/portal-and-data-services/data-services/feature-services/item-and-service-properties/)
- [ホスト マップ タイル レイヤー アイテムおよびサービスの管理](https://developers.arcgis.com/documentation/portal-and-data-services/data-services/feature-services/item-and-service-properties/)
- [ホスト ベクター タイル レイヤー アイテムおよびサービスの管理](https://developers.arcgis.com/documentation/portal-and-data-services/data-services/vector-tile-services/item-properties/
)



