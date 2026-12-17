+++
title = "Jupyter Lab を使ってみよう"
description = "ArcGIS API for Python の実行に便利な Jupyter Notebook の基本的な起動と使用方法を簡単に紹介します。"
weight = 5
aliases = ["/python/python-api-jnlabsetup/"]
+++

[JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) は、Jupyter Notebook、テキスト エディター、ターミナル、ファイル ブラウザーなどを 1 つの画面で利用できる、Web ベースの対話型の開発・ノートブック作成環境です。コード、説明文、データ、グラフなどを組み合わせて、対話的に処理を実行できます。
ArcGIS API for Python（以下、Python API ）のバージョン 2.4.0 以降は [Jupyter Lab 4.0](https://blog.jupyter.org/jupyterlab-4-0-is-here-388d05e03442) に対応しています。

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_workflow.gif" width="800px">
<p>JupyterLab で GIS データとグラフの操作</p>
</div>

JupyterLab では、ノートブック、テキスト エディター、ターミナル、ファイル ブラウザーなどを統合された 1 つのインターフェイスで利用できます。また、複数のドキュメントやツールをタブや分割されたパネルに配置できます。JupyterLab の詳細は [JupyterLab のドキュメント](https://jupyterlab.readthedocs.io/en/stable/)や [GitHub](https://github.com/jupyterlab/jupyterlab) をご参照ください。

## JupyterLab をはじめる

Python API を JupyterLab で使用するためには、いくつかインストールなどの設定が必要です。

### インストール
JupyterLab を使用するには、JupyterLab を Python 環境にインストールします。
condaを使用する場合は、[JupyterLab 公式ドキュメント](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)で案内されている次のコマンドでインストールできます。

```
conda install -c conda-forge jupyterlab
```
pip を使用する場合は、次のコマンドでインストールできます。

```
pip install jupyterlab
```

ArcGIS API for Python を利用する場合は、使用する Python 環境に ArcGIS API for Python もインストールします。
ArcGIS API for Python のインストールまたはアップデートの方法は[インストールガイド](http://esrijapan.github.io/arcgis-dev-resources/python/python-api-install/)をご覧ください。


* 以上の設定が完了したら、次のコマンドで JupyterLab を起動します。
    * `jupyter lab`

任意のディレクトリをルート ディレクトリとして起動したい場合は、`cd` コマンドでディレクトリを移動してから起動コマンドを実行します。

### ファイル ブラウザー

JupyterLab のファイル ブラウザーは、画面左側のサイドバーにあります。ファイル ブラウザーでは、ファイルやフォルダーの作成、名前の変更、削除、ダウンロードなどの操作ができます。ファイルをダブル クリックすると、メイン作業領域のタブで開くことができます。

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_file_explorer.gif" width="800px">
</div>

JupyterLab と Jupyter Notebook は、どちらも同じノートブック形式（.ipynb）を使用できます。JupyterLab では、ノートブックに加えて、テキスト エディターやターミナルなどを同じ作業領域で利用し、複数のドキュメントやツールをタブや分割パネルで配置できます。

### タブと分割パネルを使用する

JupyterLab のメイン作業領域では、ノートブックやテキスト ファイル、ターミナルなどをタブで開くことができます。タブをドラッグすると作業領域を分割し、複数のドキュメントやツールを横や縦に並べて表示できます。

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_navigate_windows.gif" width="800px">
</div>
どのようなウィンドウでもこのようにドラッグすることが可能です。*.csv、*.json などのファイルも表示や編集することができます。

### セルの使用

上記のウィンドウとタブと同様に、JupyterLab ではノートブックのセルをドラッグアンドドロップして移動することができます。 JupyterLab は、1 つのノートブックから別のノートブックにセルをドラッグする機能もサポートしています。 移動したいセルの左側の領域をクリックして、それをドラッグします。

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_cell_utilities_1.gif" width="800px">
</div>

JupyterLab では、Shift キーを押しながら複数のセルを選択することもできます。前述のようにこれらのセルを移動するか、右クリックして [Copy Cells] を選択してコピーします。また、右クリックのメニューには、[Create New View For Output] を含む多くのオプションがあります。[Create New View For Output] を使用すると、任意のセルの実行結果を別のタブで表示することができ、重ねたり、並べて表示したりすることができます。
<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_cell_utilities_2.gif" width="800px">
</div>
JupyterLab には他にも様々なセルの操作ができるので、いろいろと探してみてください！

## マップ ウィジェットとの連携

ArcGIS API for Python のマップ ウィジェットを使用すると、JupyterLab のノートブック上に操作可能な 2D マップや 3D シーンを表示できます。ArcGIS API for Python 2.4.0 では、JupyterLab 4 および Notebook 7 のアーキテクチャに対応するため、マップ関連の機能が arcgis.map モジュールの Map クラスと Scene クラスに再構成されました。
<!--
<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/jlab_widget_1.gif" width="600px">
</div>
-->

ArcGIS API for Python の [`Map` クラス](https://developers.arcgis.com/python/latest/api-reference/arcgis.map.toc.html)のデフォルトの表示動作は、Jupyter Notebook と同じで、ウィジェットはセルの出力にマップが表示されます。

<!-- 2.4.0 で削除されたため非表示に -->
<!--
<div align="left">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAAsTAAALEwEAmpwYAAAAB3RJTUUH4gcUAAIIxu7mQQAAAB1pVFh0Q29tbWVudAAAAAAAQ3JlYXRlZCB3aXRoIEdJTVBkLmUHAAABI0lEQVRYw+1Wy3GDMBTch3JLBanA+TQR0gDz4JB0Y1xISkBAA4EqHOeYU6qAzYVkPAyWYSLii/Ymzb63q89qBAQEXBgyNamquYhs5zSw1v72SNOUp3gkd2VZ5uP5K1dzkrslqxnzRWQD4MVV4zQw5XguP8uyDckGwBeAm1M10Rrnqqq3fd+3JEVEYhc3WkMcQDMM46IoPv7NQJIkdyLS/oiXZXk4VxP5FDfGNEvEz17Cuciy7J7kGwB0XRfXdX0Yp+NoZ/waGMQbABzE35ekKfIkDhF5mhJf7Q6o6sOReFwUxd7BzdM0ffR5BALglaQAiK21eydZZEsSAFpfBkjy2Rhz7Vr5qimoqurTR4JWeYqDgWDAWwpUNb+ogbn/woCAgL/gG9knfWwKBGcvAAAAAElFTkSuQmC" >
</div>

このボタンを押すと、ウィジェットが新しいウィンドウで表示されます。 このウィンドウは、他のすべてのウィンドウと同様に、タブでの表示、分割などが可能です。 ウィジェットを元に戻すには、以下のボタンを押します。
<div align="left">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAAsTAAALEwEAmpwYAAAAB3RJTUUH4gcUAAYsnoHHlAAAAB1pVFh0Q29tbWVudAAAAAAAQ3JlYXRlZCB3aXRoIEdJTVBkLmUHAAABG0lEQVRYw+2WMVLDMBBF/9q+BBUlAS5hn8BeqQk1B8HcBgpLowtgnyJwGWtTkFAEOzIgkmHQLzXjeW9nV2sBKSn/PTR1yMwtET3EBInIo7W2PTwvQh9FqfJIMUcFpoy/E6XUrEB27hlIAkngxwJa65umaS7PIsDMt977gYie55ZaKMXM4hhEJFi5iLy87yu5ByDRBIwxA4AhAO93spUxZnOyFtR1fb2rHERUdV23iT6ESqmSmdspeJ7nfSz4rICIlIc/EGZe7eHjOEaBL24BM68AfMCdc6+x9kDxFbiIlM65t5MtIq311R4OoLLWRoUHBUSkJyLJsqz8DfiSFlwAePLe3zHz5ENl6rZEnQEAa6JPW7Zd8txKSfkT2QKASXQbvOVu9AAAAABJRU5ErkJggg==" >
</div>
-->

実際にコードを試してみましょう。</br>
以下のセルを実行します。

```python
from arcgis.gis import GIS

# JupyterLab へ地図を表示する
gis = GIS()
map = gis.map()
map
```
<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/map_labdisplay.png" width="800px">
</div>

Web マップや Web シーン も表示することができます。

```python
from arcgis.map import Map
webmap_item = gis.content.get("<Web マップのアイテム ID>")
webmap = Map(webmap_item)
webmap
```

```python
from arcgis.map import Scene
webscene_item = gis.content.get("<Web シーンのアイテム ID>")
webscene = Scene(webscene_item)
webscene
```

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/map_labdisplay2d3d2.png" width="800px">
</div>

<!-- 2.4.0 で削除されたため非表示に -->
<!--
#### プログラムによるウィンドウの制御

ここまではこの機能をマウスで実行しましたが、Pythonを使用して制御することもできます。
`MapView` ウィジェットの各インスタンスには、`tab_mode` プロパティと `toggle_window_view（）` メソッドがあります。`tab_mode` を設定すると、地図ウィジェットの新しいウィンドウへの移動方法が変更されます。 この動作を試すには、以下のコードを実行してみてください。

```python
# 対象の地図を表示する
map = gis.map()
map
```
```python
# コメントをひとつずつオフにして実行し、map で表示している地図の UI ボタンを都度押してみてください。
# map.tab_mode = "split-bottom"
# map.tab_mode = "split-right"
# map.tab_mode = "auto"
# map.tab_mode = "tab-after"
```

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/tab_layout.gif" width="600px">
</div>

UI ボタンによる新しいウィンドウでの地図表示は、`toggle_window_view（）` メソッドを使用することでも制御できます。次のコードでは、マップが表示されたらメソッドを使用して新しいウィンドウで表示させます。新しいウィンドウに戻すときも、このメソッドを使用可能です。</br>
以下のコードを実行してみてください。

```python
from arcgis.widgets import MapView
# 対象の地図を表示する
map = MapView(gis=gis)
map
```
```python
map.toggle_window_view()
```

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/tab_layout_toggle.gif" width="600px">
</div>


タイトル（タブに表示されるテキスト）と `tab_mode` をメソッドを呼び出すたびに指定することも可能です。

```python
# 対象の地図を表示する
map = gis.map(mode="3D")
map
```
```python
# このセルを実行して、新しいウィンドウに地図を表示します
map.toggle_window_view(title="My 3D Map", tab_mode="split-top")
# ウィンドウを元に戻す
map.toggle_window_view()
```
```python
import time

# このセルを実行して全てのタブモードの挙動を確認してみてください
tab_modes = ['auto', 'split-top' 'split-bottom', 'split-left',
'split-right', 'tab-before', 'tab-after']
for tab_mode in tab_modes:
    # 新しいウィンドウで開く
    map.toggle_window_view(title=tab_mode, tab_mode=tab_mode)
    time.sleep(4)
    # ウィンドウを元に戻す
    map.toggle_window_view()
    time.sleep(4)
```

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/tab_layout_interval.gif" width="600px">
</div>


最後に、3 つ以上の Web シーンを表示すると仮定した表示方法をご紹介します。各マップ ID で構成したリストから、1 度だけ処理を実行し、3 つの　Web シーンを一度にすべて新しいタブに表示します。

```python
#このセルの内容を1度で実行する
from arcgis.gis import GIS
from arcgis.widgets import MapView
gis = GIS()
for webscene_id in ['31874da8a16d45bfbc1273422f772270', '91b46c2b162c48dba264b2190e1dbcff', '46c47340708f446ba7f112f139e8ae5e']:
    webscene_item = gis.content.get(webscene_id)
    map = MapView(gis=gis, item=webscene_item, mode="3D")
    map.toggle_window_view(title=webscene_item.title, tab_mode='tab-after')
```

<div align="center">
<img src="https://apps.esrij.com/arcgis-dev/guide/img/pythonAPI/jupyter-lab/tab_layout_3scenes.gif" width="600px">
</div>
-->

より詳細な情報は、ガイド ページの [Working with web maps and web scenes](https://developers.arcgis.com/python/latest/guide/working-with-web-maps-and-web-scenes/) を参照してください。