<div align="center">
<img width="1200" height="475" alt="つながる防災" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# つながる防災（Connecting Disaster Prevention）

AI駆動の防災・災害対応支援アプリケーションです。Gemini APIを活用して、地域の安全情報、避難所情報、コミュニティサポートを統合的に提供します。

## 🌟 主な機能

- **ダッシュボード** - 防災情報の総合ビュー
- **チェックリスト** - 防災準備の段階的確認
- **避難所情報** - リアルタイムの避難所データ
- **AI支援** - Gemini AIによる防災相談
- **コミュニティ支援** - 地域住民の相互サポート機能
- **安全ステータス** - 現在地の安全情報

## 📋 前提条件

- Node.js 18以上
- npm または yarn
- Gemini API キー（[Google AI Studio](https://ai.studio/) で取得）

## 🚀 ローカルでの実行

### 1. 依存関係のインストール
```bash
npm install
```

### 2. 環境変数の設定
`.env.local` ファイルを作成し、Gemini APIキーを設定します：
```bash
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. 開発サーバーの起動
```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開くと、アプリケーションが表示されます。

## 🐳 Dockerでの実行

### Docker Composeを使用（推奨）
```bash
# 環境変数ファイルを作成
cp .env.example .env.local
# .env.localを編集してGEMINI_API_KEYを設定

# コンテナを起動
docker-compose up --build
```

### Dockerで直接実行
```bash
docker build --build-arg GEMINI_API_KEY=your_key_here -t disaster-prevention-app .
docker run -p 3000:3000 disaster-prevention-app
```

## 🛠️ 使用可能なコマンド

| コマンド | 説明 |
|---------|------|
| `npm run dev` | 開発サーバーを起動 |
| `npm run build` | 本番用にビルド |
| `npm run preview` | ビルド結果をプレビュー |

## 📁 プロジェクト構成

```
.
├── components/          # Reactコンポーネント
│   ├── Card.tsx        # 基本カードコンポーネント
│   ├── Dashboard.tsx    # ダッシュボード
│   ├── ChecklistCard.tsx # チェックリスト
│   ├── EvacuationCard.tsx # 避難所情報
│   ├── GeminiAICard.tsx # AI支援機能
│   ├── CommunityHelpCard.tsx # コミュニティ支援
│   ├── SafetyStatusCard.tsx # 安全ステータス
│   └── icons/          # SVGアイコン
├── services/            # APIサービス
│   └── geminiService.ts # Gemini API統合
├── App.tsx             # ルートコンポーネント
├── index.tsx           # エントリーポイント
├── types.ts            # TypeScript型定義
├── Dockerfile          # Docker設定
├── docker-compose.yml  # Docker Compose設定
└── vite.config.ts      # Vite設定

```

## 🔑 環境変数

| 変数名 | 説明 | 必須 |
|--------|------|------|
| `GEMINI_API_KEY` | Google Gemini API キー | ✅ |

## 📦 主な依存パッケージ

- **React** 19.2.0 - UIフレームワーク
- **Vite** 6.2.0 - ビルドツール
- **@google/genai** 1.23.0 - Gemini API クライアント
- **TypeScript** 5.8.2 - 型安全なJavaScript

## 🔗 関連リンク

- [Gemini API ドキュメント](https://ai.google.dev/)
- [Vite ドキュメント](https://vitejs.dev/)
- [React ドキュメント](https://react.dev/)

## 📝 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🤝 貢献

バグ報告や機能提案は、Issuesで受け付けています。
