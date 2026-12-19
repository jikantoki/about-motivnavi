# Motivnavi OSへようこそ！

![Motivnavi OS 眠っている2 in 1タブレットを、カーナビに。](htdocs/images/ogp.jpg)

**眠っている2 in 1タブレットを、カーナビに。**

Motivnavi OSは、家に眠らせている中古の2 in 1タブレットをカーナビとして生まれ変わらせるべく発足したプロジェクトです。
日本人のエンジニアである **エノキ電気** によって作成されました。

このリポジトリは、Motivnavi OSの紹介ページ（PWA対応）のソースコードです。

🌐 **ホームページ：<https://motivnavi.enoki.xyz>**
⬇️ **ダウンロード：<https://motivnavi.enoki.xyz/download/>**

---

## 取り付けイメージ

| Android Auto                                                                                                                                           | Mediablue                                                                                                | 設置例                                                                                             | YouTube Cast |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | --- |
| ![車のダッシュボードに取り付けたタブレットで、Android AutoのGoogleマップと音楽プレイヤーを表示している様子](htdocs/images/photos/android-auto-800.jpg) | ![夜の車内で、タブレットにMediablueの再生画面を表示している様子](htdocs/images/photos/mediablue-800.jpg) | ![タブレットを2DINナビの前に被せるように取り付けている様子](htdocs/images/photos/mount-800.jpg)    | ![車内のタブレットに、Motivnavi CastでキャストしたYouTube動画を表示している様子](htdocs/images/photos/youtube-cast-800.jpg) |
| Linux AutoでAndroid Autoを表示。Googleマップでのナビと音楽再生を同時に。                                                                               | Mediablueで、Bluetooth接続したスマホの再生中の楽曲情報を表示。                                           | 使わなくなった2DINナビの上に被せて設置。ダッシュボードの上に置かないので、前方の視界を妨げません。 | Motivnavi CastでYouTubeをキャスト。スマホで操作しながら大画面で楽しめます。 |

## スクリーンショット

| Android Auto                                                          | ホーム画面                                                    | アプリメニュー                                                                                       |
| --------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| ![Android Autoの画面](htdocs/images/screenshots/aa-map-music-800.jpg) | ![ホーム画面](htdocs/images/screenshots/desktop-home-800.jpg) | ![アプリメニュー](htdocs/images/screenshots/desktop-launcher-800.jpg) |
| 音楽の再生とGoogleマップのナビを1画面で同時に表示。                   | 大きな時計と日付、よく使うアプリを並べて表示。                | KDE6 Touch Startで、指でなぞってスクロールしながらアプリを起動。                                                       |

| Motivnavi OSへようこそ                                               | Linux Auto                                                  | レー探 |
| -------------------------------------------------------------------- | ----------------------------------------------------------- | --- |
| ![Motivnavi OSへようこそ](htdocs/images/screenshots/welcome-800.jpg) | ![Linux Auto](htdocs/images/screenshots/linux-auto-800.jpg) | ![レー探でオービス警報](htdocs/images/screenshots/radar-alert-800.jpg) |
| 各機能をワンタップで起動。                                           | USB・Wi-Fiを選んで、ワンクリックでAndroid Autoに接続。      | レー探でオービス警報。近づくと残り距離と今の速度を大きく表示。 |

| Castify                                               | スクリーン設定                                                     | Motivnavi Cast ミラーリング |
| ----------------------------------------------------- | ------------------------------------------------------------------ | --- |
| ![Castify](htdocs/images/screenshots/castify-800.jpg) | ![スクリーン設定](htdocs/images/screenshots/screen-tweaks-800.jpg) | ![Motivnavi Castでスマホのゲームをミラーリング](htdocs/images/screenshots/cast-mirroring-800.jpg) |
| インターネットラジオを聴きながらドライブ。            | カーナビモードにすると、エンジンを切ると自動でスリープし、画面の自動回転もオフに。           | スマホのゲームをミラーリング。もちろんタッチ操作にも対応。 |

## 主な機能

- **充電中の画面点灯キープ**
  カーナビとして長時間画面を表示できるよう、充電中は画面を常に点灯。充電していない間はすぐに画面が暗くなり、最短でスリープに入ります。同梱の **Motivnavi Screentweaks**（スクリーン設定）のカーナビモードでは、車の揺れで画面が勝手に回転しないよう、画面の自動回転もオフになります。
