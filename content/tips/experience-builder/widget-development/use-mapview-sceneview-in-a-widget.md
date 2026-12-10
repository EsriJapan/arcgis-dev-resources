+++
title = "ウィジェットでのマップ ビューとシーン ビューの使用"
description = "カスタム ウィジェットでマップ ビューとシーン ビューを使用する方法について紹介します。"
weight = 10
aliases = ["/use-mapview-sceneview-in-a-widget/"]
+++
出典：ArcGIS Experience Builder - Guide - [Use MapView and SceneView in a widget](https://developers.arcgis.com/experience-builder/guide/use-mapview-sceneview-in-a-widget/)

[ArcGIS Experience Builder](https://www.esrij.com/products/arcgis-experience-builder/) の以前のリリースでは、カスタム ウィジェットの開発者は、基盤となるマップ ビューへのアクセスに [`JimuMapView.view`](https://developers.arcgis.com/experience-builder/api-reference/jimu-arcgis/JimuMapView/#mapComponent) プロパティを使用していました。[ArcGIS Maps SDK for JavaScript](https://www.esrij.com/products/arcgis-maps-sdk-for-javascript/) の Web コンポーネントへの移行に伴い、Experience Builder でマップ ビューにアクセスするためには、非推奨となった `JimuMapView.view` に依存する代わりに、新しいパターンとして、[`arcgis-map`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/) または [`arcgis-scene`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-scene/) によってサポートされる `JimuMapView.mapComponent` を使用することになりました。

このトピックでは、カスタム ウィジェットにおいて、マップ ビュー、レイヤー、テーブルを選択・利用するための推奨パターンについて説明します。

{{< callout type="error" icon="exclamation-circle" >}}

これは、以前 `JimuMapView.view` プロパティを使用して基盤となるマップ ビューにアクセスしていたカスタム ウィジェットにとって破壊的な変更です。`JimuMapView.mapComponent` プロパティを利用するようにコードを更新する必要があります。

{{</callout >}}


## 変更点

[ArcGIS Maps SDK for JavaScript](https://www.esrij.com/products/arcgis-maps-sdk-for-javascript/) は、多くのマップ UI シナリオにおいてウィジェット構築モデルを非推奨としました。Experience Builder は、コンポーネント API モデルに準拠するようになりました。

- 以前のパターン: `new MapView()` および `new SceneView()`。
- 現在のパターン: `arcgis-map` および `arcgis-scene`。これらは `JimuMapView` などの Experience Builder のマップ抽象化を通じて公開されます。

ほとんどの Experience Builder ウィジェットにおいて、これは次のことを意味します。

- マップ ビューまたはシーン ビューを直接作成しないこと
- Map ウィジェットによって作成・管理される、アクティブな `JimuMapView` を選択して利用すること
- ArcGIS マップ コンポーネントを使用し、`referenceElement` を `JimuMapView` のマップ コンポーネント要素に設定すること

## 移行ガイダンス

レガシー パターンから現在の Experience Builder パターンへ移行するには、次のマッピングを使用してください。

| レガシー パターン | 現在のパターン |
| --- | --- |
| ウィジェット コード内の `new MapView()` / `new SceneView()` | 設定で `MapWidgetSelector` を使用し、実行時に `JimuMapViewComponent` を使用する |
| ウィジェットがマップ ビューのライフサイクルを所有する | Map ウィジェットがライフサイクルを所有し、ウィジェットはアクティブな `JimuMapView` を利用する |
| `component.view = jimuMapView.view` | `component.referenceElement = jimuMapView.mapComponent` |
| プライマリのポップアップ エントリ ポイントとしての `jimuMapView.view.popup` | `jimuMapView.mapComponent.popupElement` または `jimuMapView.getPopupElement()` |

## ウィジェットの設定パターンと実行時パターン 

以下のセクションでは、ウィジェットにおいてマップ ビュー、レイヤー、テーブルを選択・利用するための推奨される新しいパターンについて説明します。

### ウィジェット設定でマップ、レイヤー、テーブルを選択する

ウィジェット設定でマップ、レイヤー、テーブルを選択するには、次のコンポーネントを使用します。

- ユーザーが Map ウィジェットを選択できるように、`jimu-ui/advanced/setting-components` の `MapWidgetSelector` を使用します。
    - `onSelect` コールバックを使用して、選択された map ウィジェットの ID 値を取得します。
    - 選択された ID リストを、通常は `useMapWidgetIds` を介してウィジェットの config に保持します。
    - これは配列として保存されますが、1 つの map ウィジェットが想定される場合、多くのウィジェットは `useMapWidgetIds?.[0]` を使用します。
- ウィジェットが作成者によって選択されたレイヤーまたはテーブルを必要とする場合は、`jimu-ui/advanced/setting-components` の `LayerSetting` を使用します。
    - `LayerSetting` はレイヤーとテーブルの両方を表示できます。
    - ウィジェットがテーブルを必要とする場合は、`LayerSetting` の構成でテーブル表示が有効になっていることを確認してください。

### 実行時にマップ、レイヤー、テーブルを取得する

`JimuMapView` にアクセスするには:

- すでに `jimuMapViewId` がある場合は、`MapViewManager.getInstance().getJimuMapViewById(jimuMapViewId)` を使用します。
- 推奨されるパターンは、`JimuMapViewComponent` を `useMapWidgetId` および `onActiveViewChange` コールバックとともに使用して、アクティブな `JimuMapView` を取得することです。
- ビューを使用する前に、常に `await jimuMapView.whenJimuMapViewLoaded()` を呼び出してください。

`JimuLayerView` にアクセスするには:

- すでに読み込まれているレイヤー ビューには、`jimuMapView.getAllLoadedJimuLayerViews()` を使用します。
- 特定のレイヤー ビューには、`await jimuMapView.whenJimuLayerViewLoaded(jimuLayerViewId)` を使用します。
- `DataSource` がある場合は、`await jimuMapView.whenJimuLayerViewLoadedByDataSource(ds)` を使用します。
- 後から作成されるレイヤー ビューを処理するには、`jimuMapView.addJimuLayerViewCreatedListener(listener)` を使用します。
- 不要になったらリスナーを削除してください。

### レイヤー ビューの読み込みパターン

開発者として、カスタム ウィジェット用にレイヤー ビューが利用可能になり次第、それらを取得したいと考えるでしょう。推奨されるパターンは次のとおりです。

- すべてのレイヤー ビューが本当に必要な場合を除き、`await jimuMapView.whenAllJimuLayerViewLoaded()` は避けてください。すべてのレイヤー ビューを待機すると、ウィジェットの初期化が遅れる可能性があります。
- ほとんどの場合、`getAllLoadedJimuLayerViews()` を `addJimuLayerViewCreatedListener(listener)` とともに使用します。

### レイヤー データ ソースの取得

`JimuLayerView` からレイヤー データ ソースを取得したい場合:

- バインドされたレイヤー データ ソース ID には、`jimuLayerView.layerDataSourceId` を使用します。
- レイヤー データ ソースにアクセスするには、`jimuLayerView.getLayerDataSource()` を使用します。
- 必要に応じて、`await jimuLayerView.createLayerDataSource()` を呼び出します。

### テーブル データ ソースの取得

`JimuTable` とそれに対応するテーブル データ ソースを取得したい場合:

- すでに作成されているテーブルには、`jimuMapView.getJimuTables()` を使用します。
- 後から作成されるテーブルには、`jimuMapView.addJimuTableCreatedListener(listener)` を使用します。
- クリーンアップするには、`jimuMapView.removeJimuTableCreatedListener(listener)` を使用します。
- テーブル データ ソースへのアクセスには、`jimuTable.tableDataSourceId` および `jimuTable.getTableDataSource()` を使用します。
- 必要に応じて、`await jimuTable.createTableDataSource()` を呼び出します。

## ArcGIS Maps SDK for JavaScript コンポーネントの使用

コンポーネント API モデルへの移行に伴い、開発者は非推奨となった ArcGIS Maps SDK のコア ウィジェットの代わりに、[ArcGIS Maps SDK コンポーネント](../../../javascript/components/)を使用してください。たとえば、非推奨の LayerList ウィジェットの代わりに `arcgis-layer-list` を使用します。

{{< callout type="info" >}}

- ArcGIS Maps SDK for JavaScript コンポーネントへの移行の詳細については、[コンポーネントへの移行](../../../javascript/migrate-to-components/tips-for-migrating)を参照してください。
- さらに、[移行計画：ウィジェットからコンポーネントへ](../../../javascript/migrate-to-components/transition-plan)で、コンポーネントへの移行についてより詳しく学ぶことができます。

{{< /callout >}}

### 推奨パターン 

- ArcGIS map コンポーネントを使用する必要がある場合は、`jimu-core` から `loadArcGISMapComponents` をインポートし、それを呼び出して Map コンポーネント API を読み込みます。
- Experience Builder は、`arcgis-map` または `arcgis-scene` を通じてマップ ビューをホストするようになりました。推奨事項は次のとおりです。

    - `component.referenceElement = jimuMapView.mapComponent` を設定します。`jimuMapView.mapComponent` プロパティは、基盤となる `arcgis-map` または `arcgis-scene` コンポーネントを指します。
    - カスタム ウィジェットで `component.view` の代入に依存しないこと。

- カスタム ウィジェットでポップアップにアクセスする必要がある場合は、次を使用することが推奨されます。

    - `jimuMapView.mapComponent.popupElement` または `jimuMapView.getPopupElement()`。
    - ポップアップの状態処理のための popup element イベント。
    - `jimuMapView.mapComponent.openPopup()` および `jimuMapView.mapComponent.closePopup()`。

## コード例

### 基盤となる ArcGIS Maps SDK ビューへのアクセス

この例は、アクティブな `JimuMapView` を取得し、ビューのタイプを読み取る基本的なウィジェット実行時の例を示しています。

```tsx
import { React, type AllWidgetProps } from 'jimu-core'
import { JimuMapViewComponent, type JimuMapView } from 'jimu-arcgis'

export default function Widget (props: AllWidgetProps<any>) {
	const [jimuMapView, setJimuMapView] = React.useState<JimuMapView | null>(null)

	const onActiveViewChange = async (activeView: JimuMapView) => {
		if (!activeView) {
			setJimuMapView(null)
			return
		}

		await activeView.whenJimuMapViewLoaded()
		setJimuMapView(activeView)
	}

	return (
		<div className='widget-use-mapview-sceneview'>
			<JimuMapViewComponent
				useMapWidgetId={props.useMapWidgetIds?.[0]}
				onActiveViewChange={onActiveViewChange}
			/>

			{jimuMapView?.view && (
				<div>
					Active view type: {jimuMapView.view.type}
				</div>
			)}
		</div>
	)
}
```
