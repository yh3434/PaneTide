<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <b>日本語</b> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a></p>

<img width="100%" alt="PaneTide · ドラッグひとつで、画面を分割" src="../media/ja/cover.png">

<p align="center"><a href="https://panetide.pages.dev/ja/">公式サイトと使い方</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip"><strong>↓ Mac 版をダウンロード</strong></a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/tag/v0.3.0">v0.3.0</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases">すべてのリリース</a> &nbsp; · &nbsp; <a href="#license">購入と認証</a></p>

**PaneTide は Mac のメニューバーから使えるウインドウ管理アプリです。** タイトルバーをドラッグすると、画面の端にお気に入りのレイアウトが並びます。プレビューを見て、好きな場所で放すだけ。キーボードだけでも操作できます。

**macOS 13 以降 · Apple シリコンと Intel に対応 · 7 日間無料 · Mac 1 台につき 6 人民元の買い切り**

## 左で資料を読み、右でメモを取る

![資料を左の 3 分の 2 に置き、Shift キーを押しながらメモを右の 3 分の 1 に移す例](../media/ja/split.gif)

最初のウインドウを左 ⅔ のアイコンにドロップします。次のウインドウは **Shift** を押しながら同じアイコンへ。プレビューが残りの右 ⅓ に切り替わります。**⌃⌥Z** で取り消せます。

## 自分に合ったレイアウト

- **16 種類のプリセット。** 左右の半分、3 分割、四隅、中央、画面いっぱいの配置に対応。星を付けるとドラッグパネルに表示されます。
- **グリッドで範囲を指定。** 最大 24 列 × 24 行。ドラッグで囲んだ範囲を一度だけ使うことも、余白や間隔を調整して保存することもできます。
- **複数のディスプレイ。** 画面ごとにお気に入りを選択。前後の画面に移動したり、画面外のウインドウを戻したりできます。
- **元の位置を復元。** 起動中は直近 50 回まで取り消せます。レイアウトとショートカットの読み込み、書き出しにも対応します。
- **7 言語。** 初期設定はシステムに従います。「一般 → 表示言語」または左下の地球アイコンで変更できます。

<p align="center"><a href="../media/ja/layout.png"><img width="63%" alt="マイレイアウト" src="../media/ja/layout.png"></a> &nbsp; <a href="../media/ja/menu.png"><img width="33%" alt="メニューバー" src="../media/ja/menu.png"></a></p>

[マイレイアウト](../media/ja/layout.png)  ·  [メニューバー](../media/ja/menu.png)  ·  [編集画面](../media/ja/editor.png)  ·  [グリッド](../media/ja/quick.png)  ·  [ダークモード](../media/ja/dark.png)

## 標準ショートカット

- **⌃⌥ ←  /  ⌃⌥ →**　左半分 / 右半分
- **⌃⌥ ↑  /  ⌃⌥ ↓**　画面いっぱい / 中央
- **⌃⌥ Return**　レイアウトを検索し、矢印キーで選んで Return で確定
- **⌃⌥ G**　グリッドを開く
- **⌃⌥ Z**　直前の配置を取り消す

## ダウンロードとインストール

| ファイル | 内容 |
| --- | --- |
| [**PaneTide-0.3.0-Universal.zip**](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip) | 2.08 MiB · 両方のチップに対応 |
| [SHA256SUMS.txt](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/SHA256SUMS.txt) | ダウンロードの整合性を確認するためのファイル（任意） |

GitHub の **Source code** には説明と画像のみが入っています。アプリは表の先頭の ZIP に含まれます。

> [!IMPORTANT]
> バージョン 0.3.0 はアドホック署名で、Apple の公証を受けていません。macOS が初回起動を制限する場合があります。入手元とチェックサムを確認のうえ、Apple の案内をお読みください。マルウェアや破損の警告が出た場合はインストールを中止してください。 [Apple Support](https://support.apple.com/ja-jp/102445)

1. ZIP を展開して **PaneTide.app** を「アプリケーション」に移動します。更新時は旧版を終了して同じ場所で置き換えます。
2. 案内に従い「システム設定 → プライバシーとセキュリティ」でウインドウ操作を許可します。Ventura では「アクセシビリティ」です。配置に画面収録の許可は不要です。
3. 「マイレイアウト」の練習用ウインドウをドラッグするか、通常のウインドウで試します。設定はメニューバーから開けます。

<details>
<summary>SHA-256 の確認方法</summary>

両方のファイルを元の名前のまま「ダウンロード」に保存します。ターミナルで以下の 2 行を実行して `OK` を確認します。不一致の場合はインストールを中止してください。

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

</details>

<a id="license"></a>

## 購入と認証

ウインドウ操作を初めて許可してから 7 日間は無料です。カード登録や自動課金はありません。終了後もレイアウトとショートカットは残ります。

1. **PaneTide → 購入と認証** で「メール作成」を選ぶか、「購入情報をコピー」で全文をアプリ内の宛先に送ります。
2. メールにはこの Mac 専用のデバイスコードが含まれます。返信に従って **6 人民元** をお支払いください。販売者が入金確認後に認証コードを返信します。
3. コード全体をペーストして「認証」をクリックします。Mac 1 台で無期限に利用でき、認証後はオフラインでも動作します。

## よくある質問

**許可しても再び許可を求められる場合**　アプリを再起動します。改善しない場合は「一般 → アプリを表示」で場所を確認してから終了し、権限リストで PaneTide の古い項目だけを削除します。「+」で同じアプリを選び直してください。

**再インストール・紛失・機種変更**　デバイスコードが変わらなければ以前の認証コードを再利用できます。認証済みのアプリからコピーもできます。紛失時、基板交換時や別の Mac への移行は、元の注文情報を添えて「購入と認証」から再発行をご依頼ください。

**プレビューどおりにならない場合**　フルスクリーンを解除してください。ダイアログや固定サイズ、最小サイズのあるウインドウには制限があります。

**プライバシー**　配置、認証情報、取り消し履歴は Mac に保存されます。購入メールはご自身で送信し、元のハードウェア ID は含まれません。ウインドウ撮影には別の許可が必要です。公開の場にデバイスコード、認証コード、注文情報やメールアドレスを投稿しないでください。

---

<p align="center"><a href="https://github.com/yh3434/PaneTide/releases">すべてのリリース</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/issues">問題を報告</a></p>
