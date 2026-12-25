# VietJap ｜ 在日ベトナム人向けの代替レシピ提案アプリ

**VietJap**は、日本で入手しにくいベトナム料理の食材を、日本で入手しやすい食材に置き換えたレシピを提案するWebアプリケーションです。料理の閲覧から代替食材の選択、カート追加、注文手続きまでを一つのサービスで行えるように設計しました。

2025年8月にハノイ工科大学で開催された[グローバルPBL（課題解決型学習）](https://eng.shibaura-it.ac.jp/topics/2767/)で、日本人学生2名・ベトナム人学生2名の計4名で共同開発しました。本リポジトリはチーム開発の成果物をもとに、個人ポートフォリオ用に整理したものです。

## デモ動画（日本語字幕付き）

https://github.com/user-attachments/assets/867765dc-8986-4490-a67d-fdbc5ff377c9

- [高画質版の動画（MP4）](movie/VietJap_demo.mp4)
- [作品概要資料（PDF）](summary.pdf)

## 開発情報

| 項目 | 内容 |
| --- | --- |
| 開発期間 | 2025年8月3日〜8月17日（約2週間） |
| 開発体制 | 4名（日本人学生2名、ベトナム人学生2名） |
| 対象ユーザー | 日本で生活するベトナム人 |
| フロントエンド | HTML / CSS / JavaScript / Bootstrap 5 |
| バックエンド | Python / Django |
| データベース | SQLite3 |
| バージョン管理 | Git / GitHub |

## 自身の担当箇所

企画・設計・実装・発表に参加し、主に料理詳細ページとそのデータベース設計、カート連携の実装を担当しました。

### フロントエンド

- **[料理詳細ページ](source/templates/vietnamese-food-detail.html)** — Djangoテンプレートで料理画像、説明、食材、調理手順を動的に表示。
- **タブ切り替え** — Bootstrapを用い、食材（本来の食材・代替食材）、調理手順、注意点を同一画面で閲覧できるように実装。
- **料理画像の拡大表示** — Lightboxを導入し、料理画像をクリックすると拡大表示できるように実装。
- **非同期カート連携** — 選択された代替食材のIDを取得し、未選択時のバリデーションを行ったうえでFetch APIからサーバーへ送信。応答に応じてカート画面への遷移やエラー表示を行う処理を実装。

### バックエンド

- **[料理・食材のデータモデル設計](source/dish/models.py)** — Dish、Ingredient、DishIngredientの3モデルを定義し、料理と食材の多対多の関係を管理。
- **[管理画面の設定](source/dish/admin.py)** — 料理・食材・関連付けをDjango管理画面から追加・変更できるようにモデルを登録。
- **担当機能のデバッグ・動作確認** — 画面表示、食材取得、カートとの連携を確認し、問題の修正を行った。

## 開発背景・制作意図

在日ベトナム人には、母国の料理を作りたくても日本の身近なスーパーで必要な食材を入手しにくい、言語の違いから食材を探しづらいといった課題があります。特に生活費に余裕が少ない場合、専門店で食材を購入したり外食したりすることも負担になり得ます。

そこで、身近な食材でベトナム料理を再現できるレシピと、その食材を選択・注文するための機能を組み合わせました。ベトナム人学生との共同開発を通じて、日本側だけでは気づきにくい課題やニーズを取り入れることも意識しました。

## 主な機能

| 機能 | 内容 |
| --- | --- |
| 料理一覧・詳細 | 料理の説明、画像、調理手順、注意点を閲覧 |
| 代替レシピ提案 | 登録済みの本来の食材（Origin）と代替食材（Alter）を表示 |
| ユーザー認証 | 会員登録・ログイン・ログアウト |
| カート | 代替食材の追加、数量の増減・削除、合計金額の計算 |
| 注文 | 氏名・電話番号・住所を入力し、注文と注文明細をDBに保存（実決済・配送連携は未実装） |
| SNS・レビュー | 投稿やコメントの操作を体験できる画面のプロトタイプ（投稿の永続化は未実装） |

未ログインでも料理一覧や詳細を閲覧できます。カートの追加・更新や注文処理ではサーバー側でログイン状態を確認しています。

## 技術的な工夫

### 1. 料理と食材の多対多のデータベース設計

1つの料理には複数の食材が必要であり、同じ食材が複数の料理に使用されることから、中間テーブル `DishIngredient` を用いて多対多の関係を構築しました。これにより食材情報の重複を抑え、価格・在庫数などを一元管理できる構造にしています。

```mermaid
erDiagram
    Dish ||--o{ DishIngredient : uses
    Ingredient ||--o{ DishIngredient : references
    Dish {
        int id PK
        string name
        string category
        text description
        text instructions
        text notes
        string image
    }
    DishIngredient {
        int id PK
        int dish_id FK
        int ingredient_id FK
    }
    Ingredient {
        int id PK
        string name
        string category
        int quantity
        decimal price
        string image
    }
```

[詳細ページのView](source/home/views.py)ではDjango ORMの関連モデル検索を利用し、指定された料理に紐づく食材を一括取得しています。

```python
ingredients = Ingredient.objects.filter(dish_ingredients__dish=dish)
```

### 2. Fetch APIを用いたカート連携

料理詳細ページのチェックボックスには食材IDを持たせ、選択されたIDをJSON形式で `/cart/add_ingredients/` に送信します。サーバー側ではユーザーのカートを取得し、対応する食材を追加するか、すでに存在する場合は数量を増やします。

```mermaid
sequenceDiagram
    actor U as ユーザー
    participant J as JavaScript
    participant D as Django
    participant DB as SQLite
    U->>J: 代替食材を選択・追加
    J->>J: 選択内容の確認
    J->>D: POST 食材ID（JSON）
    D->>D: ログイン状態を確認
    D->>DB: カート明細を追加・更新
    DB-->>D: 保存完了
    D-->>J: 処理結果（JSON）
    J-->>U: 成功時にカート画面へ遷移
```

関連コード：[詳細ページのJavaScript](source/templates/vietnamese-food-detail.html#L68-L113) / [カートのView](source/cart/views.py#L80-L99)

### 3. フレームワークの選定

- **Bootstrap** — PC・スマートフォンなどの画面幅に対応しやすいグリッドシステムやタブ、ボタンを利用し、限られた開発期間で画面を構築。
- **Django** — ORMによるデータベース操作、テンプレート、認証、管理画面などを活用し、料理・食材・カート・注文を関連付けて管理。

## チーム開発での取り組み

日本人学生とベトナム人学生の混成チームで企画から発表まで取り組み、日本語・英語や必要に応じて翻訳ツールを使用して意思疎通を行いました。機能ごとに分担して開発し、約2週間の期間で主要機能を連携させました。

## 今後の改善点

- レシピ検索UIとバックエンドの検索処理を連携させる。
- SNSの投稿・コメントをデータベースに保存し、ユーザー間で共有できるようにする。
- 代替食材の対応関係やレシピ内の分量をより詳細に管理する。
- カート・注文処理の入力検証、CSRF対策、在庫管理、トランザクションを整備する。
- エラー表示やレスポンシブレイアウトを改善する。

本作品はPBLで制作したプロトタイプであり、実サービスとしての決済・配送は行いません。

## ローカル環境での起動方法

Python 3.12〜3.14（Django 6.0対応）、Git、Webブラウザを用意してください。依存パッケージの詳細は [requirements.txt](source/requirements.txt) を参照してください。

### 1. リポジトリの取得

```bash
git clone https://github.com/shigu01/VietJap.git
cd VietJap/source
```

### 2. 仮想環境の作成・有効化

Windows（PowerShell）:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux / WSL:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. 依存ライブラリのインストール・DBの準備

```bash
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata fixtures/demo_data.json
```

既存のDBに料理・食材データがある場合はそのまま利用できます。空のDBの場合は、管理者アカウントを `python manage.py createsuperuser` で作成し、管理画面（`/admin/`）から料理・食材・関連付けを登録してください。

### 4. 開発用サーバーの起動

```bash
python manage.py runserver
```

ブラウザで http://127.0.0.1:8000/ にアクセスしてください。

## ディレクトリ構成

```text
VietJap/
├── README.md
├── summary.pdf
├── movie/
│   └── VietJap_demo.mp4
└── source/
    ├── accounts/       # アカウント関連アプリ
    ├── cart/           # カート管理
    ├── dish/           # 料理・食材のモデルと管理画面
    ├── home/           # ホーム、料理詳細、認証処理
    ├── myproject/      # Django全体の設定・URL
    ├── order/          # 注文管理
    ├── social/         # SNS画面
    ├── static/         # CSS、JavaScript、画像等
    ├── templates/      # HTMLテンプレート
    ├── manage.py
    └── requirements.txt
```

## 外部ライブラリ・AI利用について

- Django 6.0.5、Pillow 12.2.0、および各依存パッケージ（[requirements.txt](source/requirements.txt)参照）
- Bootstrap 5.0、Lightbox、jQuery、Font Awesomeなどのフロントエンドライブラリ

自身の担当範囲では、Web上の技術資料や公式ドキュメントを参考にするとともに、生成AIも補助的に活用しながら開発を進めました。また、公開用READMEの作成・整理にも生成AIを活用しています。

