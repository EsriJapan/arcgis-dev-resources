+++
title = "インストール ガイド"
description = "ArcGIS Maps SDK for Flutter のインストールとセットアップ手順を紹介します。"
weight = 1
aliases = ["install-flutter-200.x"]
+++

出典：ArcGIS Maps SDK for Flutter - Guide - [Install and set up](https://developers.arcgis.com/flutter/install-and-set-up/)

このインストール ガイドでは、ArcGIS Maps SDK for Flutter のインストールとセットアップ手順を紹介します。マップを表示する方法については「[アプリの作成](../../../guide/create-app/create-startup-app-flutter/)」のチュートリアルをご覧ください。

ArcGIS Maps SDK for Flutter をインストールする前に、開発マシンが [動作環境](https://www.esrij.com/products/arcgis-maps-sdk-for-flutter/spec/) を満たしていることを確認してください。[Flutter](https://flutter.dev/) をまだインストールしたことがない場合は、[Get started (英語)](https://developers.arcgis.com/flutter/get-started/) をご覧ください。

{{< callout >}}

Flutter のバージョンは、Esri のリリース サイクルの間に頻繁に更新されるため、パッケージの新しいリリースごとに、その時点で利用可能な最新の Flutter バージョンに対してビルドおよび検証を行っています。Esri のリリース期間の間に Flutter の新しいバージョンがリリースされた場合は、最新の SDK との互換性に関するガイダンスを共有します。  
Flutter 3.44.x に関する注意事項と依存関係の要件につきましては、[こちら](https://community.esri.com/t5/arcgis-maps-sdks-native-blog/arcgis-maps-sdk-for-flutter-300-0-0-compatibility/ba-p/1706472)をご覧ください。

{{< /callout >}}

## Flutter パッケージ リポジトリー

ArcGIS Maps SDK for Flutter は、Flutter のパッケージ リポジトリーである [pub.dev](https://pub.dev/packages/arcgis_maps/) を使用して、[VS Code](https://code.visualstudio.com/) で Flutter プロジェクトに統合することができます。

### VS Code

1. VS Code で Flutter プロジェクトを開きます。

2. **View** > **Terminal** を開きます。

3. プロジェクトの依存関係に `arcgis_maps` パッケージを追加します。

	```shell
	flutter pub add arcgis_maps
	```  
	<!-- 上の行の空白を消すと、`の数がおかしくなるので注意。以下、Shell タグは同様。 bash,sh,shell-scriptも。-->

	`flutter pub add` は、`arcgis_maps` パッケージを依存関係として [`pubspec.yaml`](https://docs.flutter.dev/tools/pubspec) に追加し、`pubspec.yaml` を解決するために依存関係を取得します。

4. 以下のコマンドを実行して、すべての依存関係を最新の互換性のあるバージョンにアップデートします。

	```shell
	flutter pub upgrade
	```  

	このコマンドを実行すると、アプリが依存しているパッケージのみがアップデートされます。

5. `arcgis_maps_core` をダウンロードしてインストールします。

	```shell
	dart run arcgis_maps install
	```  

	このコマンドを実行すると、ArcGIS Maps のコア機能のバイナリー配布が Flutter プロジェクトにダウンロードされ、セットアップされます。ソース管理にチェックする場合は、`.gitignore` ファイルに `arcgis_maps_core` を追加することをお勧めします。

	{{<callout type = "info">}}
	Windows では、このコマンドの実行にシンボリック リンクの作成権限が必要です。[管理者権限のコマンド プロンプト](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj717276(v=ws.11))で実行するか、Windows の設定で[開発者モードを有効](https://learn.microsoft.com/en-us/windows/advanced-settings/developer-mode#enable-developer-mode)にしてください。
	{{</callout>}}

この API を使用するには、以下の import 文を dart コード（.dart）ファイルに追加します。

```dart
import 'package:arcgis_maps/arcgis_maps.dart';
```

## プラットフォーム固有の構成
Android、iOS、またはその両方のアプリを開発する際、Flutter のツールセットでは、いくつかの設定バージョンに対してデフォルト値が設定されています。これらは、新しいプロジェクトを作成する際にあらかじめ設定されます。以下に示す更新内容は、最新バージョンの ArcGIS Maps SDK for Flutter パッケージを使用してアプリケーションをコンパイルするために、これらのデフォルト設定に変更を加える必要があるものです。詳細については、[システム要件](https://developers.arcgis.com/flutter/system-requirements/system-requirements-for-300-2/)のページをご覧ください。

{{< tabs >}}

	{{< tab name="Android" >}}

   1. 以下の最低要件を更新します。
		   * Android の最低 SDK バージョン: `29`

			```gradle {filename="android/app/build.gradle.kts"}
			defaultConfig {
			    // TODO: Specify your own unique Application ID (https://developer.android.com/studio/build/application-id.html).
			    applicationId = "com.esri.flutter_project_template"
			    // You can update the following values to match your application needs.
			    // For more information, see: https://flutter.dev/to/review-gradle-config.
				minSdk = 29 // 変更
			    targetSdk = flutter.targetSdkVersion
			    versionCode = flutter.versionCode
			    versionName = flutter.versionName
			}
			```


	#### パーミッションを必要とする機能
	ArcGIS Maps SDK for Flutter に依存するアプリケーションをデプロイするには、以下の権限が必要です。オンライン リソースにアクセスする権限とデバイスの GPS にアクセスする権限を追加します。なお、アプリが位置情報へのアクセスを必要とする API を実際に使用している場合にのみ、ユーザーに位置情報のアクセス許可を求めるプロンプトが表示されます。

	```xml {filename="android/app/src/main/AndroidManifest.xml"}
		<manifest xmlns:android="http://schemas.android.com/apk/res/android">
			<!-- 追加開始 -->
		    <uses-permission android:name="android.permission.INTERNET" />
		    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
		    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
			<!-- 追加終了 -->
		    <application
		        android:label="flutter_project_template"
		        android:name="${applicationName}"
		        android:icon="@mipmap/ic_launcher">
	```

	#### ユーザー認証の有効化
	[ユーザー認証](https://developers.arcgis.com/documentation/glossary/user-authentication/)にシステム ブラウザーの使用が必要な場合は、以下を追加する必要があります。


	```xml {filename="android/app/src/main/AndroidManifest.xml"}
		</activity> <!-- application タグ内の activity タグ-->

		<!-- 追加開始 -->
	    <activity
	        android:name="com.linusu.flutter_web_auth_2.CallbackActivity"
	        android:exported="true">
	        <intent-filter android:label="flutter_web_auth_2">
	            <action android:name="android.intent.action.VIEW" />
	            <category android:name="android.intent.category.DEFAULT" />
	            <category android:name="android.intent.category.BROWSABLE" />
	            <data android:scheme="YOUR_CALLBACK_URL_SCHEME_HERE" />
	        </intent-filter>
	    </activity>
		<!-- 追加終了 -->
	```  

	`YOUR_CALLBACK_URL_SCHEME_HERE` を、[ポータル](https://developers.arcgis.com/documentation/glossary/arcgis-portal/)で [OAuth 認証情報](https://developers.arcgis.com/documentation/glossary/oauth-credentials/)を設定したときに使用したリダイレクト URL のスキームに置き換えてください。 これは、ログイン ワークフローが完了した後、ブラウザーがアプリに通信して戻るために必要です。

	{{< /tab >}}

	{{< tab name="iOS" >}}
	Flutter [3.44](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers) 以降、iOS アプリケーションのデフォルトの依存関係管理ツールとして、CocoaPods に代わって [Swift Package Manager](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/) が採用されました。この変更に対応するため、Flutter Maps SDK パッケージである `arcgis_maps` では、CocoaPods から Swift Package Manager への移行が行われました。Swift Package Manager を使用して ArcGIS Maps SDK for Flutter パッケージを利用するように iOS プロジェクトを設定する方法については、[新しい iOS アプリケーション](#新しい-ios-アプリケーション)または[既存の iOS アプリケーションの移行](#既存の-ios-アプリケーションの移行)を参照してください。

	#### 新しい iOS アプリケーション
	`arcgis_maps` パッケージを依存関係として使用する新しい iOS アプリケーションの場合、`iOS Deployment Target` をバージョン `18` に更新し、アプリケーションで Swift Package Manager を有効にする必要があります。プロジェクトに必要な変更を加えるには、以下の手順に従ってください。
   1. ターミナルを開き、Flutter プロジェクトのディレクトリーに移動します。
	
   2. 以下のコマンドを実行して、プロジェクトのデフォルトの Xcode ワークスペースを開きます。

			```powerShell
			open ios/Runner.xcworkspace
			```  
	
   3. Xcode で、`Runner` プロジェクトを選択します。`Build Settings` タブに移動し、`Deployment` セクションを見つけます。`iOS Deployment Target` をバージョン `18` に設定し、Xcode を閉じます。
	<img src = "https://apps.esrij.com/arcgis-dev/guide/img/startup-flutter/xcode-ios-deployment-target.webp" width="750px">

   4. Flutter 3.44 以降、Swift Package Manager はデフォルトで有効になっています。Swift Package Manager が有効になっていることを確認するには、2 つの方法があります。1 つ目の方法は、単一のプロジェクトに対して Swift Package Manager を有効にするものです。これにより、グローバルな設定に関係なく、ローカル開発環境でそのプロジェクトを読み込むすべてのユーザーが Swift Package Manager を使用するようになります。

			```yaml {filename = "pubspec.yaml"}
			# ...

			flutter:
			  	uses-material-design: true

            #追加開始
			  	config:
    				enable-swift-package-manager: true
			#追加終了
			```
			
			2 つ目のアプローチは、すべてのプロジェクトに対して Swift Package Manager をグローバルに有効にするもので、Flutter 3.44 以降ではデフォルトで有効になっています。以下のコマンドを実行することで、この機能を有効にし、確認することができます。

			```powerShell
			flutter config --enable-swift-package-manager
			```  
			
			詳細については、Flutter のドキュメント「[アプリ開発者向け Swift Package Manager（英語）](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)」を参照し、プロジェクトに最適なアプローチを選択してください。

	#### 既存の iOS アプリケーションの移行
	バージョン 300.0 以前の `arcgis_maps` パッケージを使用している既存の iOS アプリケーションについては、以下の手順に従って、プロジェクトを Swift Package Manager に対応するように移行してください。

	{{<callout>}}
	この手順では、プロジェクトの Podfile に記述されているカスタム コードが ArcGIS Maps SDK for Flutter のみであることを前提としています。
	{{</callout>}}

   1. 開発用マシンが[システム要件](https://developers.arcgis.com/flutter/system-requirements/system-requirements-for-300-2/)を満たしていることを確認してください。
   2. Flutter 3.44 以降、Swift Package Manager はデフォルトで有効になっています。Swift Package Manager が有効になっていることを確認するには、2 つの方法があります。1 つ目の方法は、単一のプロジェクトに対して Swift Package Manager を有効にするものです。これにより、グローバルな設定に関係なく、ローカル開発環境でそのプロジェクトを読み込むすべてのユーザーが Swift Package Manager を使用するようになります。

			```yaml {filename = "pubspec.yaml"}
			# ...

			flutter:
			  	uses-material-design: true

            #追加開始
			  	config:
    				enable-swift-package-manager: true
			#追加終了
			```
			
			2 つ目のアプローチは、すべてのプロジェクトに対して Swift Package Manager をグローバルに有効にするもので、Flutter 3.44 以降ではデフォルトで有効になっています。以下のコマンドを実行することで、この機能を有効にし、確認することができます。

			```powerShell
			flutter config --enable-swift-package-manager
			``` 

			詳細については、Flutter のドキュメント「[アプリ開発者向け Swift Package Manager (英語)](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)」を参照し、プロジェクトに最適なアプローチを選択してください。
	
   3. ターミナルを開き、Flutter プロジェクト ディレクトリー内の `ios` フォルダーに移動してください。
   4. `Podfile`、`Podfile.lock`、および `Pods` ディレクトリーを削除してください。
   5. 以下のコマンドを実行してください。
			```powerShell
			pod deintegrate
			``` 
   6. 以下のコマンドを実行して、プロジェクトのデフォルトの Xcode ワークスペースを開きます。
			```powerShell
			open Runner.xcworkspace
			```
   7. ワークスペースから Pods プロジェクトを削除してください。
   <img src = "https://apps.esrij.com/arcgis-dev/guide/img/startup-flutter/delete-pods-project.png" width="300px">
   8. deintegrate で検出されなかった場合は、Runner プロジェクトから Pods の参照を削除してください。
   9.  `Runner` ターゲットの `全般` タブで、iOS の `Minimum Deployment` を手動で `18.0` 以上に更新してください。
	<img src = "https://apps.esrij.com/arcgis-dev/guide/img/startup-flutter/minimum-deployment-version.png" width="850px">

	{{<callout>}}
	
	プロジェクトの性質上、CocoaPods を完全に解除することが適切でない場合は、Podfile 内の `Runner` ターゲットから `Runtimecore` および `arcgis_maps_ffi` の Pod を削除することで、`arcgis_maps` の CocoaPods 設定のみを削除することができます。
```ruby {filename = "podfile"}
target 'Runner' do
		use_frameworks!

		pod 'Runtimecore', :podspec => '../arcgis_maps_core/ios/Runtimecore.podspec'
		pod 'arcgis_maps_ffi', :podspec => '../arcgis_maps_core/ios/arcgis_maps_ffi.podspec'

		flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
		target 'RunnerTests' do
			inherit! :search_paths
		end
end
``` 

	{{</callout>}}


	
	#### パーミッションを必要とする機能

	ArcGIS Maps SDK for Flutter の一部の機能には、追加の権限が必要です。 ArcGIS Maps SDK for Flutter に依存する iOS アプリを App Store にデプロイするには、以下の記述が必要です。 位置情報へのアクセス許可を必要とする API をアプリがアクティブに使用している場合のみ、ユーザーに位置情報へのアクセス許可を求めるプロンプトが表示されます。

   * 常にユーザーの位置情報へのアクセスを要求する（[NSLocationAlwaysAndWhenInUseUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nslocationalwaysandwheninuseusagedescription)）
   * アプリがフォアグラウンドで実行されている間、ユーザーの位置情報へのアクセスを要求する（[NSLocationWhenInUseUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nslocationwheninuseusagedescription)）

	次のコード例では、[情報プロパティ リスト](https://developer.apple.com/documentation/bundleresources/information_property_list)にこれらを含めています。

	```xml {filename="ios/Runner/Info.plist"}
	<dict>
		<!-- 追加開始 -->
		<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
		<string>Location permission is required to view your position.</string>
		<key>NSLocationWhenInUseUsageDescription</key>
		<string>Location permission is required to view your position.</string>
		<!-- 追加終了 -->
		<key>CFBundleDevelopmentRegion</key>
		<string>$(DEVELOPMENT_LANGUAGE)</string>
	```

	{{< /tab >}}

{{< /tabs >}}



## 追加ダウンロード
[サンプル コード](#サンプル-コード)と[データ](#補足データ)の追加ソースは、あなたの開発プロジェクトを強化するために利用可能です。本ガイドは、[スタンドアロンの開発者向けドキュメント](#スタンドアロンの開発者向けドキュメント)としてダウンロードすることもできます。

### サンプル コード
独自のアプリケーションに追加できるさまざまな強力な機能を説明した、実践的なサンプル コードを入手できます。 サンプルを検索し、[サンプル ドキュメント](https://developers.arcgis.com/flutter/sample-code/)で関連するコードを参照するか、[サンプル リポジトリ](https://github.com/Esri/arcgis-maps-sdk-flutter-samples)からコードをダウンロードしてローカルで実行します。

### ArcGIS Maps SDk for Flutter Toolkit
ArcGIS Maps SDK for Flutter チームがメンテナンスを行っているオープンソース プロジェクトである [ArcGIS Maps SDK for Flutter Toolkit](https://developers.arcgis.com/flutter/toolkit/) には、アプリ開発を簡素化するウィジェットが含まれています。

### スタンドアロンの開発者向けドキュメント

ダウンロード ページ から、開発者向けドキュメントをアーカイブとして[ダウンロード](https://developers.arcgis.com/flutter/downloads/)できます。アーカイブには、ローカル Web サーバからドキュメントを提供する手順が含まれているため、インターネットに接続しなくてもドキュメントにアクセスできます。スタンドアロン ドキュメントには、開発者ガイド、API リファレンス、チュートリアル、およびサンプル ドキュメントが含まれています。このドキュメントは、パブリックなインターネット上ではなく、ローカルのスタンドアロン コンピューターまたは内部ネットワーク上で実行するように設計されています。

{{< callout type = "important">}}

ダウンロードしたドキュメントのアーカイブを解凍するには、無料のオープンソース ファイル アーカイブ ユーティリティー [7-Zip](https://www.7-zip.org/) をお勧めします。

{{< /callout >}}

ローカルでドキュメントを公開する方法
* 使用する SDK のドキュメントを[ダウンロード](https://developers.arcgis.com/flutter/downloads/)します。 ダウンロードしたファイルは .zip アーカイブ形式になっています。
* アーカイブをローカル フォルダに解凍します。 解凍されたアーカイブには、`public` と `install` の 2 つのサブフォルダがあります。
* `install` フォルダ内の `README.md` ファイルを開き、選択した Web サーバーの指示に従います。

{{< callout type = "info">}}

ライブ ドキュメント サイトはリリースとリリースの間に定期的に更新されますが、スタンドアロン ドキュメントは静的で、最初のリリース後は更新されません。

{{< /callout >}}

### 補足データ

#### 投影エンジン データ
測地系変換は、ある空間基準から別の空間基準へジオメトリーを投影する際に、2つの空間基準の基礎となる測地系に違いがある場合に使用されます。測地系変換は、数学的に定義する（方程式ベースの変換）ことも、外部のサポート ファイルに依存する（グリッドベースの変換）ことも可能です。アプリでグリッドベースの変換を使用する場合、投影エンジン ファイルが存在する必要があります。投影エンジン ファイルが無い状態で変換をしようとすると、エラーが発生します。API は、必要なファイルがローカル ファイル システムで利用可能かどうかを検出できます。

[グリッドベースの変換](https://developers.arcgis.com/flutter/geometry-and-spatial-reference/spatial-reference/#projection-engine-grid-based-transformation-data-files)を使用している場合は、ダウンロード ページからサポートする [投影エンジン ファイル](https://developers.arcgis.com/flutter/downloads/#projection-engine-data)をダウンロードしてください。 座標系、投影、測地系変換の操作に関する詳細は、[Spatial references トピック](https://developers.arcgis.com/flutter/geometry-and-spatial-reference/spatial-reference/)を参照してください。

#### Electronic Navigational Charts (ENC)
航海用電子海図（ENC）は、水路や海上の情報を可視化し、分析するためのジオリファレンスされたベクター データセットです。SDK は、[国際水路機関（IHO）](https://iho.int/en/)の [S-57 規格](https://iho.int/uploads/user/pubs/standards/s-57/31Main.pdf)に準拠した ENC をサポートしています。

航海用電子海図 (ENC) を使用する場合は、ダウンロード ページから [hydrography](https://developers.arcgis.com/flutter/downloads/#hydrography-data) データをダウンロードします。

ENC データの操作の詳細については、[Display electronic navigational charts](https://developers.arcgis.com/flutter/layers/display-electronic-navigational-charts/) のトピックを参照してください。