- **スリープ自動復帰の阻止（ベータ）**
  2 in 1タブレットでありがちな、外部入力割り込みによるスリープの自動復帰を阻止。電源ボタンと充電開始でのみ復帰します。
- **Android Autoに対応**
  プリインストールの **Linux Auto** で、USB接続およびWi-FiテザリングでAndroid Autoを使用できます（初回起動時にGoogle SDKのインストールが必要です）。
- **日本語のタッチスクリーンキーボード標準搭載**
  Linuxでは導入が面倒な、日本語入力対応のタッチスクリーンキーボードを標準搭載。
- **Bluetoothで接続した端末からの楽曲再生に対応**
  スマホの音声をMotivnavi OSで再生でき、通話にも対応。**Mediablue** で再生中の楽曲情報も表示できます。
- **インターネットラジオプレイヤー同梱**
  AzuraCast規格に対応したインターネットラジオプレイヤー **Castify** を同梱しています。
- **アップデーターによる簡単アップデート**
  Motivnavi OS独自のアプリは、**Motivnavi Updater** によってワンクリックでアップデートすることができます。
- **オービス・取締りスポット警報**
  プリインストールの **レー探（Linux Radar）** が裏で見張り、オービスや信号無視・一時停止などの取締りスポットに近づくと音と画面でお知らせします。登録しているスポットは Web 版の取締スポット一覧（<https://speed.enoki.xyz>）でも確かめられます。
- **スマホのGPSを自動で転送**
  Androidアプリ **Motivnavi Link** を入れたスマホとBluetoothでつながると、スマホの位置（GPS）が自動でMotivnavi OSに届きます。GPSの無いタブレットでもレー探が使えます。
- **Surface用ドライバーのワンクリックインストール**
  プリインストールの **Surface Driver Installer** を使えば、Surfaceシリーズ向けのドライバー（linux-surface）をワンクリックでインストールできます。
- **スワップの容量をボタンひとつで変更**
  プリインストールの **スワップマネージャー** を使えば、コマンドを打たずにスワップの容量をオフ・500MB・1GB・2GB・4GBから選んで変更できます。
- **KDEデスクトップを採用**
  タッチスクリーンとの相性と軽量さを考えて、**KDE Plasma** を採用しました。
- **KDE Connectでスマホ連携**
  **KDE Connect** を利用することで、まるでWindowsかのようにスマホとMotivnavi OSをリンクすることができます。
- **Motivnavi Castでスマホ画面ミラーリング**
  **Motivnavi Cast** を利用することで、スマートフォンの画面ミラーリング及び遠隔操作が可能となります。もちろんタッチ操作にも対応しています（Android限定、USBデバッグもしくはWi-Fiデバッグ必須）。
- **Motivnavi CastでYouTube Castを使う**
  YouTube Castクライアントがプリインストールされており、スマホで操作しながら大画面でYouTubeを楽しむことができます。
- **タッチでスクロールできるスタートメニュー**
  プリインストールの **KDE6 Touch Start** で、画面いっぱいのアプリメニューを指でなぞってスクロールできます。標準のKDEのメニューのように、なぞるとアイコンを掴んでしまうことはありません。
- **アイコンの巨大化とウィンドウの自動最大化**
  運転中のタッチ操作でもストレスのないよう、アイコンは大きめ、ウィンドウはデフォルトで最大化されます。
- **欲しいアプリは何でもご自由に**
  標準的なLinuxからの派生OSなので、debファイルやaptコマンドでアプリをインストールできます。
- **Waydroidを入れればAndroidアプリも動く**
  別途 **Waydroid** をインストールすれば、Androidアプリも動作します。

## 動作環境

|            | 推奨動作環境                                         | 最低動作環境                        |
| ---------- | ---------------------------------------------------- | ----------------------------------- |
| 検証端末   | Lenovo ThinkPad Helix Ultrabook (2015)               | Fujitsu Q506                        |
| CPU        | Intel Core M-5Y71 1.2GHz 2コア4スレッド              | Atom x5-Z8500 1.4GHz 4コア4スレッド |
| メモリ     | 4GB以上（ブラウザやWaydroidを多用する場合は8GB以上） | 2GB以上 |
| ストレージ | SSD 64GB以上                                         | eMMC 16GB以上 |

### その他必須要件

- x86-64（64ビット）に対応したチップセット（Arm不可）
- スマホと連携する場合は、Wi-Fi及びBluetooth通信環境
- Linuxドライバの関係で内蔵スピーカー/3.5mmジャックが利用できない端末は、USB-3.5mm DAC

