+++
title = "マップなし"
Weight=8
aliases = ["/No-map/"]
+++

出典：Mapping APIs and location services - [Esri and data attribution](https://developers.arcgis.com/documentation/esri-and-data-attribution/no-map/)



このトピックでは、地図を表示しないものの、Esri の技術を使用しているアプリケーションに対する、[Esri の帰属表示](#esri-帰属表示)およびデータ帰属表示の要件について説明します。

![static maps](https://developers.arcgis.com/documentation/static/no-map-306e584c535a983d6e54edc54f91522d.png)

<div style="text-align: center;">
<em>地図を表示せずに ArcGIS ジオコーディング サービスを利用するアプリケーションの帰属表示例</em>
</div>


## Esri 帰属表示
[Esri の帰属表示](https://developers.arcgis.com/documentation/glossary/esri-attribution/)とは、ArcGIS の製品、サービス、SDK、API、またはデータを使用する際に、*Powered by Esri* というテキストを表示しなければならないという要件のことです。地図は表示されないため、ラベル、フッター、コントロール、ポップアップなどの UI 要素に、手動で帰属表示を追加する必要があります。


### 表示要件
**要件**

- テキストは、アプリケーション内、またはメニューやボタンからアクセスできるウィンドウ内に、はっきりと表示されなければなりません。
- テキストは、他のUI 要素によって隠されたり、視認が妨げられたりしてはなりません。
- テキストは、容易に見つけられるものでなければなりません。

**推奨事項**
- Esri という単語には、[https://www.esri.com](https://www.esri.com/en-us/home) へのリンクを設定してください。
- Esri のデータ帰属表示ガイドラインに従ってください。
     - Font family: "Avenir Next W00","Helvetica Neue", Helvetica,Arial,sans-serif;
     - Font color: #323232 (100% opacity)
     - Background color: #ffffff (65% opacity)
     - Font size: 12px or larger.


### 例

地図を含まないアプリケーションにおいて、Esri の帰属を表示する際の適切な例は以下の通りです。



| コントロール内 | アプリ内 |
|----------|----------|
| ![In a control](https://developers.arcgis.com/documentation/static/875808cf46c4a84a64fd75463554b9c8/74cfa/esri-attribution-no-map-control.png) | ![In the app](https://developers.arcgis.com/documentation/static/f732db2769f3716f0580519c77a63fda/74cfa/esri-attribution-no-map-app.png)


|メニューから| ボタンから |
|----------|----------|
| ![From a menu](https://developers.arcgis.com/documentation/static/7fbd7382e1525f6fa3cd01ae1bffd0f3/74cfa/esri-attribution-menu.png) | ![From a button](https://developers.arcgis.com/documentation/static/9a660ff869e63624002c38019b5e90f5/74cfa/esri-attribution-button.png)


## コード例
以下の例では、地図を表示しないアプリケーションで Esri の帰属を正しく表示する方法を示しています。必要な手順は、使用している API によって異なります。

### 地図を使用しない場合の帰属表示

### ArcGIS REST JS
この例では、[`suggest()`](https://developers.arcgis.com/arcgis-rest-js/api-reference/arcgis-rest-geocoding/suggest/) のオートサジェスト機能を使用しています。Esri の帰属表示を行うには、コントロールに「Results powered by Esri」というテキストを手動で追加してください。

![](https://developers.arcgis.com/documentation/f83e60b2502d335ed56c18aef6ca12ce/results-powered-by-esri.gif)



```
              const div = document.createElement("div")
              div.textContent = "Results powered by Esri"
              div.className = "esri-attribution"
              suggestionsList.appendChild(div)
```