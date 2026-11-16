# レッドストーン回路配布ページ

YouTubeで紹介したレッドストーン回路のワールドやLitematicaの設計図を配布するためのサイトです。
Java版・統合版の両方に対応し、解説動画をページ内で再生できます。

**▶ 公開ページ: https://kyouju-redstone.github.io/rs-circuit-download/**

## 特長

- Java版・統合版を1つのカードにまとめて案内（エディションごとにダウンロードボタンを表示）
- 解説動画（YouTube）をカード内で再生。Java版 / 統合版で別々の動画に切り替え可能
- 回路名・説明・バージョンでの検索（ひらがな / カタカナ、全角 / 半角、大文字 / 小文字の違いを区別しない）
- Java版 / 統合版での絞り込み
- GitHub Releases のファイルなら、ダウンロード数とアップロード日時を自動で表示
- 回路は **回路名の昇順**（五十音順など）で自動的に並びます。`config.json` の並び順は関係ありません
- 回路ごとの専用リンク（`…/#回路のid`）。YouTube の概要欄などに貼れます
- スマホ〜PCまで、画面幅に合わせてレイアウトが変わるレスポンシブ対応
- 回路の追加・修正は `config.json` を編集するだけ（HTML / JS は触らなくてよい）

## ファイル構成

```
.
├── index.html      ページ本体
├── config.json     回路の一覧とチャンネル情報（ふだん編集するのはここだけ）
├── css/
│   └── style.css   見た目
└── js/
    └── index.js    config.json の読み込み・表示・検索などの処理
```

ビルドは不要です。HTML / CSS / JavaScript だけで動きます。

## 回路を追加する

ワールドや設計図のファイルを Releases にアップロードし、そのファイルへのリンクを `config.json` に書きます。

### 1. Releases にファイルをアップロードする

リポジトリの **Releases → Draft a new release** で、配布するファイル（`.zip` / `.7z` / `.mcworld` / `.litematic` など）を添付して公開します。
ファイルのリンクは次の形になります。

```
https://github.com/ユーザー名/リポジトリ名/releases/download/タグ/ファイル名
```

> **注意**: リポジトリが公開（public）でないと、ダウンロード数などを取得できません。

### 2. config.json に書く

`config.json` は `channel`（チャンネル情報）と `worlds`（回路の一覧）の2つでできています。

```json
{
  "channel": {
    "name": "きょうじゅ",
    "url": "https://www.youtube.com/@Kyouju_Redstone",
    "icon": "",
    "role": "回路配布者"
  },
  "worlds": [
    {
      "id": "farm",
      "title": "全自動農場ワールド",
      "description": "作物と動物の自動農場を並べたワールドです。",
      "downloads": {
        "java": {
          "version": "1.21 以降",
          "youtube": "動画のID",
          "contents": ["world"],
          "url": "https://github.com/ユーザー名/リポジトリ名/releases/download/v1.0/farm-java.zip"
        },
        "bedrock": {
          "version": "1.21 以降",
          "youtube": "動画のID",
          "contents": ["world"],
          "url": "https://github.com/ユーザー名/リポジトリ名/releases/download/v1.0/farm-bedrock.mcworld"
        }
      }
    }
  ]
}
```

### 項目の説明

#### `channel`（YouTubeチャンネルの案内枠）

| 項目 | 説明 |
| --- | --- |
| `name` | チャンネル名 |
| `url` | チャンネルのURL。空にするとYouTubeアイコンのボタンが出ない |
| `icon` | アイコン画像のパス（例: `"img/icon.png"`）。空ならチャンネル名の頭文字を丸で表示 |
| `role` | 名前の横に出す肩書き（例: `"回路配布者"`）。空なら出ない |

`channel` ごと消すと、案内枠そのものが表示されません。

#### `worlds`（回路の一覧。1つの回路 = 1つのカード）

| 項目 | 説明 |
| --- | --- |
| `id` | この回路専用リンクの名前。**半角の英小文字・数字・ハイフンのみ**、回路ごとに別の名前にする |
| `title` | 回路の名前 |
| `description` | 説明文 |
| `downloads` | `java`（Java版）と `bedrock`（統合版）のうち、あるものだけ書く。片方だけの回路なら、もう片方は消してOK |

#### `downloads` の中身（`java` / `bedrock` 共通）

| 項目 | 説明 |
| --- | --- |
| `version` | 対応バージョン。`"1.21 以降"` のように書く（省略可） |
| `youtube` | そのエディションの解説動画のID（URLの `v=` の後ろ11文字）。空なら「動画は準備中」と表示 |
| `contents` | ファイルの中身。`["world"]` / `["litematica"]` / `["world", "litematica"]`。zip か 7z かなど、圧縮形式とは関係ない。省略するとラベルは出ない |
| `url` | ダウンロードするファイルへのリンク（**1つだけ**） |

## ダウンロード数・アップロード日時の表示

`url` が GitHub Releases のファイルなら、ボタンの中にダウンロード数とアップロード日時が表示されます。設定は不要です。

- `…/releases/download/タグ/ファイル名` と `…/releases/latest/download/ファイル名` の両方の形に対応しています
- 取得には GitHub の公開 API を使います。ログインなしの利用は **1時間に60回まで**（見ている人のIPごと）の制限があるため、取得した結果は **10分間** ブラウザに保存して再利用します
- 取得できなかったときは「—」と表示されます。「—」にマウスを載せると理由が出ます
- ダウンロード数は、そのファイルがダウンロードされた回数です。Releases のページなど、このページ以外からのダウンロードも含みます。自動で付く「Source code」の zip は数えません
- `url` が `USERNAME` のままの仮のURLのときは、GitHub に問い合わせません

## 回路ごとの専用リンク

`id` を使って、特定の回路までスクロールするリンクを作れます。

```
https://kyouju-redstone.github.io/rs-circuit-download/#door
```

各カードの鎖のアイコンを押すと、その回路のリンクがコピーされます。検索や絞り込みで隠れている回路へのリンクを開いたときは、検索・絞り込みを自動で解除して表示します。

## 公開する（GitHub Pages）

1. リポジトリの **Settings → Pages** を開く
2. **Source** を「Deploy from a branch」にし、ブランチ（`main`）とフォルダ（`/ (root)`）を選んで保存
3. 数分後、`https://ユーザー名.github.io/リポジトリ名/` で公開されます

## 使っている外部サービス

- **GitHub API**: ダウンロード数・アップロード日時の取得
- **YouTube**: 解説動画の埋め込み（`youtube-nocookie.com`）とサムネイル（`i.ytimg.com`）
- **Google Fonts**: Inter / Noto Sans JP / Zen Maru Gothic

## 注意

- 配布しているワールド・設計図の再配布はご遠慮ください。
- Minecraft は Mojang Studios の商標です。このページは非公式です。
