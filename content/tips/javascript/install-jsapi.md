+++
title = "インストール ガイド"
description = "ArcGIS Maps SDK for JavaScript ライブラリーのインストール方法を紹介します。"
weight = 2
aliases = ["/javascript/install-jsapi/"]
+++

JavaScript ライブラリーをインストールする前に[利用規約](https://apps.esrij.com/arcgis-dev/guide/img/install-jsapi/EULA.pdf)をご覧ください。
ArcGIS Maps SDK for JavaScript へのアクセスには、CDN ([Content Delivery Network](https://en.wikipedia.org/wiki/Content_delivery_network)) 上にホストされたバージョンを使用することをお勧めします。

```html
<script type="module" src="https://js.arcgis.com/5.2/"></script>
```

ただし、API のコピーを自分の Web サーバー上でローカルにホストしたい場合もあります。本ページでは Web サーバーに ArcGIS Maps SDK for JavaScript のローカル CDN をインストールして実行し、インターネットに接続していなくてもアクセスできるようにする方法について説明します。  
詳細については、[Can I host the ArcGIS CDN modules locally?](https://developers.arcgis.com/javascript/latest/faq/#can-i-host-the-arcgis-cdn-modules-locally) をご参照ください。

{{< callout >}}
ローカル CDN は、`https://www.example.com/javascript/5.2/` といった Web サーバー上でホストされている必要があります。`file://` 形式の URL 経由や、Web ブラウザーでファイルを直接開く方法では、このローカル CDN にアクセスすることはできません。
{{< /callout >}}


## システム要件
ローカル CDN をホストするには、以下の要件を満たすマシンが必要です。

1. 5 GB 以上の空きディスク容量
2. Web サーバー
3. テキスト エディター

ArcGIS Maps SDK for JavaScript ライブラリーおよびドキュメントのデフォルトのホスティング構成は HTTPS です。

- HTTPS では、Web サーバーに Web サーバー証明書を使用する必要があります。
- IIS には、以下の MIME タイプを登録する必要があります。
  | 拡張 | MIME タイプ | 説明 |
  | ---- | --------- | ---- |
  | `.ttf` | `application/octet-stream` | True Type フォント |
  | `.wasm` | `application/wasm` | [WebAssembly](https://webassembly.org/) |
  | `.woff` | `application/font-woff` | [Web Open Font Format](https://developer.mozilla.org/en-US/docs/Web/Guide/WOFF) |
  | `.woff2` | `application/font-woff2` | [WOFF File Format 2.0](https://www.w3.org/TR/WOFF2/) |
  | `.wsv` | `application/octet-stream` | SceneView の星の可視化に対応 |
  | `.ktx2` | `application/octet-stream` | SceneView の深宇宙の可視化に対応 |

- [Google: HTTPSが重要である理由](https://developers.google.com/web/fundamentals/security/encrypt-in-transit/why-https)
- [Google: サーバーで HTTPS を有効にする](https://support.google.com/webmasters/answer/6073543)


## ArcGIS Maps SDK for JavaScript ライブラリーのインストール
1. ArcGIS Maps SDK for JavaScript リファレンスの [Downloads and previous versions ページ](https://developers.arcgis.com/javascript/latest/downloads-and-previous-versions/)からダウンロードしたいバージョンの [API] ボタンをクリックします。  
※ バージョンによってはインストール方法が本手順とは異なる場合があります。詳しくはダウンロードしたフォルダーの install.html をご参照ください。

<img src="https://apps.esrij.com/arcgis-dev/guide/img/install-jsapi/downloadPage_520.png" width="1150px">

2. ダウンロードしたパッケージを解凍します。パッケージには `install` と `public` の 2 つのフォルダーが含まれています。  
`install` フォルダーにはライブラリーのインストール手順と関連ファイルが含まれています。`public` フォルダーには、ローカル CDN をホストするために必要なすべてのファイルが格納されています。
    - **Windows ユーザー向けの注意事項**  
    ファイル パスがオペレーティング システムで許可されている最大長を超える場合、解凍時に「Path Too Long (パスが長すぎます)」のエラーが発生することがあります。Windows のデフォルトの最大パス長は 260 文字です。この問題を解決するには、`7-zip.org` から入手できるファイル圧縮・解凍ソフトウェア `7-Zip` をご使用ください。

3. ローカル Web サーバーから `public` フォルダー内のコンテンツを配信します。基本的に、どの Web サーバーでも使用できます。以下では、一般的な Web サーバーのいくつかについて設定手順を説明します。

4. 必要に応じて、DNS エントリーを設定し、ネットワーク内で Web サイトにドメイン名を割り当てることができます。

ArcGIS Maps SDK for JavaScript のローカル CDN を Windows オペレーティング システムにインストールする場合と、Unix/Linux ベースのシステムにインストールする場合の手順は、基本的に同じです。


### Apache HTTP サーバー
ここでは、[Apache HTTP サーバー](https://httpd.apache.org/)上の `https://www.example.com/javascript/5.2/` (`/var/www/html/javascript/5.2`) に ArcGIS Maps SDK for JavaScript のローカル CDN をインストールします。ここで、`www.example.com` は、Web サイトの[完全修飾ドメイン名 (FQDN)](https://ja.wikipedia.org/wiki/Fully_Qualified_Domain_Name) と[トップ レベル ドメイン (TLD)](https://ja.wikipedia.org/wiki/Top-level_domain) を組み合わせたものです。

ArcGIS Maps SDK for JavaScript のローカル CDN は、すべてのファイルをまとめて Web サーバーのディレクトリーにコピーできます。
ダウンロードした ArcGIS Maps SDK for JavaScript の `/arcgis_js_v52_api/public/javascript/5.2/` フォルダーと、その中に含まれるすべてのファイルを Web サーバーのドキュメント ルートにコピーまたは移動します。
この例では、ファイルのコピー先は `/var/www/html/javascript/5.2/` です。


### インターネット インフォメーション サービス (IIS)
ここでは、Windows Server の[インターネット インフォメーション サービス (IIS)](https://www.iis.net) 上の `https://www.example.com/javascript/5.2/` (`C:\Inetpub\wwwroot\javascript\5.2\`)に ArcGIS Maps SDK for JavaScript のローカル CDN をインストールします。ここで、`www.example.com` は、Web サイトの[完全修飾ドメイン名 (FQDN)](https://ja.wikipedia.org/wiki/Fully_Qualified_Domain_Name) と[トップ レベル ドメイン (TLD)](https://ja.wikipedia.org/wiki/Top-level_domain) を組み合わせたものです。

ArcGIS Maps SDK for JavaScript のローカル CDN は、すべてのファイルをまとめて Web サーバーのディレクトリーにコピーできます。
ダウンロードした ArcGIS Maps SDK for JavaScript の `\arcgis_js_v52_api\public\javascript\5.2\` フォルダーと、その中に含まれるすべてのファイルを Web サーバーにコピーします。
この例では、ファイルのコピー先は `C:\Inetpub\wwwroot\javascript\5.2\` です。


## インストールのテスト
次のサンプルは、ダウンロード版の ArcGIS Maps SDK for JavaScript に含まれています。 ダウンロードした ArcGIS Maps SDK for JavaScript から `/arcgis_js_v51_api/javascript/5.2/` とそのすべてのコンテンツを Web サーバーにコピーした後、[サポート対象の Web ブラウザー](https://developers.arcgis.com/javascript/latest/system-requirements/)でアプリケーション  https://www.example.com/javascript/api/5.2/index.html を開くことで API をテストできます。

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Test local installation of ArcGIS Maps SDK for JavaScript</title>
    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }

      arcgis-map,
      arcgis-scene {
        position: absolute;
        inset: 0;
        opacity: 0;
        visibility: hidden;
        transition:
          opacity 400ms ease,
          visibility 400ms ease;
      }

      arcgis-map.visible,
      arcgis-scene.visible {
        opacity: 1;
        visibility: visible;
      }
    </style>
    <script id="offlineCDN" type="module" src="./index.js"></script>
    <script type="module">
      const [Basemap, VectorTileLayer] = await $arcgis.import([
        "@arcgis/core/Basemap.js",
        "@arcgis/core/layers/VectorTileLayer.js",
      ]);

      const map2d = document.querySelector("arcgis-map");
      const scene3d = document.querySelector("arcgis-scene");
      const toggleButtons = document.querySelectorAll("calcite-button");
      // ---------------------------------------------------------------
      // If you do not have public internet access, change the layer URL to
      // point to your own locally accessible cached service.
      // --------------------------------------------------------------------
      // Create a VectorTileLayer from a style URL
      // esri world vector tile service
      const mapBaseLayer = new VectorTileLayer({
        url: "https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer",
      });
      // Create a Basemap with the VectorTileLayer. The thumbnailUrl will be used for
      // the image in the Basemap Toggle component
      const customBasemap = new Basemap({
        baseLayers: [mapBaseLayer],
        title: "World Vector",
        id: "world-vector",
      });

      if (scene3d) {
        scene3d.addEventListener("arcgisViewReadyChange", () => {
          scene3d.map.basemap = customBasemap;
          scene3d.environment.lighting = {
            type: "sun",
            cameraTrackingEnabled: false,
          };
        });
        scene3d.constraints = {
          altitude: {
            // default: 4 times the planet's radius: 6,371 km
            max: 6371000 * 6,
          },
        };
      }

      if (map2d) {
        map2d.addEventListener("arcgisViewReadyChange", () => {
          map2d.map.basemap = customBasemap;
        });
      }

      if (toggleButtons) {
        for (const toggleButton of Array.from(toggleButtons)) {
          toggleButton.addEventListener("click", () => {
            map2d.classList.toggle("visible");
            scene3d.classList.toggle("visible");
          });
        }
      }

      const resourceChecks = [
        {
          id: "row1",
          description: "SceneView stars",
          resource: "wsv",
          path: "esri/views/3d/environment/resources/stars.wsv",
        },
        {
          id: "row2",
          description: "SceneView deep sky",
          resource: "ktx2",
          path: "esri/views/3d/environment/resources/milkyway-band.ktx2",
        },
        {
          id: "row3",
          description: "Basemap support",
          resource: "json",
          path: "esri/support/basemaps/t9n/messages.en.json",
        },
        {
          id: "row4",
          description: "Calcite Font",
          resource: "ttf",
          path: "esri/themes/base/icons/fonts/CalciteWebCoreIcons.ttf",
        },
        {
          id: "row5",
          description: "Calcite Font",
          resource: "woff",
          path: "esri/themes/base/icons/fonts/CalciteWebCoreIcons.woff",
        },
      ];

      const responseTypeResources = {
        basic: {
          href: "https://developer.mozilla.org/en-US/docs/Web/API/Response/type#basic",
          label: "Basic",
        },
        cors: {
          href: "https://developer.mozilla.org/en-US/docs/Web/API/Response/type#a_cors_response",
          label: "CORS",
        },
        error: {
          href: "https://developer.mozilla.org/en-US/docs/Web/API/Response/type#an_error_response",
          label: "Error",
        },
        opaque: {
          href: "https://developer.mozilla.org/en-US/docs/Web/API/Response/type#an_opaque_response",
          label: "Opaque",
        },
      };

      function createCell(text, id) {
        const cell = document.createElement("calcite-table-cell");
        if (id) {
          cell.id = id;
        }
        cell.textContent = text;
        return cell;
      }

      function createLink(text, href) {
        const link = document.createElement("a");
        link.href = href;
        link.textContent = text;
        return link;
      }

      function createResourceRow(table, resourceCheck) {
        const row = document.createElement("calcite-table-row");
        row.append(
          createCell(resourceCheck.description),
          createCell(resourceCheck.resource),
          createCell("Checking...", `${resourceCheck.id}:cola`),
          createCell("Checking...", `${resourceCheck.id}:colb`),
          createCell("Checking...", `${resourceCheck.id}:colc`),
        );
        table.append(row);
      }

      async function checkMimeType(offlineCDN, resourceCheck) {
        const url = `${offlineCDN}/${resourceCheck.path}`;
        const responseTypeCell = document.getElementById(`${resourceCheck.id}:cola`);
        const mimeTypeCell = document.getElementById(`${resourceCheck.id}:colb`);
        const statusCell = document.getElementById(`${resourceCheck.id}:colc`);
        if (!responseTypeCell || !mimeTypeCell || !statusCell) {
          return;
        }

        try {
          const response = await fetch(url);
          const mimeType = response.headers.get("Content-Type") || "Unknown content type";
          const responseType = response.type || "Unknown response type";

          const fileName = url.substring(url.lastIndexOf("/") + 1);
          if (response.ok && response.status === 200) {
            const responseTypeLink = responseTypeResources[responseType];
            if (responseTypeLink) {
              responseTypeCell.replaceChildren(createLink(responseTypeLink.label, responseTypeLink.href));
            } else {
              responseTypeCell.textContent = responseType;
            }

            mimeTypeCell.replaceChildren(
              createLink(mimeType, "https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types/Common_types"),
            );

            const fileCode = document.createElement("code");
            fileCode.textContent = fileName;
            statusCell.replaceChildren("OK - (", fileCode, ")");
          } else {
            statusCell.replaceChildren(`HTTP error ${response.status} for `, createLink(url, url));
            alert("Problem accessing " + url);
          }
        } catch (error) {
          statusCell.replaceChildren("BAD: ", createLink(url, url));
          console.error(error);
        }
      }

      const offlineCDNSource = document.getElementById("offlineCDN")?.src;
      if (!offlineCDNSource) {
        throw new Error("The #offlineCDN script tag must include a valid src.");
      }

      const offlineCDN = offlineCDNSource.replace(/\/index\.js$/, "");
      const mimeTypeTables = [document.getElementById("mimeTypeTable2D"), document.getElementById("mimeTypeTable3D")];
      if (mimeTypeTables.length !== 2) {
        throw new Error("The MIME type table was not found.");
      }

      for (const mimeTypeTable of mimeTypeTables) {
        for (const resourceCheck of resourceChecks) {
          createResourceRow(mimeTypeTable, resourceCheck);
          const mimeTypePromises = resourceChecks.map((resourceCheck) => checkMimeType(offlineCDN, resourceCheck));
          await Promise.all(mimeTypePromises);
        }
      }
    </script>
  </head>
  <body>
    <arcgis-scene
      basemap="gray-3d"
      ground="world-elevation"
      camera-fov="90"
      camera-position="-101.17, 20.76793656, 28908164"
      camera-heading="0.00"
      camera-tilt="0.5"
      class="visible"
    >
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
      <calcite-button slot="top-left" appearance="outline-fill" kind="neutral" alignment="start">2D</calcite-button>
      <calcite-panel slot="bottom-left" class="menu" scale="m" heading="MIME/type resources">
        <calcite-table id="mimeTypeTable3D" class="mimeTypeTables" caption="MIME/type resources" scale="s" bordered>
          <calcite-table-row slot="table-header">
            <calcite-table-header heading="Description"></calcite-table-header>
            <calcite-table-header heading="Resource"></calcite-table-header>
            <calcite-table-header heading="Response Type"></calcite-table-header>
            <calcite-table-header heading="Mime/Type"></calcite-table-header>
            <calcite-table-header heading="Status"></calcite-table-header>
          </calcite-table-row>
        </calcite-table>
      </calcite-panel>
    </arcgis-scene>

    <arcgis-map basemap="topo-vector">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
      <calcite-button slot="top-left" appearance="outline-fill" kind="neutral" alignment="start">3D</calcite-button>
      <calcite-panel slot="bottom-left" class="menu" scale="m" heading="MIME/type resources">
        <calcite-table id="mimeTypeTable2D" class="mimeTypeTables" caption="MIME/type resources" scale="s" bordered>
          <calcite-table-row slot="table-header">
            <calcite-table-header heading="Description"></calcite-table-header>
            <calcite-table-header heading="Resource"></calcite-table-header>
            <calcite-table-header heading="Response Type"></calcite-table-header>
            <calcite-table-header heading="Mime/Type"></calcite-table-header>
            <calcite-table-header heading="Status"></calcite-table-header>
          </calcite-table-row>
        </calcite-table>
      </calcite-panel>
    </arcgis-map>
  </body>
</html>
```
以下のスクリーンショットのような結果が表示されます。`メジャー.マイナー` は `5.2` です。
<img src="https://apps.esrij.com/arcgis-dev/guide/img/install-jsapi/api-install-verification_520.avif" width="1150px">

一部の組織では、厳格なセキュリティ ポリシーにより、コンピューターからインターネットへのアクセスが制限されています。
サービスを公開した後、以下のコード スニペットを使用することで、インターネット接続がない環境でもローカル CDN が正常に動作していることを確認できます。

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Test local installation of ArcGIS Maps SDK for JavaScript</title>
    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>
    <script type="module" src="./index.js"></script>
    <script type="module">
      const [Basemap, MapImageLayer] = await $arcgis.import([
        "@arcgis/core/Basemap.js",
        "@arcgis/core/layers/MapImageLayer.js",
      ]);
      // --------------------------------------------------------------------
      // If you do not have public internet access, change the layer URL to
      // point to your own locally accessible cached service.
      // --------------------------------------------------------------------
      // Create a VectorTileLayer from a style URL
      // esri world vector tile service
      const mapBaseLayer = new MapImageLayer({
        url: "https://dev01234.domain.com/server/rest/services/SampleWorldCities/MapServer",
      });
      // Create a Basemap with the VectorTileLayer. The thumbnailUrl will be used for
      // the image in the Basemap Toggle component
      const customBasemap = new Basemap({
        baseLayers: [mapBaseLayer],
        title: "World Vector",
        id: "world-vector",
      });

      // Get the Scene component and set the map
      const viewElement = document.querySelector("arcgis-map");
      viewElement.addEventListener("arcgisViewReadyChange", () => {
        viewElement.map.basemap = customBasemap;
      });

      await Promise.all([
        checkMimeType("./esri/views/3d/environment/resources/stars.wsv", "wsv mimetype", "status-wsv"),
        checkMimeType("./esri/support/basemaps/t9n/messages.en.json", "json mimetype", "status-json"),
        checkMimeType("./esri/themes/base/icons/fonts/CalciteWebCoreIcons.ttf", "ttf mimetype", "status-ttf"),
        checkMimeType("./esri/themes/base/icons/fonts/CalciteWebCoreIcons.woff", "woff mimetype", "status-woff"),
      ]);

      async function checkMimeType(url, desc, statusCellId) {
        const statusCell = document.getElementById(statusCellId);
        try {
          const response = await fetch(url, { method: "HEAD" });

          if (response.ok) {
            statusCell.innerText = response.status === 200 ? "OK" : `OK (status: ${response.status})`;
          } else {
            statusCell.innerHTML = `HTTP error ${response.status} for <a href="${url}">${url}</a>`;
            alert("Problem accessing " + desc);
          }
        } catch (error) {
          statusCell.innerHTML = `BAD: <a href="${url}">${url}</a>`;
        }
      }
    </script>
  </head>
  <body>
    <arcgis-map basemap="streets">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
      <calcite-panel slot="top-left" class="menu" scale="l" heading="MIME/type resources">
        <calcite-table caption="MIME/type resources" scale="l" bordered>
          <calcite-table-row slot="table-header">
            <calcite-table-header heading="Resource"></calcite-table-header>
            <calcite-table-header heading="Status"></calcite-table-header>
          </calcite-table-row>
          <calcite-table-row>
            <calcite-table-cell>wsv mimetype</calcite-table-cell>
            <calcite-table-cell id="status-wsv">Checking…</calcite-table-cell>
          </calcite-table-row>
          <calcite-table-row>
            <calcite-table-cell>json mimetype</calcite-table-cell>
            <calcite-table-cell id="status-json">Checking…</calcite-table-cell>
          </calcite-table-row>
          <calcite-table-row>
            <calcite-table-cell>ttf mimetype</calcite-table-cell>
            <calcite-table-cell id="status-ttf">Checking…</calcite-table-cell>
          </calcite-table-row>
          <calcite-table-row>
            <calcite-table-cell>woff mimetype</calcite-table-cell>
            <calcite-table-cell id="status-woff">Checking…</calcite-table-cell>
          </calcite-table-row>
        </calcite-table>
      </calcite-panel>
    </arcgis-map>
  </body>
</html>
```

## リリース詳細
```json
{
  "version": "5.2.12",
  "builddate": "Friday, Dec 4, 2026, 07:28:17 PST",
  "branch": "5.2-release",
  "commit": "64d01ace8f321b1dbbe82bd0e40d5988e7d7e536",
  "pnpm": "11.28.5",
  "node": "v24.22.1",
  "api": {
    "calciteVersion": "5.2.2",
    "packages": "ai-components, charts-components, coding-components, common-components, core, embeddable-components, map-components, portal-components",
    "version": "5.2.12",
    "builddate": "Thursday, Dec 3, 2026, 17:15:25 PST",
    "branch": "5.2-release",
    "commit": "a8d9605921625910a5c81fef6171fed655048cac",
    "coreCalciteVersion": "5.2.2",
    "coreArcGisHtmlSanitizer": "4.2.0",
    "coreArcadeVersion": "1.39.0"
  }
}
```