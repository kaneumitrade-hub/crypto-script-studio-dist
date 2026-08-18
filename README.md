# crypto-script-studio（配布用）

暗号資産YouTube台本生成エージェントが使う MCP サーバーの**配布専用リポジトリ**です。
ビルド済みパッケージ（`.tgz`）を Releases に置いています。ソースコードの正本は別の非公開リポジトリにあります。

## これは何か

台本制作の道具立て（13ツール）を MCP として提供します。

- 相場データ取得（Binance / CoinGecko）
- テクニカル分析（サポレジ検出・移動平均・RSI）
- 売買計画と撤退ラインの算出
- ライン入りチャート画像の取得
- 法規制・誇大表現の機械判定
- 台本のPDF組版、サムネイル生成・日本語合成

## 使い方

単体で使うものではなく、BlueLamp のテナント配信を通じて導入します。
テナントメンバーは `install_from_store` を実行すれば端末に入ります。

手動で入れる場合:

```
npm install https://github.com/kaneumitrade-hub/crypto-script-studio-dist/releases/download/v1.0.2/crypto-script-studio-1.0.2.tgz
```

Node.js 20.12 以上が必要です。PDF生成に Chromium を使うため、初回のみ以下が要ります。

```
npx playwright install chromium
```

## 動かすのに必要な環境変数

値は同梱していません。導入者が各自で設定します。

| 変数名 | 用途 |
|--------|------|
| `CHART_IMG_API_KEY` | chart-img.com API v2 |
| `YOUTUBE_API_KEY` | YouTube Data API v3 |
| `GCP_PROJECT_ID` | Vertex AI の呼び出し先 |
| `GCP_LOCATION` | Vertex AI のロケーション |
| `GEMINI_IMAGE_MODEL` | 画像生成モデル名 |
| `GCP_SA_KEY_JSON` | Vertex AI 認証（サービスアカウントキー） |

## ライセンス

UNLICENSED。閲覧のみ可能で、再配布・改変物の配布・商用利用は許諾していません。
