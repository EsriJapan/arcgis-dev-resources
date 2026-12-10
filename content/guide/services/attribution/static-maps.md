+++
title = "静的マップ"
Weight=7
aliases = ["/stati-maps/"]
+++

出典：Mapping APIs and location services - [Esri and data attribution](https://developers.arcgis.com/documentation/esri-and-data-attribution/static-maps/)


このトピックでは、[静的な地図](https://developers.arcgis.com/documentation/glossary/static-map/)を表示するアプリケーションに関する、[Esri の帰属表示](#esri-の帰属表示)および[データの帰属表示](#データの帰属表示)の要件について説明します。
![static maps](https://developers.arcgis.com/documentation/static/static-map-1024x430-4303c38e90288f264893fc010ae80041.png)

<div style="text-align: center;">
<em>ArcGIS Static Maps サービスの静的地図に関するクレジット表記の例</em>
</div>

## Esri の帰属表示

[Esri の帰属表示](https://developers.arcgis.com/documentation/glossary/esri-attribution/)とは、静的マップ上またはその付近に *Powered by Esri* というテキストを表示する要件のことです。このテキストは、[ArcGIS Static Maps service](https://developers.arcgis.com/rest/static-maps/) から生成された静的マップには自動的に埋め込まれますが、それ以外の場合は手動で追加する必要があります。



 ### 表示要件

 **要件**
- 画像のサイズや UI 上の制約により、*Powered by Esri* というテキストを完全に表示できない場合は、データ帰属表示の一部として、あるいは単独で、少なくとも Esri という単語を表示する必要があります。
- このテキストは、他のUI 要素によって隠れたり、遮られたりしてはなりません。
- このテキストは、容易に確認できるものでなければなりません。

**推奨事項**
- テキストをアプリケーションの右下に配置します。
- Esri のデータ帰属表示のデザインを使用します。
    - Font family: "Avenir Next W00","Helvetica Neue", Helvetica,Arial,sans-serif;
    - Font color: #323232 (100% opacity)
    - Background color: #ffffff (65% opacity)

{{< callout type="info" >}}
ArcGIS Static Maps サービスを使用する場合、デフォルトでは地図画像に Esri の帰属が表示されます。帰属表示がはっきりと確認できる状態で画像が表示されている場合は、追加の Esri の帰属表示の記載は不要です。
 {{< /callout >}}
<br>

 ### 例
 以下は、ArcGIS Static Maps サービスからの静的地図画像を含むアプリケーションにおいて、Esri の帰属を表示する際の適切な例です。

 | デフォルト (`attribution=auto`) | 帰属無し (`attribution=none`) |
|-----------------------------|--------------------------------------|
| ![](https://developers.arcgis.com/documentation/static/47f337ba3e6c153da9e9561073e999ff/67cb7/esri-attribution-static-map-2.jpg) | ![](https://developers.arcgis.com/documentation/static/a81713faf6a3b88fb6b6eec287be7699/41099/esri-attribution-static-map-1.jpg)



## データの帰属表示
### 表示要件
[データの帰属表示](https://developers.arcgis.com/documentation/glossary/data-attribution/)とは、ArcGIS ベースマップのすべてのデータ ソース提供者の名称を、静的マップ上またはその付近に表示する要件のことです。これは、ArcGIS Static Maps サービスから生成される静的マップには自動的に埋め込まれますが、`attribution=none` が指定されている場合は、以下の表示要件に従ってデータ帰属表示を取得し、手動で追加する必要があります。

**要件**
- 名前は、地図の近く、アクセスしやすいUI 内、またはアプリケーション内の帰属表示/帰属ページ、法的情報セクション、フッターテキストなど、アクセスしやすい場所に表示してください。
- 小さな画面ではすべての名前を表示できない場合は、名前をすべて表示できる展開可能なUI を提供してください。
- 他のロゴや視覚的要素で名前を隠さないでください。
- データ ソースの提供元が変更される可能性があるため、名前を頻繁に確認してください。

**推奨事項**
- 可能な場合は、名称をマップの下部に配置してください。
- 名称の先頭に `Sources: Name A, Name B... `または `Images on this application are sourced from Name A, Name B...`と付記してください。
- [アクセシビリティー ガイドライン](https://www.esri.com/ja-jp/legal/accessibility/accessibility-overview)に準拠したフォントと色を使用してください。
- Esri のデータ帰属表示デザインを使用してください。
   
   - Font family: "Avenir Next W00","Helvetica Neue", Helvetica,Arial,sans-serif;
   - Font color: #323232 (100% opacity)
   - Background color: #ffffff (65% opacity)  
   - Font size: 12px or larger.

以下は、複数のデータ ソース名を含む文字列の例です：<br>
`Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community`

{{< callout type="info" >}}
ArcGIS Static Maps サービスを使用する場合、デフォルトではデータの帰属表示が地図画像に埋め込まれます。`attribution=none` が設定されている場合、データの帰属表示は画像に含まれません。この場合、[`/attribution`](https://developers.arcgis.com/rest/static-maps/basemap-style-attribution-get/) エンドポイントから手動で取得し、上記の要件に従って表示する必要があります。
 {{< /callout >}}

 ### サービスから帰属表示を取得する

  ArcGIS Static Maps サービスからデータの帰属表示テキストを取得する手順は次のとおりです。

1. ArcGIS Static Maps サービスの [`/attribution`](https://developers.arcgis.com/rest/static-maps/basemap-style-attribution-get/) エンドポイントに対してリクエストを送信します。
2. 上記の[要件](#表示要件-1)に従って、取得した帰属表示テキストをアプリケーションに表示します。

{{< callout type="warning" >}}
帰属表示は頻繁に変更されることがあります。データの帰属表示を手動でコピーしてアプリに貼り付ける場合は、アプリ内の情報が最新のものになっていることを確認するため、サービスやアイテムを定期的に確認するようにしてください。
 {{< /callout >}}

 以下は、Static Maps サービスからデータの帰属表示を取得する方法の例です。


{{< tabs >}}

	{{< tab name="cURL" >}}
```
curl -X GET "https://static-maps-api.arcgis.com/arcgis/rest/services/static-maps-service/v1/static-maps/arcgis/navigation/attribution?token=<ACCESS_TOKEN>" \
  -H 'Accept: application/json'
```
{{< /tab >}}

	{{< tab name="HTTP" >}}
  ```
GET /arcgis/rest/services/static-maps-service/v1/static-maps/arcgis/navigation/attribution?token=<ACCESS_TOKEN> HTTP/1.1
Host: static-maps-api.arcgis.com
Accept: application/json
  ```
{{< /tab >}}

{{< /tabs >}}

### 例
以下は、静的マップに関連するデータの帰属を表示する際の適切な例です。

| デフォルト (ライト) | ダーク |
|----------|----------|
| ![Default](https://developers.arcgis.com/documentation/static/c7189703ddc959cbcf8b2375a7cd1537/41099/data-attribution-static-map-default.jpg) | ![ Dark](https://developers.arcgis.com/documentation/static/dad9fde32bd39d84f34343a4d671d0d4/41099/data-attribution-static-map-dark.jpg)

| マップの下 | 折りたたみ/展開 |
|----------|----------|
| ![Below the map](https://developers.arcgis.com/documentation/static/57a06dfd6752f05deadfdabfe2e56f73/01e7c/data-attribution-static-map-bottom.png) | ![Collapsed/Expanded ](https://developers.arcgis.com/documentation/c2e3bbe00e7536a0d888226324f3e0ac/data-attribution-static-map-expandable.gif)

| Web サイトのフッター|   |
|----------|----------|
| ![Website footer](https://developers.arcgis.com/documentation/static/323973cc485e1ff43960a380770920b1/ae953/data-attribution-footer.png) |



## コード例
以下の例では、Esri の帰属表示とデータの帰属表示の両方を正しく表示する方法を示しています。必要な手順は、使用している API によって異なります。


### 静的マップの帰属表示

この例では、ArcGIS Static Maps サービスを使用した場合のデフォルトの帰属表示の動作を示しています。このサービスは、Esri およびデータの適切な帰属表示が埋め込まれた静的マップを返します。


### ステップ
1. ベースマップのスタイル、位置、シンボルなど、必要なパラメータを指定して、ArcGIS Static Maps サービス エンドポイントにリクエストを送信します。
2. アプリケーションや Web サイトで静的マップを表示します。

![](https://apps.esrij.com/arcgis-dev/guide/img/esri_and_date_attribution_steps.png)



```
    <script>
      const basemapStyle = "arcgis/imagery";
      const accessToken = "YOUR_ACCESS_TOKEN";

      const lat = 34.0567;
      const lon = -117.1956;

      const img = document.getElementById("mapImage");

      fetch(
        `https://static-maps-api.arcgis.com/arcgis/rest/services/static-maps-service/v1/static-maps/${basemapStyle}/with-point?x=${lon}&y=${lat}&symbolStyle=pin&width=700&height=300`,
        {
          headers: {
            Authorization: `Bearer ${accessToken}`,
          },
        }
      )
        .then((response) => response.blob())
        .then((blob) => {
          img.src = URL.createObjectURL(blob);
        });
    </script>
```


### 静的マップのデータ帰属表示を取得
この例では、ArcGIS Static Maps サービスを使用する際の手動による帰属情報の処理方法を示しています。静的マップ画像に帰属情報を含めたくない場合は、リクエストで `attribution=none` を指定してください。画像には Esri の帰属テキストのみが表示されます。その場合、[`/attribution`](https://developers.arcgis.com/rest/static-maps/basemap-style-attribution-get/) エンドポイントからデータ帰属情報を手動で取得し、静的マップ画像とともにアプリケーションの UI 上に表示する必要があります。データ帰属情報の適切な表示例については、[データの帰属表示の例](#例-1)を参照してください。

### ステップ
1. ベースマップのスタイル、場所、シンボルなど、必要なパラメータを指定して、ArcGIS Static Maps サービスエンドポイントにリクエストを送信します。
2. クエリーまたはボディーのパラメーターで `attribution=none` を設定すると、返される静的地図からデータ帰属表示を除外できます。
3. ArcGIS Static Maps サービスの [`/attribution`](https://developers.arcgis.com/rest/static-maps/basemap-style-attribution-get/) エンドポイントにリクエストを送信し、データ帰属表示を JSON 形式で取得します。
4. [表示要件](#表示要件-1)に従って、取得したデータ帰属表示をアプリケーションまたは Web サイトに表示します。

![](https://apps.esrij.com/arcgis-dev/guide/img/esri_and_date_attribution_steps.png)



```
    <script>
      const basemapStyle = "arcgis/imagery";
      const accessToken = "YOUR_ACCESS_TOKEN";
      const attributionDiv = document.getElementById("attribution");
      const lat = 34.0567;
      const lon = -117.1956;

      fetch(
        `https://static-maps-api.arcgis.com/arcgis/rest/services/static-maps-service/v1/static-maps/${basemapStyle}/with-point?x=${lon}&y=${lat}&symbolStyle=pin&width=700&height=300&attribution=none`,
        {
          headers: {
            Authorization: `Bearer ${accessToken}`,
          },
        }
      )
        .then((response) => response.blob())
        .then((blob) => {
          document.getElementById("mapImage").src = URL.createObjectURL(blob);
        });

      async function loadAttribution() {
        const res = await fetch(
          `https://static-maps-api.arcgis.com/arcgis/rest/services/static-maps-service/v1/static-maps/${basemapStyle}/attribution?token=${accessToken}`
        );
        const data = await res.json();

        attributionDiv.innerHTML = data.attribution;
        attributionDiv.style.display = "block";
      }

      loadAttribution();
    </script>
```

## リソース
**地図および位置情報サービス**

静的マップの詳細については、以下をご覧ください。
- [静的マップの概要](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/)
- [ポイントを表示するマップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/map-with-a-point/)
- [複数のポイントを表示するマップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/map-with-multiple-points/)
- [ポリラインを表示するマップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/map-with-a-polyline/)
- [ポリゴンを表示するマップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/map-with-a-polygon/)
- [複数のジオメトリーを表示するマップ](https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/static-maps/map-with-multiple-geometries/)