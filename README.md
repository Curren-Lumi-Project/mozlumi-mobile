<p align="center">
  <img src="images/icon.png" width="112" height="112" alt="Mozlumi for Android icon">
</p>

# Mozlumi for Android（もずるみ）

[日本語](#日本語) | [English](#english)

---

## 日本語

もずるみ（Mozlumi）の Android 版は、Android 用の非公式の日本語入力です。[パソコン版のもずるみ](https://github.com/Curren-Lumi-Project/mozlumi) と同じく [google/mozc](https://github.com/google/mozc) をもとにしていて、スマホの中で動く AI のモデル「[カレンミックス](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf)」（Curren mix v1 small）で、フリック入力と QWERTY のローマ字入力の打ち間違いを直します。Curren Lumi Project（カレン ルミリア、略して「かれるみ」）が管理しています。Mozkey および Google とは関係ありません。

ダウンロードと使い方は、カレンラボの [もずるみ（Mozlumi）Android版](https://note.curren-lumi.blog/mozlumi-android/) にまとめています。

**最新版のダウンロード**: [Android 版（APK）](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest/download/Mozlumi_android_arm64.apk)

> **対応機種について**: フリックの打ち間違いは、スマホの中の AI（カレンミックス）が直しています。AI が動かない機種では、変換はできますが、もずるみの良さはほとんど出ません。入れる前に、[カレンラボのページ](https://note.curren-lumi.blog/mozlumi-android/#cpu) で対応機種を確かめてください。

> **β 版です**: いまは 0.1.5 です。うまく動かないところがあるかもしれません。このリポジトリには、配布用の APK と説明だけを置いています。

> **外部との通信について**: 通信するのは、設定の「更新を確認」を押したときだけです（GitHub）。AI の変換を含め、変換はすべてスマホの中で行い、打った文・覚えた言葉・登録した単語・設定を外部に送ることはありません。

### 主な機能

- **キーボード**: 12 キーのフリック入力（かな・英字・数字）と、QWERTY の英字、記号と絵文字の一覧があります。設定の「かなは QWERTY（ローマ字入力）」をオンにすると、かなをローマ字で打てます（初期設定はオフ）
- **打ち間違いの直しと AI の変換（カレンミックス）**: フリックとローマ字の打ち間違いを推測して、直した候補を出します。かなのフリックでは、押した場所や指を動かした向きも手がかりにします（その文を打っているあいだだけメモリに置き、保存しません）
- **追加辞書**: アニメ・漫画・ゲーム、地元チェーン店、オーディオなど、パソコン版と同じ 11 種類の辞書が入っています。Android 版では、いつも全部オンです
- **絵文字の候補**: よみを打つと、絵文字も候補に出ます
- **単語登録**: 設定の「単語登録」で、よみと単語を登録できます（50,000 件まで）。Gboard で書き出した単語リストの取り込みと、バックアップの書き出しもできます
- **候補の帯からの編集**: 打っていないときに、全選択・切り取り・コピー・貼り付けができます。コピーした中身を読んだり覚えたりしません
- **テーマ**: 「ライト」、オレンジの枠の「もずるみカラー」、枠のない「ダーク」から選べます。初期設定は端末に合わせて、明るい表示のときは「ライト」、暗い表示のときは「もずるみカラー」になります

### インストール

[最新版の APK](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest/download/Mozlumi_android_arm64.apk) をダウンロードして開いてください。版の番号が付いた `Mozlumi_v…_android_arm64.apk` も [最新のリリース](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest) にあります（中身は同じです）。

- ダウンロードに使ったアプリ（Chrome など）からのインストールを許可するかを聞かれたら、「設定」で「この提供元のアプリを許可」をオンにしてください
- Galaxy で「自動ブロッカー」がオンのときは、入れられません。「設定」→「セキュリティおよびプライバシー」→「自動ブロッカー」で、いったんオフにしてください
- 入れたあと、もずるみを開いて「キーボードを有効にする」で「もずるみ」をオンにし、「キーボードを切り替える」で選びます
- 対応しているのは、Android 14 以上、arm64（64 ビットの ARM）の端末だけです。Android 13 にも入れられますが、サポート外です。動作を確認しているのは Galaxy S26 と Galaxy A56 です。AI のモデルが入っているので、APK は約 120 MB あります
- AI（カレンミックス）は、対応している CPU を積んだ端末でだけ動きます。対応していない端末でも変換はできますが、フリックの打ち間違いはほとんど直せません。AI が動かないことは、アプリの画面と設定に出ます。動く端末・動かない端末の例は、[カレンラボのページ](https://note.curren-lumi.blog/mozlumi-android/) にあります
- β 版のため、機種によっては打てなくなることがあります。ロック画面で打てなくなったときは、スマホを再起動してください。再起動した直後のロック画面では、スマホに最初から入っているキーボードでパスワードを入れられます
- ファイルの SHA-256 は、リリースの説明と `.sha256` のファイルにあります

### アップデート

設定のいちばん下の「更新を確認」で、新しい版があるかを調べて更新できます。自動では確認しません。

- **0.1.2 までの版から**: このボタンがないので、最新版の APK をダウンロードして、上から入れてください。設定や覚えた言葉は残ります
- **お知らせがほしいとき**: このリポジトリの「Watch」→「Custom」で「Releases」に印を付けてください（GitHub のアカウントが要ります）。アプリからはお知らせしません

アップデートは、このリポジトリの Releases だけで配ります。

### 権限と通信

- アプリが求める権限は、日本語入力として動くためのもの（BIND_INPUT_METHOD）、キーを押したときの振動（VIBRATE）、更新のためのもの（INTERNET・REQUEST_INSTALL_PACKAGES）だけです
- 「更新を確認」でつなぐ相手は GitHub だけです。GitHub には、Web ページを開いたときと同じように、IP アドレスなどの接続の情報が伝わります。裏で通信することはありません
- 打った文・候補・前の文を、ログに書きません

### ライセンス・クレジット

アプリは、個人でも仕事でも無料で使えます。

- Curren Lumi Project が作った部分の複製・改変・再配布・解析（リバースエンジニアリング）と、APK の再配布は、許可なくできません。紹介していただくときは、このページかカレンラボのページへのリンクでお願いします
- Mozc・Mozkey など、ほかのライセンスの部分は、それぞれのライセンスのままです
- 0.1.3（Build 31）までの版は、配布したときのライセンスのままです

詳しくは [LICENSE](LICENSE) と、アプリの中のライセンスの画面を参照してください。

使っているもの：

- [Mozc](https://github.com/google/mozc) — Google
- [Mozkey](https://github.com/koyasi777/mozkey) — koyasi777
- AI のモデル [Curren mix v1 small](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf) — Miwa-Keita の [zenz-v3.2-small](https://huggingface.co/Miwa-Keita/zenz-v3.2-small) を Curren Lumi Project が追加学習（CC BY-SA 4.0）
- 追加辞書 — 日本語版ウィキペディアと Wikidata の情報をもとに Curren Lumi Project が選んで作成（CC BY-SA 4.0）
- llama.cpp — MIT License
- 辞書・Material Symbols など、ほかのものの表示は、アプリの中のライセンスの画面にあります

---

## English

Mozlumi for Android is an unofficial Japanese input method for Android. Like [the desktop version of Mozlumi](https://github.com/Curren-Lumi-Project/mozlumi), it is based on [google/mozc](https://github.com/google/mozc). An AI model running on your phone, [Curren mix v1 small](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf), corrects typing mistakes in flick input and QWERTY romaji input. It is maintained by Curren Lumi Project (Curren Lumilia) and is not affiliated with Mozkey or Google.

Download and usage guide (in Japanese): [Mozlumi for Android on カレンラボ](https://note.curren-lumi.blog/mozlumi-android/)

**Download the latest version**: [Android (APK)](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest/download/Mozlumi_android_arm64.apk)

> **Supported devices**: The AI running on your phone (Curren mix) corrects flick typing mistakes. On devices that cannot run the AI, conversion still works, but you will see little of what makes Mozlumi useful. Before installing, check the supported devices on [カレンラボ](https://note.curren-lumi.blog/mozlumi-android/#cpu) (in Japanese).

> **This is a beta**: the current version is 0.1.5, and some things may not work well. This repository holds only the release APK and documents.

> **Network access**: Mozlumi uses the network only when you tap 「更新を確認」 (check for updates) in the settings (GitHub). All conversion, including AI conversion, runs on your phone; what you type, learned words, registered words and settings are never sent anywhere.

### Features

- **Keyboards**: 12-key flick input (kana, letters and numbers), a QWERTY keyboard for letters, and lists of symbols and emoji. Turn on 「かなは QWERTY（ローマ字入力）」 in the settings to type kana in romaji (off by default)
- **Typing correction and AI conversion (Curren mix)**: guesses typing mistakes in flick and romaji input and offers corrected candidates. For kana flick input, Mozlumi also uses where you pressed and the direction of the flick (kept only in memory while you are typing that sentence, never saved)
- **Additional dictionaries**: the same 11 dictionaries as the desktop version, such as anime, manga and games, local chains, and audio. On Android, all of them are always on
- **Emoji candidates**: type a reading, and emoji also appear among the candidates
- **User dictionary**: register words with their readings in 「単語登録」 in the settings (up to 50,000). You can also import word lists exported from Gboard, and export a backup
- **Editing from the candidate bar**: select all, cut, copy and paste while you are not typing. Mozlumi does not read or keep what you copy
- **Themes**: light, 「もずるみカラー」 (Mozlumi Color, dark with orange outlines) and 「ダーク」 (dark without outlines). By default, Mozlumi follows your device: light, or Mozlumi Color in dark mode

### Installation

Download [the latest APK](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest/download/Mozlumi_android_arm64.apk) and open it. The numbered `Mozlumi_v…_android_arm64.apk` is also in [the latest release](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest) (the same file).

- If you are asked whether to allow installs from the app you downloaded it with (such as Chrome), turn on "Allow from this source" in the settings
- On Galaxy devices, the APK cannot be installed while Auto Blocker is on. Turn it off for a while in Settings → Security and privacy → Auto Blocker
- After installing, open Mozlumi, turn it on with 「キーボードを有効にする」, and choose it with 「キーボードを切り替える」
- Supports Android 14 or later, arm64 only. It can be installed on Android 13, but Android 13 is not supported. Tested on Galaxy S26 and Galaxy A56. The APK is about 120 MB because it includes the AI model
- The AI (Curren mix) runs only on devices with a supported CPU. On other devices, conversion still works, but most flick typing mistakes are not corrected. The app and the settings say when the AI cannot run. Examples of supported and unsupported devices are on [カレンラボ](https://note.curren-lumi.blog/mozlumi-android/) (in Japanese)
- This is a beta, and typing may not work on some devices. If you cannot type on the lock screen, restart your phone. Right after a restart, the lock screen uses the keyboard that came with your phone, so you can enter your password
- The SHA-256 of the files is in the release notes and the `.sha256` file

### Updates

Tap 「更新を確認」 at the bottom of the settings to check for a new version and update. Mozlumi never checks automatically.

- **From 0.1.2 or earlier**: these versions do not have the button. Download the latest APK and install it over the old version. Your settings and learned words are kept
- **To be notified**: choose "Watch" → "Custom" → "Releases" on this repository (a GitHub account is needed). The app itself does not notify you

Updates are published only in this repository's Releases.

### Permissions and network access

- The app asks only for the permission to work as an input method (BIND_INPUT_METHOD), vibration on key presses (VIBRATE), and updates (INTERNET and REQUEST_INSTALL_PACKAGES)
- 「更新を確認」 connects only to GitHub. As with opening a web page, GitHub receives connection information such as your IP address. Nothing is sent in the background
- Mozlumi does not log what you type, the candidates or the preceding text

### License and credits

The app is free to use, for personal or business purposes.

- You may not copy, modify, redistribute or reverse engineer the parts made by Curren Lumi Project, or redistribute the APK, without permission. Please link to this page or the カレンラボ page instead
- Mozc, Mozkey and other parts under their own licenses remain under those licenses
- 0.1.3 (Build 31) and earlier remain under the license they were distributed with

See [LICENSE](LICENSE) and the license screen in the app for details.

Mozlumi for Android uses:

- [Mozc](https://github.com/google/mozc) — Google
- [Mozkey](https://github.com/koyasi777/mozkey) — koyasi777
- AI model [Curren mix v1 small](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf) — fine-tuned by Curren Lumi Project from Miwa-Keita’s [zenz-v3.2-small](https://huggingface.co/Miwa-Keita/zenz-v3.2-small) (CC BY-SA 4.0)
- Additional dictionaries — selected by Curren Lumi Project based on information from Japanese Wikipedia and Wikidata (CC BY-SA 4.0)
- llama.cpp — MIT License
- Notices for the dictionaries, Material Symbols and others are in the license screen in the app
