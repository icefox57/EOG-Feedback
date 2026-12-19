[English](https://github.com/icefox57/EOG-Feedback) · [简体中文](README.zh-CN.md) · **日本語**

# Echoes of Greed: Chaos Void

[**Patreon で EOG を支援する**](https://www.patreon.com/icefox57) · [X で @icefox_lab をフォロー](https://x.com/icefox_lab) · [itch.io のゲームページ](https://icefoxlab.itch.io/echoes-of-greed)

[![Godot 版のタイトル画面。公式ロゴと、夕暮れの街に浮かぶブラックホール](media/title-ja.webp)](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

**ブラックホールの周りに再建された街で、新しい暮らしを始める。** 街を歩き、登場人物たちの物語を追い、封鎖線の向こうへ踏み込むかを決める。Icefox Lab が制作する、ビジュアルノベルとドット絵 RPG を組み合わせた作品です。

[Patreon でアップデート映像を見る](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006) · [報告ガイド](#reporting-guide)

> **開発中・18歳以上対象** Godot 版は未配布です。配布のお知らせは itch.io でご確認ください。旧 Ren’Py 版のセーブデータは引き継げません。

## Live2D で動く登場人物たち

![呼吸、まばたき、軽い動きを見せる10人の Live2D キャラクター](media/live2d-cast.webp)

主要キャラクターの対応衣装に Live2D の立ち絵を用意しました。衣装の違いだけでなく、表情や髪の揺れ、待機中の動きも見られます。

[キャラクター紹介映像をダウンロード（MP4）](https://raw.githubusercontent.com/icefox57/EOG-Feedback/main/media/live2d-cast.mp4)

## 自分の PC で動かす、キャラクターとの会話

![Heart-to-Heart の実機映像。リアナが英語で返答する](media/local-ai-conversation.gif)

「Heart-to-Heart」では、リアナやセリアが本人の性格に沿って返答します。PC 本体または LAN 内で動く対応モデルを接続でき、会話の記憶はセーブデータに保存されます。返答に合わせて表情や対応衣装が変わることもあります。英語・中国語・日本語に対応しています。

## 街を自分の足で歩く

[![ブラックホールの前で両手に浮かぶ商業地区のミニチュア。ゲーム内の3Dツアーより](media/world-tour.webp)](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

高架下から商店街へ。屋敷、病院、学校、駅も、自分で歩ける 3D の空間になりました。そこを歩くのは、これまでと同じドット絵のキャラクターたちです。

[3D マップツアーを Patreon で見る](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

## Echo Clash：一つの手札、三つのタイミング

![Echo Clash の実機映像。三段階の攻防で敵の行動を中断し、最後に技が別枠で発動する](media/echo-clash.gif)

役を作るだけでなく、**どのタイミングでどのカードを出すか**が勝負です。敵の溜めを中断できることもあれば、三手目の後にセットした技が発動することもあります。

[一連の攻防をダウンロード（MP4）](https://raw.githubusercontent.com/icefox57/EOG-Feedback/main/media/echo-clash.mp4) · [大規模アップデートの開発ログ](https://icefoxlab.itch.io/echoes-of-greed/devlog/1880543/eog-milestone-live2d-characters-local-ai-and-a-new-combat-system)

<a name="reporting-guide"></a>

## 不具合報告・改善提案の書き方

[**不具合を報告**](https://github.com/icefox57/EOG-Feedback/issues/new?template=bug-report.yml) · [**改善を提案**](https://github.com/icefox57/EOG-Feedback/issues/new?template=feature-request.yml) · [既存の Issue を検索](https://github.com/icefox57/EOG-Feedback/issues)

投稿前に同じ内容がないか検索してください。同じ不具合なら、既存の Issue にバージョンや再現条件を追記してください。**1 Issue に1件、専用フォームのタイトル接頭辞と項目名は変更しないでください。** 回答は日本語・英語・中国語で書けます。重要な手順やエラーは画像だけでなく、本文にも記載してください。

### 不具合報告

タイトル形式：**`[Bug] [場所・機能] 起きたことを一言で`**。例：**`[Bug] [屋敷] 椅子から立つと再び座れなくなる`**。フォームに `[Bug]` が入っているので、その後に追記してください。

| フォーム項目 | 書く内容 |
| --- | --- |
| Build version / ゲームのバージョン **（必須）** | バージョン番号またはビルド日付。どちらも分からない場合は `Unknown`。 |
| Platform / 動作環境 **（必須）** | OS と、入力に関係する場合は使用した機器。例：Windows 11、Xbox コントローラー。 |
| Location or feature / 発生場所・機能 | シーン、クエスト、メニュー、またはシステム。例：屋敷 → 主人公の部屋。 |
| Steps to reproduce / 再現手順 **（必須）** | 必要な前提と最短の手順を番号付きで。例：1. 椅子に座る。2. 立つ。3. もう一度座ろうとする。 |
| Expected result / 期待した結果 **（必須）** | 例：「座る」の表示がもう一度出る。 |
| Actual result / 実際の結果 **（必須）** | 例：3回とも表示されなかった。部屋を出入りすると直る。クラッシュ、進行不能、進捗の消失もここに記載。 |
| Optional evidence / 補足資料 | 短いエラー文または露骨な内容を含まない切り抜き画像。物語の内容にはネタバレ注意を付けてください。 |

### 改善提案

タイトル形式：**`[Suggestion] [場所・機能] 希望する変更`**。例：**`[Suggestion] [設定] 前回のテキスト速度を保持してほしい`**。`[Suggestion]` はフォームが自動で入れます。

| フォーム項目 | 書く内容 |
| --- | --- |
| Part of the game / 対象の機能 **（必須）** | 例：ビジュアルノベル → 設定。 |
| What are you trying to do? / 解決したい問題 **（必須）** | 例：前回と同じ速度で読みたいが、起動のたびに再設定が必要。 |
| What change would help? / 希望する変更 **（必須）** | 例：最後に設定したテキスト速度を、再起動後も保持してほしい。実装方法の提案は不要です。 |
| Optional examples / 補足 | 困る場面、頻度、現在の回避方法など。 |

**Issue は公開されます。** セーブデータ、未編集のログ、認証情報、個人情報、露骨な画像は添付しないでください。提案の受付は実装を約束するものではありません。

[**Patreon で EOG を支援する**](https://www.patreon.com/icefox57) · [X で @icefox_lab をフォロー](https://x.com/icefox_lab) · [itch.io のゲームページ](https://icefoxlab.itch.io/echoes-of-greed) · [開発ログ一覧](https://icefoxlab.itch.io/echoes-of-greed/devlog)
