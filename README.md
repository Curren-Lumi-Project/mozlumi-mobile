# もずるみ（Android）

**もずるみ**（Mozlumi）は、Android 用の日本語入力です。パソコン版の[もずるみ](https://github.com/Curren-Lumi-Project/mozlumi)と同じく Mozc をもとにしていて、スマホの中で動く AI のモデル「[カレンミックス](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf)」（Curren mix v1 small）で、フリック入力と QWERTY のローマ字入力の打ち間違いを直します。

このリポジトリには、配布用の APK と説明だけを置いています。

> いまは β 版（0.1.3）です。うまく動かないところがあるかもしれません。

## できること

- 12 キーのフリック入力（かな・英字・数字）
- QWERTY のかな（ローマ字入力）。設定の「かなは QWERTY（ローマ字入力）」で切り替えます（初めは切）
- QWERTY の英字、記号と絵文字の一覧
- テーマは「ライト」、オレンジの枠の「もずるみカラー」、枠のない「ダーク」。初めは端末に合わせて、明るい表示のときは「ライト」、暗い表示のときは「もずるみカラー」になります
- AI の変換と、打ち間違いの直し。かなのフリックでは、押した場所や指を動かした向きも手がかりにします。AI はスマホの中だけで動きます
- パソコン版と同じ追加辞書 11 種類（アニメ・漫画・ゲーム、地元チェーン店、オーディオなど）。Android 版では、いつも全部オンです
- 打っていないときに、候補の帯から全選択・切り取り・コピー・貼り付け。もずるみは、コピーした中身を読んだり覚えたりしません

## インターネットは「更新を確認」を押したときだけ使います

- 変換はすべてスマホの中で行います。打った文・覚えた言葉・設定を外に送ることはありません
- インターネットにつなぐのは、設定の「更新を確認」を押したときだけです。つなぐ相手は GitHub だけで、新しい版があるかを調べ、あればダウンロードします。GitHub には、Web ページを開いたときと同じように、IP アドレスなどの接続の情報が伝わります
- 自動で更新を確認したり、裏で通信したりはしません
- アプリが求める権限は、日本語入力として動くためのもの（BIND_INPUT_METHOD）、キーを押したときの振動（VIBRATE）、更新のためのもの（INTERNET・REQUEST_INSTALL_PACKAGES）だけです
- 打った文・候補・前の文を、ログに書きません。フリックで押した場所は、その文を打っているあいだだけメモリに置きます

## 動く端末

- Android 10 以上、arm64（64 ビットの ARM）の端末
- AI（カレンミックス）は、対応している CPU を積んだ端末でだけ動きます。対応していない端末では、もずるみが自動で見分けて、AI を使わずにいつもどおり変換します（アプリの画面と設定に、そのことが出ます）。動く端末・動かない端末の例は、[カレンラボのページ](https://note.curren-lumi.blog/mozlumi-android/)にあります
- 動作を確かめた端末：Galaxy S26、Galaxy A56
- AI のモデルが入っているので、APK は約 120 MB あります
- β 版のため、機種によっては打てなくなることがあります。ロック画面で打てなくなったときは、スマホを再起動してください。再起動した直後のロック画面では、スマホに最初から入っているキーボードでパスワードを入れられます

## 入れ方

1. [最新版の APK](https://github.com/Curren-Lumi-Project/mozlumi-mobile/releases/latest/download/Mozlumi_android_arm64.apk)（`Mozlumi_android_arm64.apk`）をダウンロードします。版の番号付きの同じファイルは [Releases](../../releases) にあります
2. Releases にある `.sha256` のファイルの値と、ダウンロードしたファイルの SHA-256 が同じことを確かめます
3. APK を開いて入れます。ダウンロードに使ったアプリ（Chrome など）からのインストールを許可するかを聞かれたら、「設定」で「この提供元のアプリを許可」をオンにします。Galaxy で「自動ブロッカー」がオンのときは、「設定」→「セキュリティおよびプライバシー」→「自動ブロッカー」で、いったんオフにします
4. もずるみを開いて「キーボードを有効にする」で「もずるみ」をオンにし、「キーボードを切り替える」で選びます

0.1.3 からは、設定のいちばん下の「更新を確認」で、新しい版に更新できます。0.1.2 までの版からは、上の手順で新しい版を上から入れてください（設定や覚えた言葉は残ります）。アップデートは、このリポジトリの Releases だけで配ります。自動ではアップデートしません。

新しい版が出たときに知らせがほしいときは、このリポジトリの「Watch」→「Custom」で「Releases」に印を付けてください（GitHub のアカウントが要ります）。もずるみは自動では通信しないので、アプリからはお知らせしません。

## ライセンス

- もずるみ：Mozc・Mozkey と同じく 3-Clause BSD License（サードパーティのものを除く）
- カレンミックス（Curren mix v1 small）：CC BY-SA 4.0。Miwa-Keita の [zenz-v3.2-small](https://huggingface.co/Miwa-Keita/zenz-v3.2-small)（CC BY-SA 4.0）を Curren Lumi Project が追加学習したものです
- 追加辞書：CC BY-SA 4.0。日本語版ウィキペディアと Wikidata の情報をもとに、Curren Lumi Project が選んで作りました
- llama.cpp：MIT License
- 辞書・Material Symbols・アイコンの「も」の字形（Zen Maru Gothic、SIL Open Font License 1.1）など、ほかのものの表示は、アプリの中のライセンスの画面にあります

もずるみは Google のものではありません。Mozc は Google が公開しているオープンソースの日本語入力です。

---

# Mozlumi for Android (English)

Mozlumi is a Japanese input method for Android. Like the [desktop version](https://github.com/Curren-Lumi-Project/mozlumi), it is based on Mozc. An on-device AI model, [Curren mix v1 small](https://huggingface.co/Curren-Lumi-Project/curren-mix-v1-small-gguf), corrects typing mistakes of 12-key flick input and QWERTY romaji input.

This repository holds only the release APK and documents. This is a beta (0.1.3).

- Internet use: Mozlumi connects only when you tap 「更新を確認」 (check for updates) in the settings, and only to GitHub, to look for a new version and download it. As with opening a web page, GitHub receives connection information such as your IP address. What you type, learned words and settings are never sent, and nothing is checked in the background. Permissions: BIND_INPUT_METHOD, VIBRATE, INTERNET and REQUEST_INSTALL_PACKAGES. It does not log what you type.
- Typing correction: for kana flick input, Mozlumi also uses where you pressed and the direction of the flick. This stays in memory only while you are typing that sentence.
- Themes: light, 「もずるみカラー」 (Mozlumi Color, dark with orange outlines) and 「ダーク」 (dark without outlines). By default, Mozlumi follows your device: light, or Mozlumi Color in dark mode.
- Additional dictionaries: the same 11 dictionaries as the desktop version (such as anime, manga and games, local chains, and audio). On Android, all of them are always on.
- Select all, cut, copy and paste from the candidate bar while you are not typing. Mozlumi does not read or keep what you copy.
- Requirements: Android 10 or later, arm64. The AI runs only on devices with a supported CPU. On other devices, Mozlumi detects this and converts without the AI (the app and the settings show this). Tested on Galaxy S26 and Galaxy A56.
- This is a beta, and typing may not work on some devices. If you cannot type on the lock screen, restart your phone: right after a restart, the lock screen uses the keyboard that came with your phone.
- Updates are published only in this repository's Releases. From 0.1.3, you can update with 「更新を確認」 in the settings; from 0.1.2 or earlier, install the new APK over it. To be notified, use Watch → Custom → Releases on this repository (a GitHub account is needed). The app itself does not notify you, because it never connects automatically.
- Licenses: Mozlumi is under the 3-Clause BSD License, like Mozc and Mozkey (except third-party parts). Curren mix v1 small is under CC BY-SA 4.0, fine-tuned by Curren Lumi Project from Miwa-Keita's zenz-v3.2-small (CC BY-SA 4.0). The additional dictionaries are under CC BY-SA 4.0, selected by Curren Lumi Project based on information from Japanese Wikipedia and Wikidata. llama.cpp is under the MIT License. Other notices are in the app's license screen.
- Mozlumi is not a Google product.