> タッチディスプレイのない端末でもご利用いただけますが、タッチディスプレイ環境で使われることを前提に開発されています。

SIMスロットやGPSセンサーを搭載していると、さらに便利です。

## 関連リポジトリ

| 名前                                                                          | 説明                                                               |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Castify](https://github.com/jikantoki/castify)                               | インターネットラジオ視聴クライアント                               |
| [Linux Auto](https://github.com/jikantoki/LinuxAuto)                          | LinuxでAndroid Autoを実行するためのGUI（紹介ページ：[/linux-auto/](https://motivnavi.enoki.xyz/linux-auto/)） |
| [Mediablue](https://github.com/jikantoki/mediablue)                           | LinuxでBluetooth接続先のメディア再生情報を表示させるGUI（紹介ページ：[/mediablue/](https://motivnavi.enoki.xyz/mediablue/)） |
| [Motivnavi Plymouth](https://github.com/jikantoki/motivnavi-plymouth)         | Motivnavi OSの起動画面                                             |
| [Motivnavi Splash](https://github.com/jikantoki/motivnavi-splash) | Motivnavi OSのログイン後のローディング画面 |
| [Motivnavi Penguins Eggs](https://github.com/jikantoki/motivnavi-penguins-eggs-d) | Motivnavi OSのインストール画面及びインストール用スクリプト |
| [Welcome to Motivnavi](https://github.com/jikantoki/motivnavi-welcome)        | Motivnavi OSの全てがわかるスタートアプリ（紹介ページ：[/welcome/](https://motivnavi.enoki.xyz/welcome/)） |
| [Motivnavi Updater](https://github.com/jikantoki/motivnavi-updater)           | Motivnavi OSの独自アプリをワンクリックで最新化できるアップデーター（紹介ページ：[/updater/](https://motivnavi.enoki.xyz/updater/)） |
| [Motivnavi Chromium Settings](https://github.com/jikantoki/motivnavi-chromium-settings) | Chromiumの初期設定（日本語・Google検索・ブックマーク） |
| [Motivnavi Screentweaks](https://github.com/jikantoki/motivnavi-screentweaks) | カーナビ向けに画面設定をカスタマイズできるアプリ（紹介ページ：[/screentweaks/](https://motivnavi.enoki.xyz/screentweaks/)） |
| [KDE6 Touch Start](https://github.com/jikantoki/kde6-touch-start) | タッチでスクロールできるKDE Plasma 6用のフルスクリーンのスタートメニュー（紹介ページ：[/touch-start/](https://motivnavi.enoki.xyz/touch-start/)） |
| [Fcitx5 Osk Ja](https://github.com/jikantoki/fcitx5-osk-ja)                   | KDE Plasma環境で日本語タッチキーボードを使うためのプログラム（紹介ページ：[/osk/](https://motivnavi.enoki.xyz/osk/)） |
| [Surface Driver Installer](https://github.com/jikantoki/surface-driver-installer) | Surface用のドライバーをワンクリックでインストール（紹介ページ：[/surface/](https://motivnavi.enoki.xyz/surface/)） |
| [スワップマネージャー](https://github.com/jikantoki/swap-manager) | スワップの容量を画面から変更（紹介ページ：[/swap/](https://motivnavi.enoki.xyz/swap/)） |
| [Motivnavi Cast](https://github.com/jikantoki/motivnavi-cast) | スマホ画面のミラーリング・遠隔操作とYouTubeキャストの受信（紹介ページ：[/cast/](https://motivnavi.enoki.xyz/cast/)） |
| [Linux Radar（レー探）](https://github.com/jikantoki/linux-radar) | オービス・取締りスポットの警報アプリ（紹介ページ：[/radar/](https://motivnavi.enoki.xyz/radar/)、Web版の取締スポット一覧：<https://speed.enoki.xyz>） |
| [Motivnavi Link](https://github.com/jikantoki/motivnavi-link) | スマホのGPSをBluetoothでMotivnavi OSに自動で転送するAndroidアプリ（紹介ページ：[/link/](https://motivnavi.enoki.xyz/link/)） |
| [About Motivnavi OS](https://github.com/jikantoki/about-motivnavi)            | このWebサイト                                                      |

## 関連プロジェクト

| 名前                                             | 製作者      | 説明                                                         |
| ------------------------------------------------ | ----------- | ------------------------------------------------------------ |
| [Caramel OS](https://caramelos.xyz)              | エノキ電気  | エノキ電気が高校生の時に作った、可愛くて美味しいOS（更新: 2020年） |
| [Neko OS](https://nekoos.architectural-n.net/)   | Neko Senpai | （Android）Pixel向けカスタムROM                              |

## 製作者

**エノキ電気**　何かあればお気軽にご連絡ください。

- Webサイト：<https://enoki.xyz>
- X（Twitter）：[@jikantoki](https://twitter.com/jikantoki)
- GitHub：[jikantoki](https://github.com/jikantoki)

### 制作協力者

| 名前                                  | 担当                               |
| ------------------------------------- | ---------------------------------- |
| [マキマキ](https://makimaki.co.uk)    | 試供品提供、ネットワークエンジニア |
| [ねるる](https://architectural-n.net) | グラフィカルデザイナー             |
| Mania the Gamer                       | ベータテスター                     |

---

## このWebサイトについて（開発者向け）

紹介ページは、Docker上のApacheで配信する静的サイトです（PWA対応）。

### 起動

```bash
docker compose up -d --build
```

ブラウザで <http://localhost:13080/> を開きます。停止は `docker compose down` です。

### ファイル構成

```
.
├── Dockerfile               # httpd:2.4-alpine ベース
├── docker-compose.yml       # 13080 → 80 にポート割り当て
├── apache/
│   └── motivnavi.conf       # MIMEタイプ・圧縮・キャッシュ制御・404ページ指定
└── htdocs/
    ├── index.html           # トップページ
    ├── 404.html             # 404ページ（存在しないURLを開いた時に表示）
    ├── download/
    │   └── index.html       # ダウンロードページ（/download/）
    ├── faq/
    │   └── index.html       # よくある質問ページ（/faq/）
    ├── install/
    │   └── index.html       # インストール方法ページ（/install/）
    ├── about/
    │   └── index.html       # 製作者情報ページ（/about/）
    ├── welcome/ cast/ linux-auto/ mediablue/ updater/ screentweaks/ touch-start/ osk/ surface/ swap/ radar/ link/
    │   ├── index.html       # アプリ紹介ページ（/cast/ など）。それぞれ単体でアプリのホームページとしても動作
    │   └── manifest.webmanifest # 各アプリ紹介ページ用のPWAマニフェスト
    ├── manifest.webmanifest # PWA マニフェスト
    ├── sw.js                # Service Worker（オフライン対応）
    ├── css/style.css
    ├── css/apps.css         # アプリ紹介ページ共通のスタイル（色は各ページの body の --accent で指定）
    ├── js/app.js            # SW登録・背景スライド・機能名のタイプ表示・ハンバーガーメニュー・写真の拡大表示
    ├── icons/               # favicon / 192 / 512 / maskable / apple-touch / エノキ電気ロゴ
    │   └── cast/ linux-auto/ … # 各アプリのアイコン（favicon / 192 / 512 / maskable / apple-touch）
    └── images/
        ├── ogp.jpg / ogp.webp # OGP画像（トップページにも表示）
        ├── wallpaper/       # トップの背景スライド（3秒ごとに切り替え）
        ├── photos/          # 取り付けイメージ写真（800px / 1600px）
        ├── screenshots/     # スクリーンショット（800px / 1600px）
        ├── cast/ linux-auto/ … # 各アプリ紹介ページ用の画像・OGP画像
        └── pwa/             # PWA インストール画面用のスクリーンショット
```

### PWAとしてインストールする

- Chrome / Edge でページを開き、アドレスバーのインストールアイコンからインストールできます。
- 一度開けば、オフラインでも表示できます。

#### 注意：別の端末からアクセスする場合

Service Worker は **HTTPS か localhost** でしか動きません。
`http://192.168.x.x:13080/` のようにLAN内の別端末から開くと、ページは表示されますがPWAとしてはインストールできません。

別端末からインストールしたい場合は、次のどちらかを使ってください。

1. リバースプロキシ（Caddy / nginx など）や Cloudflare Tunnel で HTTPS 化する
2. テスト用途なら、Chrome の `chrome://flags/#unsafely-treat-insecure-origin-as-secure` に `http://<IPアドレス>:13080` を登録する

### 内容を更新したとき

`htdocs/sw.js` の `CACHE_VERSION`（例: `'v1'` → `'v2'`）を上げてから再ビルドすると、インストール済みのアプリにも新しい内容が反映されます。

```bash
docker compose up -d --build
```
