+++
title = "アプリケーション配布ガイド"
description = "ArcGIS Maps SDK for Kotlin を使用して開発したアプリケーションを配布する場合に必要なライセンス認証の手順を紹介します。"
weight = 2
aliases = ["distribution-android-300.x"]
+++

ArcGIS Maps SDK for Kotlin を使用して開発したアプリケーションを配布する場合に必要なライセンス認証の手順を説明します。

## API キーの設定
[ArcGIS Location Platform のロケーション サービス](../../../guide/services/)を使用する場合は、アプリで API キーを設定する必要があります。API キーの詳細は [API キーの取得](../../../guide/get-api-key/)を、API キーの設定方法はアプリの作成の [API キーを設定する](../../../guide/create-app/create-startup-app-ios/#api-キーを設定する)をご参照ください。

## ライセンス認証のステップ

開発したアプリケーションのライセンス認証のステップは以下の通りです。

1. __[使用するライセンスの選択](#使用するライセンスの選択)__
2. __[ライセンスの認証パターン](#ライセンスの認証パターン)__
    * __[Lite ライセンス キーの取得](#lite-ライセンス-キーの取得)__
    * __[Lite ライセンスの認証](#lite-ライセンスの認証)__
    * __[Basic ライセンスの認証](#basic-ライセンスの認証)__
    * __[Standard ライセンスの認証](#standard-ライセンスの認証)__
    * __[Analysis Extension ライセンスの認証](#analysis-extension-ライセンスの認証)__
    * __[Advanced Editing Extension ライセンスの認証](#advanced-editing-extension-ライセンスの認証)__


3. __[ライセンスの認証方法](#ライセンスの認証方法)__
    * __[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)__
    * __[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)__


## 使用するライセンスの選択

ArcGIS Maps SDK for Kotlin には Lite、Basic、Standard の 3 つのライセンス レベルと Analysis、Advanced Editing の 2 つのエクステンションがあります。Analysis エクステンションは Standard ライセンス以上、Advanced Editing エクステンションは Basic ライセンス以上で利用可能です。開発したアプリケーションが使用する機能に応じて、適切なライセンス レベルを選択してください。

各ライセンスで利用可能な機能の概要は[ESRIジャパン製品ページ](https://www.esrij.com/products/arcgis-maps-sdk-for-kotlin/license/)をご参照ください。

## ライセンスの認証パターン

ライセンスの認証は次の2つの方法があります。

1. __ライセンス キーを使用した認証__
    * ライセンス キーを使用した認証では、Lite ライセンスの場合は My Esri から取得でき、Basic 以上のライセンスの場合は ArcGIS Native Apps の配布パックを購入して取得できます。取得したライセンス キーを利用して、アプリケーションを認証します。
    {{< callout type="important">}}
    バージョン 100.x / 200.x とバージョン 300.x ではライセンス キーが異なります。保守契約が有効なユーザーの方で、バージョン 300.x 用のライセンス キーが必要な方は、[My Esri からお問い合わせ](https://tech-support.esrij.com/arcgis/article/web/knowledge106.html)ください。
    {{< /callout >}}

2. __指定ユーザーによるアカウント認証__  
    * 指定ユーザーによるアカウント認証とは、ArcGIS Online または ArcGIS Enterprise の組織のメンバーである ArcGIS 組織アカウントを使用してログイン認証を行います。
    * ログインを行う指定ユーザー アカウントのタイプによって関連付けられたライセンスのレベルが異なり、また認証はアプリにコードを含める必要があります。

### 指定ユーザーのユーザー タイプとライセンス レベルの対比表
| ユーザー タイプ | ライセンス レベル |
|:-----------|:------------|
| Viewer | Lite |
| Contributor / Mobile Worker | Basic |
| Creator | Standard |
| Professional / Professional Plus | Advanced <sup>※1</sup>|

※1 ArcGIS Maps SDK for Kotlin には Advanced ライセンスはありません。

### Lite ライセンス キーの取得
ArcGIS Native Apps Lite のライセンス キーを My Esri のダッシュボードから取得し、取得したライセンス キーを利用して、アプリケーションを Lite ライセンスで認証することができます。
以下の手順で Lite レベルのライセンス キーを取得します。

 1. ArcGIS Location Platform、または ArcGIS Online にサイン インし、[My Esri](https://my.esri.com/) にアクセスしサインインします。
    * ArcGIS Location Platform アカウント、または、ArcGIS Online アカウントにサインインしてない場合は、いずれかのアカウントでサインインします。
    * いずれかのアカウントもお持ちでない場合は、ArcGIS Location Platform アカウントに [サインアップ](https://location.arcgis.com/sign-up/)（無料）してください。アカウントの作成方法は「[開発者アカウントの作成](../../../guide/get-dev-account/)」をご覧ください。
 <img src="https://apps.esrij.com/arcgis-dev/guide/img/distribution/online_profile.png" width="600px">
 2. ダッシュボードの中にあるパネルから、[ArcGIS Maps SDKs for Native Apps ライセンス文字列] というパネルをクリックします。
 <img src="https://apps.esrij.com/arcgis-dev/guide/img/distribution/myesri_profile.png" width="600px">
 3. お使いの SDK のバージョン向けのライセンス キーをコピーし、入手してください。
 <img src="https://apps.esrij.com/arcgis-dev/guide/img/distribution/myesri_lite_license.png" width="600px">

### Lite ライセンスの認証

1. __ライセンス キーを使用した認証__
    * ArcGIS Native Apps Lite のライセンス キーを取得する必要があります
    * ライセンス キーの取得方法は [Lite のライセンス キーの取得](#lite-のライセンス-キーの取得)をご参照ください
    * 認証の方法は、[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)をご参照ください

2. __ArcGIS Online/Portal for ArcGIS へのログインによる認証__
    * アプリケーションを使用するユーザーごとに ArcGIS Online 組織向けプラン/Portal for ArcGIS の指定ユーザー アカウント（ArcGIS Native Apps Lite ライセンス レベルを保有する）が必要です
    * アプリケーションが少なくとも 30 日に 1 回は ArcGIS Online 組織向けプラン/Portal for ArcGIS へログインする必要があります
    * 認証の手順は、[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)をご参照ください

### Basic ライセンスの認証

1. __ライセンス キーを使用した認証__
    * ArcGIS Native Apps Basic の配布パックを購入する必要があります
    * ArcGIS Native Apps の配布パックの購入については [ESRIジャパン](https://www.esrij.com/form/inquiry/)にお問合せください。ArcGIS Native Apps の配布パックをご購入頂いた場合、ESRIジャパンよりライセンス キーをメールにてお送りします。
    * 認証の手順は、[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)をご参照ください

2. __ArcGIS Online/Portal for ArcGIS へのログインによる認証__
    * アプリケーションを使用するユーザーごとに ArcGIS Online 組織向けプラン/Portal for ArcGIS の指定ユーザー アカウント（ArcGIS Native Apps Basic ライセンス レベルを保有する）が必要です
    * アプリケーションが少なくとも 30 日に 1 回は ArcGIS Online 組織向けプラン/Portal for ArcGIS へログインする必要があります
    * 認証の手順は、[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)をご参照ください

### Standard ライセンスの認証

1. __ライセンス キーを使用した認証__
    * ArcGIS Native Apps Standard の配布パックを購入する必要があります
    * ArcGIS Native Apps の配布パックの購入については [ESRIジャパン](https://www.esrij.com/form/inquiry/)にお問合せください。ArcGIS Native Apps の配布パックをご購入頂いた場合、ESRIジャパンよりライセンス キーをメールにてお送りします。
    * 認証の手順は、[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)をご参照ください

2. __ArcGIS Online/Portal for ArcGIS へのログインによる認証__<br>
    * アプリケーションを使用するユーザーごとに ArcGIS Online 組織向けプラン/Portal for ArcGIS の指定ユーザー アカウント（ArcGIS Native Apps Standard ライセンス レベルを保有する）が必要です
    * アプリケーションが少なくとも 30 日に 1 回は ArcGIS Online 組織向けプラン/Portal for ArcGIS へログインする必要があります
    * 認証の手順は、[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)をご参照ください

### Analysis Extension ライセンスの認証

1. __ライセンス キーを使用した認証__
    * ArcGIS Native Apps Analysis Extension の配布パックを購入する必要があります
    * ArcGIS Native Apps の配布パックの購入については [ESRIジャパン](https://www.esrij.com/form/inquiry/)にお問合せください。ArcGIS Native Apps の配布パックをご購入頂いた場合、ESRIジャパンよりライセンス キーをメールにてお送りします。
    * 認証の手順は、[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)をご参照ください

2. __ArcGIS Online/Portal for ArcGIS へのログインによる認証__<br>
    * アプリケーションを使用するユーザーごとに ArcGIS Online 組織向けプラン/Portal for ArcGIS の指定ユーザー アカウント（ArcGIS Native Apps Analysis アドオン ライセンスを割り当てられた）が必要です
    * アプリケーションが少なくとも 30 日に 1 回は ArcGIS Online 組織向けプラン/Portal for ArcGIS へログインする必要があります
    * 認証の手順は、[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)をご参照ください

### Advanced Editing Extension ライセンスの認証

1. __ライセンス キーを使用した認証__
    * ArcGIS Native Apps Advanced Editing Extension の配布パックを購入する必要があります
    * ArcGIS Native Apps の配布パックの購入については [ESRIジャパン](https://www.esrij.com/form/inquiry/)にお問合せください。ArcGIS Native Apps の配布パックをご購入頂いた場合、ESRIジャパンよりライセンス キーをメールにてお送りします。
    * 認証の手順は、[ライセンス キーを使用した認証](#ライセンス-キーを使用した認証)をご参照ください

2. __Portal for ArcGIS へのログインによる認証__<br>
注意：この認証は、ArcGIS Enterprise 11.1 以前のバージョンでは使用できません。
    * アプリケーションを使用するユーザーごとに Portal for ArcGIS の指定ユーザー アカウント（Advanced Editing ユーザー タイプ エクステンションを割り当てられた）が必要です
    * アプリケーションが少なくとも 30 日に 1 回は Portal for ArcGIS へログインする必要があります
    * 認証の手順は、[指定ユーザー アカウントを使用した認証](#指定ユーザー-アカウントを使用した認証)をご参照ください

## ライセンスの認証方法

以下の認証に応じた作業を行ってください。

### ライセンス キーを使用した認証

ライセンス キーを使用するには、アプリケーション開発中にコードを追加してライセンス レベルを設定し、ライセンス キーをアプリケーションに組み込む必要があります。

1. コード内で、SDK の機能が使用される前に実行される箇所を見つけます。
2. [`ArcGISEnvironment`](https://developers.arcgis.com/kotlin/api-reference/arcgis-maps-kotlin/com.arcgismaps/-arc-g-i-s-environment/index.html) シングルトン オブジェクトの [`setLicense()`](https://developers.arcgis.com/kotlin/api-reference/arcgis-maps-kotlin/com.arcgismaps/-arc-g-i-s-environment/set-license.html) メソッドを呼び出し、ライセンス文字列と必要なエクステンション ライセンスを使用してアプリにライセンスを設定します。

次の例は、エクステンションなしのライセンス文字列を設定する方法を示しています。

```kotlin
val licenseKey = LicenseKey.create("nativelite,3000,rud#########,day-month-year,####################")
    ?: return showError("Null license string.")
try {
    val licenseResult = ArcGISEnvironment.setLicense(licenseKey)
    showLicenseResult(licenseResult)
}
catch(e: LicensingException) {
    showError("Unable to set license: ${e.message}")
}
```

エクステンション ライセンスを認証する場合は以下のコードを使用します。

```kotlin
// 基本ライセンスとエクステンション ライセンスのリストを設定します
val licenseKey = LicenseKey.create("nativeadvanced,3000,rud#########,day-month-year,####################")
    ?: return showError("Null license string.")
val licenseExtensions = listOf(
    LicenseKey.create("nativesmpna,3000,rud#########,day-month-year,####################")
        ?: return showError("Null license string."),
    LicenseKey.create("nativesmpla,3000,rud#########,day-month-year,####################")
        ?: return showError("Null license string.")
)
try {
    val licenseResult = ArcGISEnvironment.setLicense(licenseKey, licenseExtensions)
    showLicenseResult(licenseResult)
}
catch(e: LicensingException) {
    showError("Unable to set license: ${e.message}")
}
```


### 指定ユーザー アカウントを使用した認証

アプリケーションの実行時に、アプリケーションを利用するユーザーが保有する ArcGIS Online 組織向けプランもしくは Portal for ArcGIS の指定ユーザー アカウントを使用して ArcGIS Online/Portal for ArcGIS にログインすることで、ライセンスを取得することができます。

アプリケーションのコードにおいて SDK の機能が呼び出される前に、ライセンスを取得・設定します。以下のコードは、ArcGIS Online の指定ユーザーのライセンスを取得する方法を示しています。

認証方法の詳細については、「[How to use user authentication in your app（英語）](https://developers.arcgis.com/kotlin/license-and-deployment/use-a-license-in-your-app/#how-to-use-user-authentication-in-your-app)」や「[Security and authentication（英語）](https://developers.arcgis.com/kotlin/security-and-authentication/)」も併せてご覧ください。

```kotlin
// 資格情報を使用してポータル（ArcGIS Online）に接続します
val portal = Portal.arcGISOnline(Portal.Connection.Authenticated)
lifecycleScope.launch {
    portal.load().getOrElse { error ->
        return@launch showError("Error loading portal: ${error.message}")
    }
    // ポータルからLicenseInfoを取得します
    val licenseInfo = portal.fetchLicenseInfo().getOrElse { error ->
        return@launch showError("Error fetching licenseInfo: ${error.message}")
    }
    try {
        // ライセンス情報を使用してアプリをライセンス登録します
        val licenseResult = ArcGISEnvironment.setLicense(licenseInfo)
        showLicenseResult(licenseResult)
    }
    catch(e: LicensingException) {
        showError("Unable to set license: ${e.message}")
    }
}
```
{{<callout>}}
ライセンスのエクステンション：  
メンバーのライセンス情報にエクステンションが含まれている場合、アプリが自動的にそのエクステンションを使用できるようライセンスが付与されます。
{{</callout>}}


ライセンス情報をローカル ストレージに保存した場合、保存したライセンス情報を使用して、オフライン環境でアプリを起動してライセンスを取得できます。ストレージからライセンスを取得し、アプリを認証します。

```kotlin
// LicenseInfo を JSON 形式のテキストとして取得します
val licenseJson = licenseInfo.toJson()
// ... テキスト文字列をローカルに保存 ...
// （起動時）... デバイスに保存されているライセンス JSON を取得します ...
// 保存されたJSON文字列からライセンス情報を設定します
val licenseInfoFromJson = LicenseInfo.fromJsonOrNull(licenseJson)
```