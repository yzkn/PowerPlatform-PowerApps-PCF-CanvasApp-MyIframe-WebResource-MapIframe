# PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe-WebResource-MapIframe

Power Apps キャンバスアプリのコード コンポーネントを利用して、Web リソースを iframe (インライン フレーム) で埋め込むサンプルです。地理院地図を表示する Web リソースを埋め込み、アプリで選択した場所を地図に表示します。

![アプリの画面](Images/App02.png)

## 構成

| ファイル | 内容 |
|---|---|
| `Solutions/MapIframe_1_1_0_0.zip` | ソリューション (アンマネージド) |
| `Solutions/src` | 1.1.0.0 のソリューションを展開したファイル |
| `Solutions/MapIframe_1_0_0_0.zip` | 以前のバージョン |
| `WebResources` | 地図の Web リソースのソース |

1.1.0.0 のソリューションには、次のコンポーネントが含まれます。

| 種類 | 名前 | 用途 |
|---|---|---|
| キャンバスアプリ | IframeMap | 一覧で選択した場所を地図に表示する |
| Web リソース | `ya_map.html` | 地理院地図を表示する |
| Web リソース | `ya_mapiframe_leaflet.js`、`ya_mapiframe_leaflet.css` | 地図のライブラリ (Leaflet 1.6.0) |

コード コンポーネント `ya_YA.MyIframe` は、このソリューションには含まれません。[PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe](https://github.com/yzkn/PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe) のソリューションを先にインポートします。

## 前提

- Microsoft Dataverse がある環境と、ソリューションをインポートできる権限
- キャンバスアプリのコード コンポーネントを有効にできる権限 (環境のシステム管理者)
- アプリを使用するユーザーの Power Apps Premium ライセンスなど、環境で必要なライセンス
- 地理院タイル (`https://cyberjapandata.gsi.go.jp`) に接続できるネットワーク

## 導入手順

次の順序で操作します。

1. [Power Platform 管理センター](https://admin.powerplatform.microsoft.com/)で環境を選択し、[設定] > [製品] > [機能] を開きます。
2. [キャンバス アプリ用の Power Apps コンポーネント フレームワーク] をオンにして保存します。項目名は、管理センターのバージョンによって異なる場合があります。
3. [MyIframeSolution.zip](https://github.com/yzkn/PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe/tree/main/_Solutions) をインポートします。
4. `Solutions/MapIframe_1_1_0_0.zip` をインポートします。
5. Power Apps Studio で IframeMap を開きます。カスタムコードの確認が表示された場合は、コンポーネントが `ya_YA.MyIframe` だけであることを確認し、[アプリを開く] を選択します。[コード コンポーネントの更新] が表示された場合は、[更新] を選択します。
6. `App` の `OnStart` で、`OrgUrl` に環境の URL を指定します。末尾に `/` は付けません。

   ```powerfx
   Set(OrgUrl, "https://contoso.crm7.dynamics.com");
   ```

7. `App` の [OnStart を実行します] を選択し、地図が表示されることを確認してから、アプリを保存して公開します。

手順 2 の設定は、環境内のすべてのキャンバスアプリに適用されます。コード コンポーネントは Microsoft が作成したものとは限らないため、信頼できるコンポーネントだけをインポートしてください。

手順 2 の設定がオフの環境では、アプリにコンポーネントが表示されません。設定をオンにした直後も、再生画面に表示されないことがあります。その場合は、しばらく待ってからアプリを開き直してください。Power Apps Studio でアプリを開くときに「コード コンポーネントの削除」と表示された場合は、[キャンセル] を選択し、設定をオンにしてから開き直してください。そのまま開くと、アプリからコンポーネントが削除されます。

## 使い方

画面の左側で場所を選択すると、地図がその場所に移動し、目印と名前が表示されます。[選択を解除] を選択すると、最初の表示に戻ります。

場所は、`App` の `OnStart` にある `Places` コレクションで定義しています。ほかのデータを使用する場合は、`Name`、`Latitude`、`Longitude`、`Zoom` の列を持つテーブルに置き換えます。

### 地図に渡す値

位置は、Web リソースの URL の `#` 以降で指定します。

```text
https://contoso.crm7.dynamics.com/WebResources/ya_map.html#lat=35.360556&lng=138.727778&zoom=12&name=%E5%AF%8C%E5%A3%AB%E5%B1%B1
```

| 名前 | 内容 | 省略した場合 |
|---|---|---|
| `lat` | 緯度 (-90 ～ 90) | 最初の表示になる |
| `lng` | 経度 (-180 ～ 180) | 最初の表示になる |
| `zoom` | ズーム レベル (2 ～ 18) | 15 |
| `name` | 目印に表示する名前。URL エンコードして指定する | 名前を表示しない |

`lat` と `lng` は両方とも指定します。片方だけを指定した場合や、値が範囲外の場合は、地図の上にエラー メッセージが表示されます。

`#` 以降の値は、サーバーに送信されません。ただし、表示する位置の地図画像を取得するため、おおよその位置は国土地理院のサーバーに伝わります。

## 1.0.0.0 からの変更点

- Leaflet を Web リソースに含めました。`unpkg.com` には接続しません。
- アプリから地図に位置と名前を渡せるようにしました。
- 環境の URL を、`App` の `OnStart` の 1 か所で指定できるようにしました。

1.0.0.0 を使用している環境にインポートすると、アプリと `ya_map.html` が置き換えられます。変更を加えている場合は、インポートする前にエクスポートしてください。

以前の画面は [Images/App01.png](Images/App01.png) です。

## 制限

- アプリから地図に値を渡すだけで、地図を操作した結果をアプリで受け取ることはできません。
- 地図の表示には、Dataverse へのサインインが必要です。サードパーティ Cookie がブロックされるブラウザーでは、表示されないことがあります。

## ライセンスと出典

このリポジトリのライセンスは、[LICENSE](LICENSE) を参照してください。Leaflet のライセンス (BSD 2-Clause) は、[WebResources/leaflet-LICENSE.txt](WebResources/leaflet-LICENSE.txt) を参照してください。

地図は[地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)を使用しています。

---

Copyright (c) 2023 YA-androidapp(https://github.com/yzkn) All rights reserved.
