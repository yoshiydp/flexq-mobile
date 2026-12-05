# CLAUDE.md

このファイルは、リポジトリ内のコードを操作する際に Claude Code (claude.ai/code) へのガイダンスを提供します。

## コマンド

> **Node.js は `.nvmrc` の 24.22.1 を使う**（`nvm use` で切り替え。Node 20 は 2026-04-30 に EOL で、2026-10-21 のセキュリティ修正〈Brotli デコーダ RCE など〉は 22 / 24 系にしか提供されない。TASK-131）。CI（GitHub Actions の `node-version`）・EAS（`eas.json` の `node`）・Lambda（`api/template.yaml` の `Runtime: nodejs24.x`）も同じ 24 系に揃えてあり、**いずれか 1 箇所だけ上げ下げしないこと**。

```bash
# 開発
yarn start                # Expo 開発サーバー起動 (.env の dev 環境 AWS に接続)
                          # ローカルモック API に繋ぐ場合は .env.local で localhost に上書き
yarn ios                  # ネイティブビルド + iOS シミュレーター起動（初回・ネイティブ変更時のみ）
yarn android              # Android エミュレーター

# Lint & フォーマット
yarn lint                 # expo lint (CI では --max-warnings=0)

# 型チェック
yarn typecheck            # tsc --noEmit (CI でも実行。エラー 0 が前提)

# テスト (Jest)
yarn test                 # Jest ウォッチモード
yarn test:ci              # Jest カバレッジ付き実行 (CI)

# 単一テストファイルの実行
yarn test src/components/ui/buttons/ArrowButton/ArrowButton.test.tsx

# E2E テスト (Maestro) ※ yarn start (dev 環境) + iOS シミュレーター起動が前提
maestro test .maestro                                       # 全フロー実行
maestro test .maestro --include-tags=SI                     # セクション単位（tags で絞り込み）
maestro test .maestro/flows/02-sign-in/SI-04-login.yaml     # 単一フロー（ログイン）

# モック API サーバー (Swagger UI: http://localhost:3000)
yarn mock:server

# API クライアント生成 (api/openapi.yaml から src/apiClient/ を再生成)
yarn openapi --input api/openapi.yaml --output src/apiClient

# API Gateway 用 OpenAPI 定義の生成 (src/data/ から api/openapi-aws.yaml を生成)
yarn generate:openapi

# AWS SAM (api/ ディレクトリで実行。--stack-name は必ず明示する)
cd api
sam build                                                      # Lambda 関数をビルド
sam deploy --stack-name lyrics-dev-api --no-confirm-changeset  # dev 環境へデプロイ（開発者アカウント）
# staging / production（運営者アカウント）へのデプロイは「AWS API Gateway」の項を参照
```

## アーキテクチャ

### 開発サーバーと iOS シミュレーター

日常の開発では `yarn start` のみ起動すれば十分です（`.env` により開発側 dev 環境の AWS に接続されます）。
ターミナルで `i` を押すと iOS シミュレーターが開きます。

`yarn ios`（= `expo run:ios`）はネイティブコードをビルドするコマンドで、以下のタイミングでのみ必要です：

| タイミング | 理由 |
|-----------|------|
| **初回セットアップ** | シミュレーターにまだアプリがインストールされていない |
| **ネイティブモジュール追加後** | `expo install` で新パッケージを追加したとき |
| **`app.json` の変更後** | アプリ名・アイコン・権限など native config を変えたとき |
| **`expo-dev-client` の再ビルドが必要なとき** | ネイティブ層に変更が入ったとき |

一度 `yarn ios` でビルドしてシミュレーターにインストールしておけば、以降は JS レイヤーのみの変更であれば `yarn start` → `i` だけで開発できます。

> **同時起動は不要。** `yarn start` と `yarn ios` を同時に実行する必要はありません。

### Android エミュレーター・実機での開発とテスト

iOS と同様、日常の開発は `yarn start` を起動し、ターミナルで `a` を押すと Android エミュレーターでアプリが開きます。

**前提条件（初回のみ）:**

1. Android Studio をインストール（`brew install --cask android-studio`）
2. Android Studio → Device Manager で AVD（仮想デバイス）を作成（例: Pixel 8 / 最新 API）
3. 環境変数を設定（`~/.zshrc` に追記）:
   ```bash
   export ANDROID_HOME=$HOME/Library/Android/sdk
   export PATH=$PATH:$ANDROID_HOME/emulator:$ANDROID_HOME/platform-tools
   ```
4. `yarn android`（= `expo run:android`）で初回ネイティブビルド + エミュレーターへインストール

`yarn android` が必要になるタイミングは iOS の `yarn ios` と同じです（初回セットアップ・ネイティブモジュール追加後・`app.json` 変更後・`expo-dev-client` 再ビルド時）。以降 JS レイヤーのみの変更であれば `yarn start` → `a` だけで開発できます。

**Android 実機でのローカル確認:**

1. 実機の「開発者向けオプション」で **USB デバッグ** を有効化
2. USB 接続して `adb devices` で認識されることを確認
3. `yarn android` でビルド + インストール（以降は開発サーバー接続のみで OK）

**OTA Update の確認:**

`dev` ブランチへのマージで dev チャンネル、`develop` へのマージで staging チャンネルに GitHub Actions が EAS Update を配信します。配信はプラットフォーム共通のため、Android にも同じチャンネルで届きます。実機の開発ビルド（FlexQ Dev）は起動時に**前回開いた URL をそのまま開く**ため、一度 dev の**チャンネル URL**で開いておけば、以後は完全終了 → 再起動で最新の配信が開きます。ランチャーの Updates タブから特定の update を選んで開いた端末はその版に固定されるので、選び直しが必要です（手順は「開発ビルド（実機検証用）」の「新しい配信を開く」を参照）。**Expo Go は使えません**（理由と代替は「開発ビルド（実機検証用）」を参照）。

> **Android のセットアップ状況:** Google ログイン（TASK-54）・Google Play Console・EAS submit・内部テスト配信まですべてセットアップ済みで運用可能。Google OAuth の Android クライアントは lyrics-app-492415 にデバッグ署名 / EAS アップロード鍵 / Play アプリ署名鍵の 3 つを登録済み（`EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID` は `.env` に設定済み）。**新規 Android クライアント作成時は「詳細設定 → カスタム URI スキームを有効にする」を ON にすること**（デフォルト無効のままだと OAuth が `400: invalid_request` になる）。

> **Bluetooth イヤホン検知の権限（Android 12+ / TASK-115）:** `useHeadphonesConnected` は `BLUETOOTH_CONNECT` を `check` → 未許可なら `Alert` で事前説明 →「許可する」で `request` の順に 1 回だけ実行し、説明への応答を AsyncStorage `bluetoothPermissionPrompted` に記録して以降は再要求しない（拒否されても有線検知・録音は動く。`HeadphoneIndicator` が「Bluetooth 検知オフ」を表示し、タップで `Linking.openSettings()`。端末設定で許可されればフォアグラウンド復帰時に自動で有効になる）。未許可の間に録音したテイクは、未接続と検知されても `recordedWithHeadphones` を `none` ではなく値なしで保存する（TASK-126。Bluetooth イヤホンを使っていたか判別できないため。詳細は「クライアント側の再生」の項を参照）。`app.json` の `android.allowBackup: false`（AsyncStorage の設定値を自動バックアップ対象から外す）はネイティブビルドでのみ反映される。

### ナビゲーション

アプリのルーターには expo-router ではなく **React Navigation**（Stack + Bottom Tabs）を使用しています。`src/app/` ディレクトリは最小限で、ルートレイアウトのラップのみを担当します。

- `src/app/_layout.tsx` — エントリーポイント（`package.json` の `main` は `expo-router/entry`。expo-router はこのルートレイアウトを読み込むためだけに使っている）。フォント読み込み・`OpenAPI.BASE` の設定・認証トークンのインターセプター登録・`AuthProvider` などのプロバイダーと `RootNavigator` のレンダリング
- ルートの `App.tsx`（`src/App.tsx` を読み込むだけ）と `src/App.tsx` は旧エントリーポイントの残骸で、どこからも読み込まれていない（編集しても反映されない。削除は TASK-142 で対応予定）
- `src/navigation/RootNavigator.tsx` — 認証ゲート: 認証済み → `HomeTabs`、未認証 → `SignIn`
- `src/navigation/HomeTabsNavigator.tsx` — カスタム `NavigationBar` を使った 4 つのボトムタブ (ProjectList, TrackList, Profile, Drafts)
- モーダル/オーバーレイ系画面 (ProjectEdit, AudioPlayer, QuickRecord, ProfileEdit など) はスタックナビゲーターにプッシュ

### レイアウト

`src/layouts/` に 2 種類のレイアウトラッパーがあります：
- `DefaultLayout` — `ModalProvider` が必要な画面をラップ
- `OverlayDefaultLayout` — オーバーレイ/モーダル画面用 (ProfileEdit, ProjectSettings)

### 状態管理

- **AuthContext** (`src/contexts/AuthContext.tsx`) — ユーザー認証状態、ログイン/ログアウト、`src/utils/authStorage.ts` (AsyncStorage) によるトークン永続化
- **ModalContext** (`src/contexts/ModalContext.tsx`) — アプリ全体のモーダル管理: 確認ダイアログ、入力モーダル、録音 UI、フルスクリーンローディングオーバーレイ

### データフェッチ

`src/hooks/` のカスタムフックは一貫したパターンに従います：
```typescript
// { data, loading, error, refresh } を返す
const { data, loading } = useFetchProject();
```
これらは `src/apiClient/` の自動生成 API クライアントから `DefaultService.*()` メソッドを呼び出します。

### モック API & API クライアント

API クライアント (`src/apiClient/`) は `openapi-typescript-codegen` で**自動生成**されるため、手動編集は不可です。更新する場合：
1. `api/openapi.yaml`（手動管理の OpenAPI 定義）を編集
2. `yarn openapi --input api/openapi.yaml --output src/apiClient` を実行して `src/apiClient/` を再生成

なお `yarn generate:openapi` は `src/data/*.ts` と `api/templates/base.yaml` から **API Gateway 用の `api/openapi-aws.yaml` / `.json` を生成する別コマンド**で、`api/openapi.yaml` や `src/apiClient/` には影響しません。

モックサーバー (`yarn mock:server`) は `src/data/*.ts` のデータを Express でローカルに配信します。

> **依存の置き場所:** モックサーバー・生成スクリプト専用のパッケージ（`express` / `cors` / `swagger-ui-express` / `yamljs` / `js-yaml`）は `devDependencies` に置く。`dependencies` はアプリ（Metro バンドル）が実際に import するものだけにし、未使用パッケージは削除する（TASK-110。`yarn npm audit --environment production --severity high` を 0 件に保つ）。

### AWS API Gateway

AWS Lambda + API Gateway は **dev / staging / production の 3 環境**に分離されています。
staging / production は**運営者名義の AWS アカウント**、dev は開発者アカウントで稼働します
（2026-08-09 に旧 2 環境構成〈`lyrics-mock-api` / `lyrics-prod-api`〉から移行。経緯・手順は `docs/aws-account-migration-guide.md` 参照）。

| 環境 | AWS アカウント | スタック名 | ブランチ | Expo チャンネル | 用途 |
|------|--------------|-----------|---------|----------------|------|
| dev | 開発者 | `lyrics-dev-api` | `dev` | `dev` | 日常開発・実機確認・E2E。開発時は常にこちら |
| staging | 運営者 | `flexq-stg-api` | `develop` | `staging` | リリース前検証。TestFlight / Play 内部テストのビルドもここを向く |
| production | 運営者 | `flexq-prod-api` | `master` | `production` | 本番（リリース済みアプリ専用） |

- **dev エンドポイント**: `https://e02397anue.execute-api.ap-northeast-1.amazonaws.com/v1`（`.env` に設定済み）
- **staging エンドポイント**: `https://5pzt12icve.execute-api.ap-northeast-1.amazonaws.com/v1`（`eas.json` の staging プロファイルに設定済み）
- **production エンドポイント**: `https://7ez5duggcc.execute-api.ap-northeast-1.amazonaws.com/v1`（`eas.json` の production プロファイルに設定済み）
- **リージョン**: `ap-northeast-1`（東京）
- **SAM テンプレート**: `api/template.yaml`（3 環境共通）
- 旧スタック（`lyrics-mock-api` / `lyrics-prod-api`）は **2026-09-27 に削除済み**。開発者アカウントに残る SAM スタックは `lyrics-dev-api` のみ（`docs/aws-account-migration-guide.md` 第 IV 部 2 の手順どおり、S3 バケットを空にしてから削除した。旧 dev の 3 アカウントのデータは現 dev 環境へ移行済みであることを確認済み）

`src/app/_layout.tsx` の起動時に `OpenAPI.BASE` を環境変数で設定しています：

```typescript
OpenAPI.BASE = process.env.EXPO_PUBLIC_API_BASE_URL ?? 'http://localhost:3000';
```

**環境変数ファイル:**
- `.env` — dev 環境の AWS URL を定義（git 管理対象）
- `.env.local` — ローカルモック API（localhost）で開発する場合に上書き（gitignore 済み）
- staging / production の URL は `.env` には置かず、`eas.json` の各ビルドプロファイルの `env` と GitHub Secrets で管理する（TestFlight / Play ビルドの初回起動が dev API を向かないようにするため）

**SAM デプロイ（手動）:**

運営者アカウントへのデプロイは、運営者から受け取った CI 用 IAM ユーザー `flexq-deploy` のキーを
`aws configure --profile flexq-ops` で登録して使う。

```bash
# dev（開発者アカウント・デフォルトプロファイル）
cd api && sam build && sam deploy --stack-name lyrics-dev-api --no-confirm-changeset

# staging（運営者アカウント）
cd api && sam build && AWS_PROFILE=flexq-ops sam deploy --stack-name flexq-stg-api \
  --region ap-northeast-1 --resolve-s3 --capabilities CAPABILITY_IAM --no-confirm-changeset

# production（運営者アカウント）
cd api && sam build && AWS_PROFILE=flexq-ops sam deploy --stack-name flexq-prod-api \
  --region ap-northeast-1 --resolve-s3 --capabilities CAPABILITY_IAM --no-confirm-changeset
```

> **注意:** `api/samconfig.toml` のデフォルトスタック名は dev の `lyrics-dev-api`（`--stack-name` なしの `sam deploy` は dev に向く）。**staging / production へのデプロイでは `--stack-name` と `AWS_PROFILE=flexq-ops` を必ず明示する**。また `confirm_changeset = true` のため、非対話実行では `--no-confirm-changeset` が必須。

- `JwtSecret` / `SenderEmail` などの設定済みパラメータは、**既存スタックの更新時のみ**未指定でも CloudFormation が前回値を保持する（UsePreviousValue）。**`JwtSecret` は `Default` を持たない必須パラメータ**（TASK-106 で既定値 `lyrics-jwt-secret-change-in-production` を撤廃・`MinLength: 32`）のため、**スタックを新規作成するときは `--parameter-overrides JwtSecret="$(openssl rand -base64 32)"` を必ず指定する**（未指定だとデプロイ前のパラメータ検証で失敗する）。その他のパラメータは新規作成時にテンプレートの `Default` が入る（下記「Replicate トークン」の注意も参照）
- 既存 3 スタックが既定シークレットのままになっていないかは `docs/jwt-secret-verification.md` の手順で確認する（既定シークレットで署名した JWT が 401 になれば OK。既定値だった環境はシークレットを差し替えて再デプロイし、その環境の全ユーザーが再ログインになる）
- 未認証の `GET /data`（モックデータ一括返却の `GetDataFunction`）は TASK-106 で API Gateway から削除済み。`api/openapi.yaml` の `/data` と `yarn mock:server` の `/data` はローカルモック専用

**ツール要件:** AWS SAM CLI (`brew install aws-sam-cli`), esbuild (`npm install -g esbuild`)。Lambda ランタイムは `nodejs24.x`（`api/template.yaml` の `Globals.Function.Runtime` と `FfmpegLayer.CompatibleRuntimes` の 2 箇所。TASK-131）で、ランタイム変更は 3 スタックとも手動 SAM デプロイ（dev → staging → production）で反映する

### Apple でサインイン（TASK-132）

App Store 審査ガイドライン 4.8（Google などの外部ログインを提供するアプリは、同等のプライバシー配慮があるログイン手段も用意する）への対応として、**iOS のサインイン画面・新規登録画面に「Apple でサインイン」を表示する**（Android には出さない）。

```
SignIn / Register 画面の Apple ボタン（AppleSignInButton・OS 標準のボタン）
  → useAppleAuth.signIn: nonce の SHA-256 を Apple に渡して identityToken を取得
  → POST /data/auth/apple（post-auth-apple.ts）: identityToken・authorizationCode・生の nonce・氏名（初回のみ）
      apple-auth.ts が Apple の公開鍵（JWKS）で署名・iss・aud・exp・nonce を検証
      ① appleSub-index で照合 → ② 検証済みメールで既存アカウントにひも付け
      → ③ mode: register なら新規作成 / mode: login（既定）なら 404 account_not_found
  → パスワードログインと同じ JWT を返す

プロフィール（PROFILE タブ・プロフィール編集）の Link Social Accounts → Apple
  → useLinkAppleAccount: useAppleAuth.signIn → POST /data/profile/link-apple（post-profile-link-apple.ts）
      ログイン中のユーザーに appleSub を保存（別ユーザーに連携済みなら 409）・リフレッシュトークンも保存
```

- **新規作成と既存アカウントへの連携を分けている**: Register 画面の「Apple で登録」は `mode: 'register'` で即作成する。SignIn 画面の「Apple でサインイン」は `mode: 'login'` で送り、未登録（404 `account_not_found`）なら `AuthContext.loginWithApple` が「新しいアカウントを作成しますか？」と確認し、同意されたら**同じ identityToken を `mode: 'register'` で送り直す**（Apple の認証シートは開き直さない。404 の時点では使い捨ての `authorizationCode` を交換しない）。Google のように新規登録画面へ誘導して止めないのは、Apple の HIG がボタン 1 つで使い始められる前提で、行き止まりにすると審査で不具合扱いになりうるため。確認の本文で「既存アカウントがある場合はログイン後にプロフィール編集から連携できる」と案内する
- ② のメール一致の自動ひも付けは、Apple が所有確認したメールのときだけ行う。「メールを非公開」を選んだユーザーは中継アドレス（`@privaterelay.appleid.com`）になり既存アカウントと一致しないため、**既存アカウントに Apple ID を足したいときはプロフィールから連携する**（`post-profile-link-apple`。sub だけで照合するためメールの検証状態は問わない）。連携・② のひも付け・③ の作成では `socialAccounts` の `apple` エントリを連携済みにする（表示用。`SOCIAL_ICON_MAP` に `apple` を追加）。Android には Apple でサインインが無いため、Apple の行の「Link Account」は「iPhone のアプリから行えます」の案内だけ出す（一覧から外すと保存時に apple エントリが消えるため行は残す）。**「Remove Link」は Google と同じく表示だけを戻し、`appleSub` は残る**（Apple でのサインインは引き続きできる）
- 表示名は Apple が初回の認可時にだけ渡す氏名（「姓 名」）、無ければメールのローカル部
- **退会時は Apple のトークンを失効させる**（ガイドライン 5.1.1(v)）。ログイン・プロフィールからの連携のたびに `authorizationCode` をリフレッシュトークンに交換して（`api/lambda/apple-refresh-token.ts`） Users の `appleRefreshToken` / `appleClientId` を上書きし（Apple ID の設定で連携を解除してから再サインインすると古いトークンは使えなくなるため。交換に失敗したときは保存済みの値を残す）、`delete-profile` が Users を消す前に `https://appleid.apple.com/auth/revoke` を呼ぶ。Apple への通信は 1 回 5 秒で打ち切り、交換・失効の失敗ではログイン・退会を止めない。`get-profile` / `put-profile` はこの 2 属性を応答から除く
- 照合用の GSI `appleSub-index` を Users テーブルに追加している。**既存テーブルへの GSI 追加は in-place 更新**（テーブルの置換なし・作成中も読み書きは止まらない）だが、CloudFormation は 1 回の更新で GSI を 1 つしか足せないため、ほかの GSI 追加と同じデプロイに混ぜないこと。dev → staging → production の順に SAM デプロイする
- ネイティブ依存（`expo-apple-authentication` / `expo-crypto`）と entitlement（`app.json` の `ios.usesAppleSignIn`）を追加したため **runtimeVersion を 1.2.0 に上げた**。開発ビルド・TestFlight・Play のビルドを作り直すまで新しい OTA は届かない。Apple ID の「Sign in with Apple」機能は EAS Build が entitlement を見てバンドル ID（本番 `com.yoshiydp.lyricsapp`・開発 `com.yoshiydp.lyricsapp.dev`）に自動で有効化する

**SAM パラメータ（`api/template.yaml`）:**

| パラメータ | 既定値 | 内容 |
|-----------|-------|------|
| `AppleBundleIds` | `com.yoshiydp.lyricsapp,com.yoshiydp.lyricsapp.dev` | identityToken の `aud` として受け付けるバンドル ID |
| `AppleTeamId` | `26G8U8BH3V` | client_secret の署名に使うチーム ID（アプリを持っている運営者のチーム。開発ビルドの `.dev` は開発者のチーム `GSAWY4TUK9` に残しているため、dev スタック `lyrics-dev-api` は `GSAWY4TUK9` と開発者のチームの鍵のまま） |
| `AppleKeyId` | 空 | 「Sign in with Apple」用の鍵（.p8）の Key ID |
| `ApplePrivateKey` | 空（NoEcho） | .p8 の中身。改行は `\n` で 1 行にする |

`AppleKeyId` / `ApplePrivateKey` が空でもサインインはできるが、**リフレッシュトークンを取得できないため退会時の失効が行われない**。鍵は Apple Developer の Certificates, Identifiers & Profiles → Keys で「Sign in with Apple」にチェックを入れて作成し（Primary App ID は `com.yoshiydp.lyricsapp`）、.p8 は 1 回しかダウンロードできないので安全な場所に保管する。これらの値は Apple 関連の 3 関数（`PostAuthAppleFunction` / `PostProfileLinkAppleFunction` / `DeleteProfileFunction`）にだけ環境変数として渡す（秘密鍵を全関数に配らない）。

```bash
# 例: staging（.p8 を 1 行にして渡す）
cd api && sam build && AWS_PROFILE=flexq-ops sam deploy --stack-name flexq-stg-api \
  --region ap-northeast-1 --resolve-s3 --capabilities CAPABILITY_IAM --no-confirm-changeset \
  --parameter-overrides "AppleKeyId=<Key ID>" \
  "ApplePrivateKey=\"$(awk 'NF {printf "%s\\n", $0}' AuthKey_XXXX.p8)\""
```

> **値全体を `\"…\"` で囲むこと。** SAM の `--parameter-overrides` は値を空白で区切るため、囲まないと PEM の `-----BEGIN PRIVATE KEY-----` の空白で切れて `-----BEGIN`（10 文字）だけが保存される（2026-10-24 に dev で発生）。設定後は値を表示せずに長さだけ確認する（ヘッダー・フッター込みで 260 文字前後、`\n` が 6 個前後）。鍵が Apple に通るかは、ダミーの認可コードで `https://appleid.apple.com/auth/token` を呼んで `invalid_grant`（鍵の認証は成功・コードだけ無効）が返ることで確かめられる（`invalid_client` なら鍵か client_id の誤り）

**中継アドレスへのメール:** 「メールを非公開」のユーザーに SES からメール（登録完了・認証コードなど）を届けるには、Apple Developer の Services → Sign in with Apple for Email Communication で送信元ドメイン `flexqstudio.com` と送信元アドレス `noreply@flexqstudio.com` を登録する（SPF が必要。未登録の間は中継アドレス宛のメールが届かないが、サインイン自体には影響しない）。

**動作確認:**
- E2E（`.maestro/flows/02-sign-in/`）: SI-10（ボタンが iOS だけに表示される）・SI-11（Apple の画面を閉じてもエラーにならない）・SI-12（不正なトークンを API が 400 / 401 で拒否する。runScript で dev API を直接呼ぶため、**dev に TASK-132 の Lambda をデプロイしてから**実行する）
- 手動: SI-07〜SI-09 / SI-13 / RG-10（サインイン成功・作成の確認・既存アカウントへのひも付け）、PD-10〜PD-12（プロフィールからの連携）と PF-04（退会時の失効）。本物の Apple の署名付きトークンはテストから作れないため。シミュレーターでも設定アプリで Apple ID にサインインしていれば動く

### アカウント停止（BAN）運用

規約違反・迷惑行為ユーザーのアカウントを停止する手順（TASK-81）。**物理削除ではなく論理削除**（Users レコードの `status` を `suspended` に切り替え）で行うため、同じ email / Google アカウントでの再登録をブロックでき、誤判定時は完全に復旧できる。詳細な方針・保持期間は `docs/account-suspension-policy.md` を参照。

**事前準備（初回のみ）:** `cd api && npm install`（スクリプトが `api/` 配下の AWS SDK を使うため）

```bash
# 1. Users テーブル名を取得（production の例。staging は flexq-stg-api、dev は lyrics-dev-api）
AWS_PROFILE=flexq-ops aws cloudformation describe-stacks --stack-name flexq-prod-api \
  --query "Stacks[0].Outputs[?OutputKey=='UsersTableName'].OutputValue" --output text

# 2. BAN 実行（email / userId どちらでも指定可。実行前に対象の userId・email・現在の status が表示される）
AWS_PROFILE=flexq-ops USERS_TABLE=<テーブル名> npx tsx scripts/ban-user.ts abuse-user@example.com

# 3. 誤判定時の解除（データは保持されているため再ログインだけで完全復旧する）
AWS_PROFILE=flexq-ops USERS_TABLE=<テーブル名> npx tsx scripts/ban-user.ts abuse-user@example.com --unban
```

> dev（開発者アカウント）で実行する場合は `AWS_PROFILE=flexq-ops` を外す。

**BAN 後の挙動:**

| 経路 | 挙動 |
|------|------|
| パスワードログイン / Google ログイン / トークンリフレッシュ | 403 で拒否 |
| すでにログイン中の端末（発行済みトークン） | 401 で全 API 遮断。**反映は最大 60 秒**（`auth-middleware` の status キャッシュ TTL） |
| 同じメールでの新規登録 | 登録不可（レコードが残るため `verification-code` は登録済み扱いでコードを発行せず、`register` は 400 reason code_* で止まる。TASK-104 以降は 409 に到達しない） |

**セッション失効（TASK-105）:** ログアウト・パスワードリセットは Users の `tokenVersion`（属性なしは 0）を `ADD` で +1 し、以後は `tv` クレームが一致しないトークンをリフレッシュ 401 / 保護 API 401 で拒否する（`api/lambda/auth-tokens.ts` の `issueTokens` が login / register / google / refresh で両トークンに `tv` を焼き込む）。保護 API 側の照合は上記 BAN と同じ `auth-middleware` の GetItem・60 秒キャッシュに相乗りしているため、**反映は最大 60 秒**・DynamoDB 障害時はフェイルオープン（ただしキャッシュより新しい `tv` のトークンは DB を引き直すので、ログアウト直後の再ログインは待たされない）。照合は完全一致ではなく「`tv` が保存値より古いか」で行う: `tv` は署名済み JWT の中身なので水増しできず、`tv` > 保存値は結果整合の読み取り遅れ（GetItem の既定や login / google の GSI 経由）しか意味しないため、その向きは許容して発行直後のトークンが 401 になるのを防ぐ。`tv` なしの旧トークンは tokenVersion が 0 の間だけ有効で、初回のログアウトで自然に失効する。**発行時と照合時で読み取り方が違う**: トークンを発行する login / google / refresh は、焼き込む `tv` を Users の `GetItem` + `ConsistentRead: true`（`api/lambda/user-snapshot.ts` の `readConsistentUserRecord`。refresh は本体の `GetCommand` に付与）で読む — GSI（`email-index` / `googleSub-index`）は強整合読み取りができず、`GetItem` も既定では結果整合のため、そのままだとログアウト直後のログインが「すでに失効済みの `tv`」を焼き込んだトークンを発行し、保護 API とリフレッシュが更新後のレコードを観測した時点で 401 になる。強整合読み取りが失敗した場合・レコードが読めなかった場合は GSI のスナップショットへ**一貫して**フォールバックしてログインを落とさない（`console.warn` を残す）。**資格情報の検証・BAN 判定・版数の決定・応答に返すプロフィールは必ず同一スナップショットから行う**（GSI は email / googleSub → userId の解決にだけ使い、属性は射影せず 1 回の強整合読み取りでまとめて引く。google の email 照合経路は自分で書き込むため `UpdateCommand` の `ReturnValues: 'ALL_NEW'` を正のスナップショットとして使い、結果整合の事前 BAN 判定をすり抜けても書き込まないよう `status <> suspended` の `ConditionExpression` を付けている）: 混在させると、パスワードリセット直後に「GSI の古い `passwordHash`（旧パスワードで一致）＋ 強整合の加算後 `tokenVersion`」が成立し、旧パスワードでのログインがリセット後の版数を持つトークンを受け取ってリセットによる失効を回避できてしまう。refresh は念のため「受信した `tv` と保存値の大きい方」を再発行するトークンに焼き込み、クライアントが持つ有効なトークンの版数を下げない。一方**保護 API 側の照合（`auth-middleware.verifyToken`）は結果整合の `GetItem` + 60 秒キャッシュのまま**で、上記の許容（`tv` > 保存値）がその読み取り遅れを吸収する。ログアウト API の `ADD` は「保存値 = トークンの `tv`」を条件にしており（失効済みトークンで以後のセッションを切れないようにするため）、条件不一致・失敗時も 200 を返す（クライアントはローカルのトークンを破棄する）。

**運用ルール:**
- BAN 実行は日時・対象 userId / email・理由を Notion に記録する
- **BAN はアカウント単位**。同一人物が別メールで持つ別アカウント（同じ Google アカウントを連携している場合を含む）には影響しないため、必要に応じて個別に BAN する
- データは `suspendedAt` から 1 年保持し、解除の見込みがなければ物理削除する（TASK-80 の削除処理を流用・当面は手動運用）

**E2E 検証:** `scripts/e2e-ban.sh` が dev の専用アカウント `e2e-ban@example.com` を BAN → `.maestro/flows/25-account-suspension/`（AS-01: ログイン 403 Account suspended / 再登録 400 reason code_* を API で検証 + 「Login Failed」の UI 確認）→ 解除、の順に実行する。Google ログイン・発行済みトークンの遮断（最大 60 秒）・解除後の復旧は `docs/test-cases.md` の AS-02 / AS-03 / AS-05 で手動確認する

### AI クリーンアップ（Replicate 連携）

#### 概要

録音データから声（ボーカル）だけを抽出する機能（TASK-38/41/42 で構築）。処理は外部 AI API の [Replicate](https://replicate.com) でサーバーサイド非同期実行する。

```
RecordPlayer「AI クリーンアップ」
  → POST /data/record/{id}/separate        (post-record-separate.ts)
      Replicate に prediction を作成 → separationStatus: processing
  → アプリが GET /data/record/{id}/separate-status をポーリング
      (get-record-separate-status.ts が Replicate を確認し、完了時に
       出力音源を S3 records/separated/ に保存 → done)
  →「元の録音 / 声のみ」を切替再生（元データは常に保持）
```

- 実行トリガー: 録音前の「AI クリーンアップ」トグル（自動実行・AsyncStorage に記憶）と、再生画面の手動ボタンの 2 系統
- 処理タイプは録音時のイヤホン接続状態（`recordedWithHeadphones`）から自動選択: イヤホンなし → separate（トラックかぶり分離）/ あり → denoise（ノイズ除去）

#### モデル構成

| 用途 | SAM パラメータ | デフォルト |
|------|--------------|-----------|
| separate | `ReplicateSeparateModel` | `ryan5453/demucs`（stem: vocals / output_format: wav） |
| denoise | `ReplicateDenoiseModel` | `ryan5453/demucs`（ボーカル抽出で代用） |

**モデル選定の経緯・制約（変更時は必ず確認）:**
- **コミュニティモデルは「最新バージョン実行」エンドポイント（`POST /v1/models/{owner}/{name}/predictions`）が 404 になる**（公式モデル専用）。`replicate.ts` は `latest_version.id` を解決して `POST /v1/predictions` で作成する
- **出力形式は wav 固定 + Lambda 側で位置合わせ（TASK-44。変更しないこと）**: demucs は入力 m4a の AAC priming（先頭無音 2112 サンプル ≈48ms）を含めてデコードするため、mp3/flac/wav のどれを選んでも出力の頭に無音が残り、トラックとの同時再生で声が一定時間遅れる。wav で受けて保存時に `audio-align.ts` が「出力の長さ − 元録音の長さ」を先頭からトリムし、16-bit PCM 化（サイズは 24-bit flac と同程度）して保存する。位置合わせ済みレコードには `separationAligned: true` が付き、フラグのない古い分離音源（mp3 / flac 移行期）は API が未処理（none）として返すので「AI クリーンアップ」ボタンから再生成できる（完了時に旧ファイルは削除される）
- 本来の denoise 候補だった `resemble-enhance` は **m4a コンテナ自体を読めない**（wav / mp3 / flac のみ）ため demucs で代用中。専用モデルに戻す場合は `ReplicateDenoiseModel` を差し替える（`inputFor` がモデル名で入力スキーマを切り替える）
- **iOS 録音は AAC 必須**: `src/utils/recordingOptions.ts` の `outputFormat: Audio.IOSOutputFormat.MPEG4AAC` を削除しないこと。未指定だと PCM-in-M4A という特殊形式になり全モデルが読めず、ファイルサイズも約 5 倍になる（TASK-42 で修正）。**AAC 化以前の録音は AI クリーンアップ不可**（failed 遷移 → 再実行可能）
- **iOS の録音は画面ロック・バックグラウンドでも継続する（TASK-111）**: `RecRecordingSection` の録音モード（`Audio.setAudioModeAsync`）で `staysActiveInBackground: true`（iOS のみ）を指定し、アンマウント時に false へ戻す。expo-av は false のままバックグラウンドへ入ると音声セッションを停止して全録音・全再生を止める。前提の Info.plist `UIBackgroundModes: ["audio"]` は react-native-audio-api の設定プラグイン（既定 `iosBackgroundMode: true`）が追加している（runtimeVersion 1.1.0 以降のビルドに含まれる）ため専用のネイティブ変更は不要。録音中は `expo-keep-awake` の `useKeepAwake()` で自動ロックを抑止し、復帰時・停止時の長さは録音側の `durationMillis` で合わせる（JS タイマーはバックグラウンドで間引かれる）。**Android はバックグラウンド遷移で録音を停止して保存する（TASK-112）**: Android 14 以降はバックグラウンドでのマイクアクセスに microphone 型のフォアグラウンドサービスが必要（react-native-audio-api の `CentralizedForegroundService` は mediaPlayback 型で、audio-api のメディア通知を表示したときにしか起動しないため expo-av の録音は守られない。FlexQ は通知を使わないので、TASK-135 で設定プラグインの `androidForegroundService: false` / `androidPermissions: []` によりサービスと権限ごとマニフェストから外している）で、音声セッションを維持しても録音は無音になる。さらに expo-av の Android 実装（`AVManager.onHostPause`）は `staysActiveInBackground: false` のときトラック再生を止めて音声フォーカスを手放すため同期の前提も崩れる。そこで Android では `staysActiveInBackground` を false のままにし、`RecRecordingSection` が AppState の `background` を受けたら通常の停止フロー（STOP ボタンと同じ経路。`stopHandledRef` で二重停止を防ぐ）を実行して「ここまで」を保存経路（`onStop`）へ渡す。録音開始前（カウントダウン中）は中止（`onAbort`）に落とす。バックグラウンド中の `Alert` は表示されず、停止と同時にモーダルが閉じてコンポーネントもアンマウントされるため、案内はコンポーネントの外（モジュールスコープの `scheduleForegroundNotice`）で張る一度きりの AppState 購読でフォアグラウンド復帰時に出す。**案内は「停止結果の確定」と「フォアグラウンド復帰」の両方が揃ってから 1 回だけ表示する**（購読は復帰の取りこぼしを防ぐため停止処理の前に登録するが、暫定の文言を先に出して後から訂正する方式は採らない。停止完了より復帰が早いと、破棄されたテイクを「残っている」と誤って伝えてしまう）。停止した時点のテイクはまだ永続化されていない（`onStop` は録音再生画面へ渡すだけで、アップロードは `RecordPlayerScreen.handleSave` = 画面下部の「SAVE」ボタン）ため、案内の文言（`REC_BACKGROUND_MESSAGES.stoppedNeedsSave`）では保存操作が必要であることを明示する。停止失敗・長さ 0 で破棄した場合は中止の案内（`cancelledBeforeStart`）にする。**Android のマイク許可ダイアログはアクティビティを一時停止させ `background` として通知されるため、許可の取得完了前は反応しない**（初回録音がダイアログ応答だけで中止される）。microphone 型フォアグラウンドサービス化（Android でもバックグラウンド録音を継続する案）は TASK-114 の移行と同時に検討する。手動確認は `docs/test-cases.md` の PR-13〜PR-15 / QR-06 / QR-07

#### Replicate アカウント・トークンのセットアップ

1. [replicate.com](https://replicate.com) でアカウント作成
2. Account settings > [API tokens](https://replicate.com/account/api-tokens) で**用途別の名前付きトークン**を作成（例: `lyrics-mobile`。Default は温存し、ローテーションしやすくする）
3. [Billing](https://replicate.com/account/billing) でクレジットをプリペイド購入（$5〜10）。**auto-reload は OFF** にして残高を実質の支出上限として使う
4. 注意: 残高 $5 未満の間は prediction 作成が 6 回/分にレート制限される（一時エラーとしてリトライされるため実害は小さい）

#### SAM パラメータの設定（デプロイ）

```bash
# staging（運営者アカウント）
cd api && sam build && AWS_PROFILE=flexq-ops sam deploy --stack-name flexq-stg-api \
  --region ap-northeast-1 --resolve-s3 --capabilities CAPABILITY_IAM --no-confirm-changeset \
  --parameter-overrides ReplicateApiToken="<トークン>"

# production（運営者アカウント）
cd api && sam build && AWS_PROFILE=flexq-ops sam deploy --stack-name flexq-prod-api \
  --region ap-northeast-1 --resolve-s3 --capabilities CAPABILITY_IAM --no-confirm-changeset \
  --parameter-overrides ReplicateApiToken="<トークン>"

# dev（開発者アカウント。dev で AI クリーンアップを使う場合のみ）
cd api && sam build && sam deploy --stack-name lyrics-dev-api --no-confirm-changeset \
  --parameter-overrides ReplicateApiToken="<トークン>"
```

- Replicate のトークン・費用は**当面開発側負担**（運営者アカウントの stg / prod への設定も開発者が行う。`docs/aws-account-migration-guide.md` 第 III 部 7）
- `ReplicateApiToken` は NoEcho（CloudFormation コンソールに表示されない）。**未設定の間は分離エンドポイントが 503 を返す**が、他機能には影響しない
- 一度設定した値は以後の未指定デプロイでも保持される（CloudFormation の UsePreviousValue）。ただし確実を期すなら毎回明示指定する
- **⚠️ UsePreviousValue が効くのは「既存スタックの更新」だけ。スタックを新規作成した場合は `Default` の空文字が入り、AI クリーンアップが 503 になる**（TASK-88: 運営者アカウントへの移行で新設した `lyrics-dev-api` / `flexq-stg-api` / `flexq-prod-api` の 3 スタックとも空のままで、TestFlight / Play 内部テストの AI クリーンアップが全滅していた）
- デプロイ後は環境変数が空でないことを確認する（`/deploy-api-dev` / `/deploy-api-stg` の手順 5 のスモークチェック）:

```bash
FN=$(aws lambda list-functions --region ap-northeast-1 \
  --query "Functions[?starts_with(FunctionName,'lyrics-dev-api-PostRecordSeparateFunction')].FunctionName" --output text)
aws lambda get-function-configuration --function-name "$FN" --region ap-northeast-1 \
  --query "Environment.Variables.REPLICATE_API_TOKEN" --output text | wc -c   # 1 なら空 = 未設定
```
- トークンをローテーションした場合は staging / production（利用していれば dev も）へ再デプロイで反映する

#### コスト

- 従量課金（プリペイドクレジットから消費）。demucs は GPU 実行数秒〜十数秒で **1 回あたり数円程度**（実測: 8.7 秒の音源で処理 17 秒）
- アプリ側の課金ガード: 実行はユーザーのオプトインのみ・処理済みレコードの再実行はキャッシュ（`separatedS3Key`）を返して二重課金を防止

#### クライアント側の再生（ローカルキャッシュ / TASK-89）

- 分離音源（声のみ）は 16-bit PCM wav（約 1.4 Mbps・元録音 m4a の 5 倍超）のため、Presigned URL をそのまま `Audio.Sound` に渡す**ストリーミング再生では冒頭の再バッファリングで音が途切れ（カクつき）、その間に録音側の再生位置だけが止まってトラック同時再生が 0.2〜0.3 秒ズレる**（補正ウィンドウの外で起きるため残る）。ファイル自体は元録音と相互相関で 0.00 ms 一致しており、サーバー側の位置合わせ（TASK-44）の問題ではない
- そのため `src/utils/recordAudioCache.ts` でキャッシュディレクトリ（`record-audio/`）へダウンロードしてからローカルファイルとして再生する（ダウンロード中はフルスクリーンローディング）。2 回目以降はキャッシュから即再生。鮮度は Presigned URL の ETag（`Range: bytes=0-0` の GET で取得。HEAD は署名不一致で 403）で判定し、再実行で上書きされた音源は作り直す。ダウンロード失敗時は最新の Presigned URL を再取得してもう一度ダウンロードし、それでも失敗した場合だけアラートで案内してストリーミング再生にフォールバックする（TASK-117。初回の失敗で無通知にストリーミングへ落ちていたため「初回だけ冒頭がカクつき、開き直すと直る」症状がテスターから報告された。トラック音源も同じ扱いで、`enableSync` が `enabled-streaming` を返す）
- **同時再生に使う全音源（元の録音・声のみ・トラック）をローカルに揃える**（保存済みレコードの元の録音（m4a）はキャッシュキー `<recordId>-original`）。ストリーミング再生は開始直後の再バッファリングで音が途切れ、再生位置とのズレの原因になる
- **録音開始位置（`startPositionMs`）は負の値になり得る**（TASK-89）。REC 開始時、マイクは即座に録り始める一方、ProjectEdit のトラック（ストリーミング）は鳴り始めるまでモバイル回線で数百 ms〜数秒かかるため、実測値「トラック位置 − 録音経過時間」は負になる。以前は `Math.max(0, …)` で 0 に丸め、さらに実測が 2 秒で諦めて選択位置（0）にフォールバックしていたため、「はじめから」録音したテイクが起動遅延ぶんトラック先行（声が 0.4〜0.5 秒遅れて聞こえる）で保存されていた（staging の該当テイクは 4 本とも `startPositionMs` がぴったり 0 で、シミュレーターでも初回計測が −1 ms → 0 に丸められることを確認）。再生側がストリーミングだった頃はトラックも同じだけ遅れて鳴るため偶然相殺され、トラックをローカル化した時点で露出した。対応: 実測を丸めず負のまま保存（試行上限 10 秒）、`useSyncedTrackPlayback` は対応位置が負の間トラックを先頭で待機させて対応位置 0 で開始（`scheduleTrackStartIfEarly`）、ミックスは `adelay` でトラックを遅らせる（`MIX_PIPELINE_VERSION` v5）、`post-record` は負値を受け付ける。**丸められて保存された既存テイク（0）は復元できない**。**Android の実測は最初の 1 サンプルではなく 0.8 秒後に取り直した値を採用する**（`MEASURE_START_POSITION_SETTLE_MS_ANDROID`・TASK-121）: ExoPlayer は再生開始直後、実際の音声が出る前から再生位置を進めて報告するため、最初の実測は真の開始位置より 70〜115ms 大きく保存されていた（staging の Android テイク 3 本をトラックと相互相関して確認。iOS テイクの誤差は −19ms）。**修正前に Android で録音したテイクは 0.1 秒前後トラックが遅れて聞こえたままで復元できない**（録り直しが必要）
- 途中から録音したテイクの `startPositionMs` は、staging の実テイクをトラックと相互相関して −12 ms（有線）/ −72 ms（スピーカー）の精度で正確だと確認済み（相互相関の手順はトラブルシューティング参照）
- **トラック音源も同時再生の有効化時に同じ仕組みでローカルキャッシュする**（`useSyncedTrackPlayback.resolveTrackPlaybackUri`、キー `track-<S3 オブジェクト名>`）。ストリーミングのままだと再生開始・シーク直後のバッファリングに同期補正のシークが重なり、トラックの出だしが引っかかる（iOS / Android 共通）。ダウンロード中はフルスクリーンローディングを表示する
- **Bluetooth 録音のテイクは開始位置を出力遅延ぶん手前に補正する**（`src/utils/syncStartPosition.ts` の `getEffectiveStartPositionMs`、代表値 220ms）。録音開始位置はプレイヤーが送出済みのトラック位置から実測されるが、Bluetooth（A2DP）では耳に届くのが出力遅延ぶん後のため保存値が真の値より大きくなり、同時再生・ミックスで声が 0.2〜0.3 秒先行していた（有線は遅延ほぼ 0 のため無症状。無線で録ったテイクは有線で再生しても先行する）。サーバー側のミックス（`api/lambda/record-mix.ts` の `effectiveStartPositionMs`、`MIX_PIPELINE_VERSION` v4）も同じ値・同じ規則で補正する。**両方の定数は必ず同じ値に揃えること**。OS の実測値（iOS `AVAudioSession.outputLatency`）を保存する方式への置き換えは別タスク
- **スピーカーで録音したテイクの「元の録音」はトラック同時再生を無効化する**（TASK-126）。録音開始時にイヤホン未接続（`recordedWithHeadphones === 'none'`）のテイクは元の録音にトラックのかぶり音が入っており、同時再生してもトラックが二重に鳴るだけのため、`RecordPlayerScreen` が `activeSource === 'original'` の間 `useSyncedTrackPlayback` に `syncUnavailable: true` を渡す。再生時のイヤホン接続に関わらず `canSync` が false になり、スイッチは非表示ではなく無効化・ON だった場合は既存の `!canSync` の effect で自動 OFF・ヒントは `SYNC_PLAYBACK_LABELS.speakerTakeOriginal`（「スピーカーで録音したテイクは「声のみ」で使用できます」。イヤホン接続を促す `headphonesRequired` より優先）。「声のみ」は従来どおり（TASK-38）。`wired` / `bluetooth` のテイクと**値なしのテイク（フラグ導入前・検知不可）は従来どおり**再生時のイヤホン接続だけで判定する。判定に使うのは録音開始時点の値で、録音中の抜き差しは考慮しない。**Android で Bluetooth 検知の権限が未許可（`bluetoothDetectionStatus === 'denied'`）の端末は、未接続と検知されても Bluetooth イヤホンを使っていた可能性を排除できないため `none` ではなく値なしで記録する**（`src/utils/headphonesAtRecordStart.ts` の `resolveHeadphonesAtRecordStart`。RecView / QuickRecord の両方で使う。`wired` は権限なしでも検知できるのでそのまま記録）。この端末のスピーカー録音テイクも値なしになり無効化は適用されない（許容済みの制約）。サーバーは値なしを separate として扱う（`api/lambda/replicate.ts`）ためサーバー変更は不要。手動確認は `docs/test-cases.md` の SY-30〜SY-32
- **同時再生の同期は `src/utils/syncedAudioPlayer.ts`（react-native-audio-api）が担う**（TASK-121）。声とトラックを PCM にデコードして 1 つの AudioContext に載せ、同じコンテキスト時計に対して `start(when, offset)` で予約再生する（先行 50ms）。両 OS ともサンプル単位で同期し、**expo-av 時代の実測補正シーク・ミュート合流・ストール学習・速度微調整・ドリフト監視（TASK-61/118/119/120）は全て撤去した**。再生位置はノードの報告ではなくコンテキスト時計から算出する。再生・シーク・ループのたびにノードを作り直す（AudioBufferSourceNode は一度しか start できない）。対応位置が負（TASK-89）の間はトラックの開始時刻を遅らせて先頭から鳴らす。再生中の同時再生 ON はその時点の対応位置から即座に合流する（無音の待ちなし）。**保存された startPositionMs の誤りは補正できない**（対応位置に正確に合わせるだけ）。`useSyncedTrackPlayback` は有効化条件（canSync）・トラック音源の解決（ローカルキャッシュ）・音量だけを担い、`useRecordPlayer` が画面の寿命と同じ 1 つの `SyncedAudioPlayer` を管理する。**ネイティブ依存（react-native-audio-api・Expo 設定プラグイン）を含むため、導入後は開発ビルドの再ビルド（`yarn ios` / `yarn android`）と TestFlight / Play の新ビルドが必要で、OTA だけでは届かない**（TASK-121 で `runtimeVersion` を `1.1.0` に上げ、旧ビルドには OTA が配信されない。現在は TASK-132 で `1.2.0`）。選定の経緯: expo-av の 2 プレイヤー方式（別クロック + 事後補正）は Android（ExoPlayer）のシーク停止 0.2〜0.3 秒・シーク直後の楽観的な位置報告・速度変更の数百 ms の遅延のため、6 回の改修でも ±15〜40ms + 合流の無音約 1 秒が限界だった（iOS の AVPlayer は ±5ms まで届いていた）。expo-audio も Android は同じ ExoPlayer で同じ限界を持つ。注意点: worklets は使わない（プロジェクトの react-native-worklets 0.5.1 は要件 0.6 未満だが、ビルド時の版判定で worklet 系ノードだけ無効化される）。m4a は同梱の FFmpeg でデコードする（アプリサイズ iOS 約 12MB・Android 約 11MB 増）。iOS の音声セッションは `AudioManager.setAudioSessionOptions`（playback / default / オプションなし。iOS 26 は playback に allowBluetoothA2DP を付けると setCategory が失敗する）。音源全体を PCM に展開するためメモリを使う（3 分の音源 2 本で 100MB 前後）。Jest では `__mocks__/react-native-audio-api.js` に置き換わる。**録音再生画面にいる間は expo-av を無効化する**（`useRecordPlayer` が AudioContext 生成前に `Audio.setIsEnabledAsync(false)`、離脱時に true）: expo-av（他画面の AVPlayer）と audio-api（AVAudioEngine）が同時に音声セッションを操作すると iOS のオーディオサーバーがデッドロックする。**iOS 26.5 シミュレーターでは AVAudioEngine の起動（AURemoteIO::Start）が "RPC timeout. Apparently deadlocked" で abort する**（Apple のシミュレーター側の既知事象・実機では起きない報告）ため、同時再生の検証は実機（TestFlight / Play 内部テスト）で行う。SY-05 の E2E もシミュレーターでは再生開始で落ちる。
- 再生画面下部の可視化テキスト（`sync-offset-debug`・`source=… sync=… offset=… start=… track=… engine=audio-api`）は Metro 接続の開発ビルド（`__DEV__`）に加え、`EXPO_PUBLIC_SYNC_DEBUG=1` でビルドされた OTA バンドルでも表示される（dev / staging の EAS Update ワークフローで設定済み。production では設定しない）。`track=` はトラック音源の取得元（local = キャッシュ / remote = ストリーミングフォールバック）で、実機でのキャッシュ失敗の切り分けに使う。`offset` は両ノードの位置報告を同じ時刻に揃えて比較した実測値（正 = トラックが先行）。同じ時計で動くため原理上ゼロ付近で、大きく外れる場合はエンジン側の問題。E2E `.maestro/flows/13-sync-playback/SY-05-separated-timing.yaml` はこの値が ±39ms 以内であることを検証する
- **録音・トラック再生に残る expo-av は SDK 55 以降では使えない**（expo-av は SDK 54 向けの 16.0.8 が最終リリース）。同時再生は TASK-121 で react-native-audio-api へ移行済みだが、録音（`RecRecordingSection`）・トラック再生（`AudioPlayerScreen` など）・イヤホン検知のセッション活性化・A2DP パッチは expo-av のままで、SDK 更新の前提として移行が必要。依存箇所の棚卸し・候補比較（expo-audio / react-native-audio-api）・段階的な移行手順は `docs/expo-av-migration-plan.md`（TASK-114）を参照

#### トラブルシューティング

| 症状 | 原因 / 確認先 |
|------|--------------|
| 実行時に 503 | `ReplicateApiToken` 未設定（SAM パラメータを確認） |
| 声のみの同時再生がズレる・冒頭がカクつく | 分離音源がローカルキャッシュではなく URL から直接デコードされている（開発ビルドの `sync-offset-debug` が `separated:remote` になる = ダウンロード失敗。端末の空き容量・Presigned URL の期限切れを確認）。`separated:local` でズレる場合は `offset` の値を確認する（TASK-121 以降は同一クロックの予約再生なので、ズレるなら保存された `startPositionMs` かエンジン側の問題） |
| 声が一定時間**先行**する（有線で再生しても同じ） | 録音時の Bluetooth 出力遅延が `startPositionMs` に焼き込まれている。`recordedWithHeadphones` が `bluetooth` なら `getEffectiveStartPositionMs` の補正が効いているか、代表値（220ms）と機種の実遅延の差を疑う |
| 声が一定時間**遅れる**（トラックが先行） | 「はじめから」録音したテイクで `startPositionMs` が 0 ちょうどなら、負の実測値が丸められた旧テイク（TASK-89 以前）で復元不可。 Android で TASK-121 以前に録音したテイクも 70〜115ms 分だけトラックが先行する（ExoPlayer の先走った位置報告が焼き込まれている・復元不可）。新規テイクでも起きる場合は録音時の実測ログ（開発ビルドの `[rec-start-measure]`）と再生画面の `start=` を確認。録音側の誤差を疑う場合は staging の S3（`flexq-stg-api-trackaudiobucket-*`）からテイクとトラックを取得し相互相関で `startPositionMs` を検証する（イヤホンなし・有線のテイクはかぶりで相関が取れる） |
| トラックの出だしが引っかかる | トラック音源のローカルキャッシュに失敗してストリーミングにフォールバックしている（`Failed to cache project track audio` のログ。URL 再取得後も失敗した場合は「トラック音源のダウンロードに失敗したため…」のアラートが出る）。空き容量・URL 期限切れを確認。アラートなしで引っかかる場合はキャッシュ以外（Android 低スペック端末での Oboe のアンダーラン等）を疑う |
| 開始直後に 502 | `PostRecordSeparateFunction` の CloudWatch ログ（Replicate API エラーの詳細が出る） |
| failed になる | [Replicate ダッシュボード](https://replicate.com)の prediction ログ。AAC 化以前の録音（PCM-in-M4A）は読めず failed になる（仕様） |
| processing のまま進まない | 一時エラーはポーリングごとにリトライされ、連続 5 回失敗で failed に落ちる。`GetRecordSeparateStatusFunction` の CloudWatch ログを確認 |

### 初回チュートリアル・画面ごとのヒント（TASK-139 / TASK-140）

ログイン後の PROJECT LIST で、プロジェクト 0 件のユーザーに 2 ページのポップアップ（ようこそ → 新規作成の動画）を 1 回だけ表示する。

- 表示判定は `src/hooks/useOnboardingTutorial.ts`: プロジェクト一覧の取得が**成功した**最初のタイミングで 1 回だけ判定し、完了済み（`src/utils/tutorialStorage.ts`・AsyncStorage の端末単位）なら出さない。**プロジェクトが 1 件以上あれば出さずに完了扱い**にする（OTA 配信時にリリース済みのユーザー全員へ出さないため）。スキップ・「あとで」・「プロジェクトを作成する」・Android の戻るのどれでも完了を記録する
- 未完了の間はレビュー依頼（`useReviewPrompt`）を出さない（同じ画面で重ならないように。起動回数のカウントは続ける）
- PROFILE の「HOW TO USE」で案内の一覧（はじめに / プロジェクト編集 / DRAFTS。`TutorialGuideModal`）を開き、いつでも見返せる（見返しても完了の記録は変えない）。ページの文言・動画は `src/constants/tutorial.ts`、描画は `src/components/features/tutorial/TutorialModal`（中身は `TutorialCarousel`）
- **画面ごとのヒント（TASK-140）**: プロジェクト編集（歌詞 → CUE のタップ / ダブルタップ / 長押し → REC の 5 ページ）と DRAFTS（クイックメモ / クイック録音の 2 ページ）を、その画面を初めて開いたときに 1 回だけ出す。判定は `src/hooks/useScreenHints.ts`（共通の流れは `useFirstTimeTutorial`・完了フラグは `tutorialStorage` の画面別のキー `tutorial.<id>.completed`）。**使い慣れたユーザーには出さずに完了扱い**: プロジェクト編集は「開いたプロジェクトに録音か歌詞がある」か「プロジェクトが 2 件以上」（最初の 1 件を作った直後の新規ユーザーにだけ出る。件数は未完了の端末で 1 回だけ API で取る）、DRAFTS は「メモか録音が 1 件でもある」。demo アカウントはどちらにも当てはまるため、既存の E2E はヒントで塞がれない
- 動画（`src/assets/video/tutorial-new-project.mp4` と読み込み中のポスター `-poster.jpg`）は expo-av の `Video` で無音・ループ再生する（ネイティブ変更なし・OTA で届く）。**UI を変えたら撮り直す**: dev の Metro を起動し、開発ビルドを入れたシミュレーターで `.maestro/tutorial/record.sh <udid>` を実行すると、チュートリアル用アカウントの初期化 → ログイン →（最後に開く編集画面でプロジェクト編集のヒントが出ないよう、API で 2 件目のプロジェクトを足す `01b`）→ 録画 → ステータスバーの切り落とし → 静止区間の短縮（`trim.py`）→ ポスター生成まで行う（要 ffmpeg）。撮影用トラックのアートワークは `scripts/generate-tutorial-artwork.py` で生成したもの（写真・イラスト素材は使わない）
- **ヒントの動画（`src/assets/video/hint-*.mp4`）の撮り直し**: Metro を `EXPO_PUBLIC_SHOW_TOUCHES=1 npx expo start` で起動し（タップした位置に印を出す撮影用の表示。`src/components/dev/TouchIndicatorBoundary`・`__DEV__` 限定で配信・本番には出ない）、`.maestro/tutorial/record-hints.sh <udid> [project-edit|drafts|all]` を実行する。前準備（`hints/prepare-*.yaml`）→ シーンごとの録画（`record-scene.sh`）→ 変換まで行う。撮影モードでは CUE のダブルタップの判定を 600ms に広げ（Maestro の連続タップは約 290ms 間隔で 250ms に収まらない）、LogBox と録音再生画面のデバッグ表示を消す。**歌詞とメモ本文のエディタ（WebView）はシミュレーターで自動入力できない**ため、歌詞は API で入れた状態から見せ、クイックメモは「タイトル入力」と「API で作った本文入りのメモを保存」の 2 区間をつなげている。録音中の停止ボタンは座標で押す（iPhone 18 Pro 基準。端末を変えたら `hints/pe-5-rec.yaml` / `drafts-2-quick-record.yaml` の座標を測り直す）。変換だけやり直すときは `FROM_RAW=<録画> record-scene.sh` を使う

### 開発ビルド（実機検証用）

#### Expo Go は使えない

TASK-121 で導入した `react-native-audio-api`（設定プラグインあり）をはじめ、`expo-speech-recognition` /
`@10play/tentap-editor` / `react-native-device-info` など **Expo Go に同梱されないネイティブモジュール**を
使っているため、Expo Go では動きません。`react-native-audio-api` は起動時の画面連鎖で読み込まれるので、
無い環境では白画面ではなく**起動直後にクラッシュ**します
（`Failed to install react-native-audio-api: The native module could not be found.`）。

代わりに **開発ビルド（expo-dev-client）** を使います。これが Expo 公式の Expo Go 代替です。

#### 使い分け

| 用途 | 作り方 | 接続先 |
|------|-------|-------|
| シミュレーター / エミュレーター（日常開発・E2E） | ローカルビルド `yarn ios` / `yarn android` | `yarn start` の Metro |
| **実機**（TestFlight / Play 内部テスト前の検証） | `eas build --profile development-device` | dev チャンネルの OTA |

**ネイティブ依存を変えていない限り、開発ビルドは作り直し不要**です。JS の変更は `dev` ブランチへの
マージで OTA が届きます（`runtimeVersion` を上げたときだけ作り直す）。

#### TestFlight / Play 版との共存（アプリバリアント）

実機用の開発ビルドは **`com.yoshiydp.lyricsapp.dev`** という別のバンドル ID で作るため、
TestFlight / Play 内部テストのビルドと**同じ端末に同時に入れられる**。ホーム画面では
アプリ名で見分ける（`FlexQ` = ストア配信版 / `FlexQ Dev` = 開発ビルド）。

切り替えは `app.config.js` が環境変数 `APP_VARIANT` を見て行う。`eas.json` の各ビルド
プロファイルで設定している。

| APP_VARIANT | アプリ名 | バンドル ID | アイコン | プロファイル |
|------------|---------|-----------|---------|------------|
| `development` | FlexQ Dev | `com.yoshiydp.lyricsapp.dev` | 下部に **Dev** の帯 | `development-device` |
| `staging` | FlexQ STG | `com.yoshiydp.lyricsapp` | 下部に **STG** の帯 | `staging` |
| （未設定） | FlexQ | `com.yoshiydp.lyricsapp` | 素のアイコン | `production`・ローカルビルド |

バリアント用のアイコンは `swift scripts/generate-variant-icons.swift` で生成する
（`icon.png` / `adaptive-icon.png` に帯を重ねて `-stg` / `-dev` を書き出す）。
元のアイコンを差し替えたら再実行すること。Android は前景画像の中央 66.7% しか
表示されないため、帯の位置が iOS と異なる。

> **アイコンはネイティブ資産なので OTA では変わらない。** 帯付きアイコンが反映されるのは
> 次回のビルドから。

> **ローカルビルド（`yarn ios` / `yarn android`）と EAS の `development` プロファイルでは
> 設定しない。** シミュレーター / エミュレーターには TestFlight 版が入らないので衝突せず、
> E2E（`.maestro` の `appId` は素の `com.yoshiydp.lyricsapp`）もそのまま動かせるため。
> 実機で E2E を回す場合だけ `appId` の違いに注意する。

**制約: 開発バリアントでは Google ログインが使えない。** OAuth クライアントはバンドル ID /
パッケージ名に紐づくため。使えるようにするには Google Cloud（`lyrics-app-492415`）で
`com.yoshiydp.lyricsapp.dev` 用のクライアントを追加作成する:

- iOS: iOS クライアントを作成 → 逆順クライアント ID を `EXPO_PUBLIC_GOOGLE_IOS_URL_SCHEME` に設定
- Android: Android クライアントを作成（パッケージ名 + EAS のキーストアの SHA-1。
  `eas credentials` で確認できる）→ `EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID` を差し替え。
  **「詳細設定 → カスタム URI スキームを有効にする」を ON にすること**

未設定の間もメール / パスワードのログインは使えるため、Google ログイン自体を検証したいとき以外は
支障がない。

#### 実機用の開発ビルドを作る・配る

```bash
# Android（APK）。インストールリンク / QR が発行される
eas build --profile development-device --platform android

# iOS（アドホック配布。事前に UDID 登録が必要）
eas device:create                    # 端末未登録の場合のみ（QR / リンクから登録）
eas build --profile development-device --platform ios
```

- ビルド完了後に出る URL を端末で開いてインストールする（Android は Play を経由しない・iOS は TestFlight 不要）
- 登録済み端末は `eas device:list --apple-team-id GSAWY4TUK9` で確認できる（開発ビルドの `com.yoshiydp.lyricsapp.dev` は開発者のチームに残している）
- [Expo Orbit](https://docs.expo.dev/build/orbit/)（macOS アプリ）を使うと、EAS のビルドをワンクリックで
  シミュレーター・実機にインストールできる（任意）

#### 新しい配信を開く（起動時は前回開いた URL がそのまま開く）

開発ビルド（expo-dev-launcher）は起動すると**前回開いた URL をそのまま読み込み直し、ランチャー画面を通らない**
（`DEV_CLIENT_TRY_TO_LAUNCH_LAST_BUNDLE` の既定 = 直近に開いたアプリを再読み込み）。
ランチャーの Updates タブから選んだ update は `https://u.expo.dev/<project>/group/<group ID>` という**特定の版を指す URL**で
開かれるため、完全終了して再起動しても同じ版が開き、dev に新しい配信が届いても切り替わらない
（2026-10-12、TASK-129 の確認時に #439 の古い版が開き続け「共有ボタンが出ない」と誤認した）。

**推奨: dev のチャンネル URL で一度開いておく。** 次のリンクを端末で開く（iPhone は Safari のアドレスバーかメモアプリ。
Android は `exp+mobile://` のリンクが LINE などでタップできないことがあるため、開発メニュー（端末を振る）→「Go home」→
ランチャーの「Enter URL manually」に下の `https://u.expo.dev/…` をそのまま貼って Connect する）:

```
exp+mobile://expo-development-client/?url=https%3A%2F%2Fu.expo.dev%2F216ca5f0-4ffc-4067-bfbf-5f56aba4924b%3Fchannel-name%3Ddev%26runtime-version%3D1.2.0
```

- `url=` の中身は `https://u.expo.dev/216ca5f0-4ffc-4067-bfbf-5f56aba4924b?channel-name=dev&runtime-version=1.2.0` を URL エンコードしたもの。
  この URL は **dev チャンネル・runtime 1.2.0 の最新 update** を返し、platform はアプリが送るヘッダーで決まるため iOS / Android で同じリンクが使える
- 開発ビルドは前回開いた URL を起動のたびに取得し直す（埋め込み update なし・常に確認）ため、このリンクで一度開いておけば
  **以後は FlexQ Dev を完全終了 → 再起動するだけで最新の配信が開く**
- `runtime-version` は `app.json` の `runtimeVersion` と一致させる。runtimeVersion を上げたときはリンクも書き換える（そのときは開発ビルドの作り直しも必要）
- **runtimeVersion を上げた開発ビルドを上書きインストールしたら、新しいリンクで開き直す**。前回の URL（旧 runtime のチャンネル URL や特定の版）がそのまま開き、新機能が出ないように見える（2026-10-24、TASK-132 の 1.2.0 ビルドで iOS / Android とも発生。iOS は Apple のボタン、Android はプロフィールの Apple の行が出なかった）
- 動作確認が取れていないのは「次の dev 配信後の再起動で版が切り替わること」のみ（チャンネル URL が最新 update を返すことは 2026-10-12 に curl で確認済み）。
  切り替わらない場合は下の「Go home」の手順で開き直す

特定の版を開きたいとき（Updates タブから選んだ版に固定される）:

1. 開発メニューの「Go home」でランチャーに戻る（開発メニューの出し方: iPhone は端末を振る / 3 本指で画面を長押し、Android は端末を振る）
   → ランチャー下部の **Updates** タブ → ブランチ `dev` → 開きたい update を選ぶ
2. または group URL のリンクを開く: `exp+mobile://expo-development-client/?url=<URL エンコードした https://u.expo.dev/216ca5f0-4ffc-4067-bfbf-5f56aba4924b/group/<group ID>>`
   （group ID は `eas update:list --branch dev --limit 3 --json` の `group`）

この方法で開いたあと最新に戻すには、上のチャンネル URL のリンクをもう一度開く。
シミュレーター / エミュレーターでは `xcrun simctl openurl booted "<リンク>"` でどちらのリンクも開け、実機と同じ配信物の再現確認に使える（Metro は不要）。

どれもうまくいかない場合は、FlexQ Dev をアンインストールして入れ直す（次項）。
入れ直した直後は前回の URL が無いため、起動時にランチャー画面が出る。

#### インストール用ファイルの期限と再インストール

EAS の内部配布（`development-device`）のビルドは、**インストール用ファイル（IPA / APK）が作成から
約 2 週間で期限切れ**になる（実測: 9/27 作成 → 10/11 期限、10/12 作成 → 10/26 期限）。
期限後はビルドページの Install もファイルの取得も失敗するため、**アンインストールした・別の端末に入れる
場合は、ネイティブ依存を変えていなくても開発ビルドを作り直す必要がある**（入れたままのアプリは期限後も使える）。

期限の確認:

```bash
eas build:list --platform ios --build-profile development-device --limit 3 --json --non-interactive \
  | python3 -c "import json,sys; [print(b['id'], (b.get('expirationDate') or '')[:10]) for b in json.load(sys.stdin)]"
```

再インストールの手順:

```bash
# 1. 作り直す（ネイティブ依存が同じなら develop から作ってよい。JS は OTA で読み込むため）
eas build --profile development-device --platform ios       # iOS（登録済み UDID 向けのアドホック配布）
eas build --profile development-device --platform android   # Android（APK）
```

2. 完了後に出るビルドページ（`https://expo.dev/accounts/flexq-studio/projects/mobile/builds/<build ID>`）を端末で開き、**Install** をタップする
   - iOS: Safari で開く。端末が未登録なら先に `eas device:create`
   - Android: ブラウザで APK をダウンロードしてインストール（「提供元不明のアプリ」の許可を求められたら許可）。
     署名が違うと上書きできないため、既存の FlexQ Dev を先にアンインストールする
3. FlexQ Dev を開くとランチャー画面が出る。上の「新しい配信を開く」の**チャンネル URL のリンク**を端末で開く（以後は再起動で最新が開く。ランチャーの **Updates** → `dev` → 最新の update を選んでもよいが、その版に固定される）
4. メールアドレスとパスワードでログインする（開発バリアントでは Google ログイン不可）

> 上り回線が遅いと EAS へのアップロード表示が「0 / 151 MB」のまま動かないことがあるが、送信は進んでいる
> （約 200 KB/s の回線で 15 分）。止まったと判断して中断しない。

#### チャンネルの対応（EAS Update）

`eas.json` の `channel` と、GitHub Actions が配信する `eas update --branch` の名前が一致していないと
**OTA はどのビルドにも届かない**。現在の対応は次のとおり:

| チャンネル | 紐づく branch | 受け取るビルド |
|-----------|--------------|--------------|
| `dev` | `dev` | `development` / `development-device` |
| `staging` | `staging` | `staging`（TestFlight / Play 内部テスト） |
| `production` | `production` | `production` |

`eas channel:list` で対応を確認できる。新しいチャンネルは `eas channel:create <名前>` で作る
（同名の branch に自動で接続される）。

> 2026-09-26 まで `dev` チャンネルが存在せず（`development` チャンネルが branch `development` を
> 指していた）、dev ブランチへのマージで配信していた OTA がどのビルドにも届いていなかった（TASK-123）。

---

### EAS ビルド（実機配布）

#### 概要

TestFlight 経由でテスター・面談相手にアプリを配布する場合は EAS Build を使います。

テスター側の手順はこれだけです（UDID 登録不要・不特定多数に配布可能）：
1. App Store で **TestFlight** をインストール（無料・初回のみ）
2. 開発者から届いた**招待リンク**をタップ
3. TestFlight 上で「インストール」をタップ

#### TestFlight 配布の全手順

**ステップ 1: ビルドを作成**
```bash
eas build --profile staging --platform ios
```
- `staging` プロファイルのビルドは**運営側 staging 環境**（`flexq-stg-api`）に接続する（`eas.json` の `env` で API URL を固定済み。`.env` の dev URL は使われない）

**ステップ 2: App Store Connect にアップロード**
```bash
eas submit --profile staging --platform ios
```
- Apple ID でのログインを求められる
- 完了すると App Store Connect の TestFlight にビルドが届く（5〜10分）

**ステップ 3: 外部テストグループを作成（App Store Connect）**
1. [App Store Connect](https://appstoreconnect.apple.com/apps/6762039606/testflight/ios) を開く
2. TestFlight タブ → 左サイドバー「外部テスト」の「+」
3. グループ名を入力（例: `ベータテスター`）
4. ビルドをグループに追加 → 「Apple の審査に提出」（**初回のみ**・数時間以内に完了）
5. 「設定」タブ → **「公開リンク」を有効化**

**ステップ 4: テスターに招待リンクを送る**
- 公開リンクを LINE やメールで送るだけ
- 審査は土日祝関係なく 24 時間対応（通常数時間以内）

> **注意:** 初回の外部テスト審査通過後は、以降のビルド更新に審査は不要。新しいビルドを `eas submit` してグループに追加するだけで自動配信される。

#### eas.json の配布方式

| プロファイル | distribution | チャンネル | 用途 |
|------------|-------------|-----------|------|
| `staging` | `store` | staging | TestFlight / Play 内部テスト経由でテスター配布 |
| `production` | `store` | production | App Store リリース |
| `development-device` | `internal` | dev | **開発者の実機**（TestFlight 前の検証。iOS は登録済み UDID のアドホック配布） |
| `development` | `internal` | dev | シミュレーター専用（通常はローカルビルドを使うため EAS では作らない） |

> **注意:** `distribution: "internal"` は iOS で UDID 登録が必要なため、面談・外部テスターには `store`（TestFlight）を使用する。開発者自身の端末は UDID を登録済みなので `development-device` が使える。

#### App Store Connect アプリ情報

| 項目 | 値 |
|------|---|
| App Store Connect App ID | `6762039606` |
| Bundle ID | `com.yoshiydp.lyricsapp` |
| TestFlight URL | https://appstoreconnect.apple.com/apps/6762039606/testflight/ios |
| App Store URL | https://apps.apple.com/jp/app/flexq/id6762039606 |

> **公開状況:** iOS 版は 2026-11-05 に App Store で公開済み。Android 版は Google Play の一般公開前（クローズドテストの要件を満たすまで内部テストで配布）で、`production` プロファイルの submit 先も当面は内部テストトラックのまま。

> **iPad は非対応（`app.json` の `ios.supportsTablet: false`・TASK-132 で変更）。** iPad では iPhone 版が拡大表示（互換モード）で動き、インストール自体はできる。`true` のままだと App Store 申請に iPad 13 インチのスクリーンショットが必須になり、iPad のレイアウト（横向き・分割表示）も審査対象になる。**App Store では一度 iPad 対応で公開したアプリから iPad 対応を外せない**ため、初回リリースは非対応とし、リリース後に App Store Connect のアナリティクスで iPad からのダウンロード数を見て、iPad 用レイアウトを設計してから対応する（2026-10-24 決定）

#### App Store の言語欄（TASK-136）

App Store の「言語」は**ストアの掲載情報ではなく、提出したアプリの中の `.lproj` フォルダで決まる**（[Apple DTS の回答](https://developer.apple.com/forums/thread/771741)。`CFBundleLocalizations` はフォルダがない場合の補助）。UI の文言は JS にあるためフォルダが自動では作られず、1.0.0 は開発言語の既定値のまま「英語」と表示された。

- `app.json` の `locales` と `languages/ja.json` で `ja.lproj/InfoPlist.strings` を生成し、`ios.infoPlist` の `CFBundleDevelopmentRegion` / `CFBundleLocalizations` も日本語にしている
- **権限の説明文は `app.json` と `languages/ja.json` の両方にある**。変更するときは両方を揃える（日本語環境では `languages/ja.json` の文言が表示される）
- `languages/ja.json` に `CFBundleDisplayName` を入れないこと。バリアントのアプリ名（FlexQ STG / FlexQ Dev）を上書きしてしまう
- ネイティブ設定なので OTA では届かず、反映には新しいビルドが必要。IPA の確認は `unzip -l <ipa> | grep lproj`、公開後の確認は `curl -s 'https://itunes.apple.com/lookup?id=6762039606&country=jp'` の `languageCodesISO2A`

#### Google Play 内部テスト配信（Android の TestFlight 相当）

Android のテスター配布は Google Play Console の **内部テスト** トラックを使います（審査なし・最大 100 名・アップロード後数分で配信）。より広い範囲でのテストが必要になったら「クローズドテスト」（初回審査あり）へ昇格します。

`eas.json` の Android ビルド・submit 設定は整備済みです（TASK-60）：

| プロファイル | ビルド | submit 先 |
|------------|-------|-----------|
| `development` | APK（developmentClient） | — |
| `staging` | AAB | 内部テストトラック（`track: "internal"`） |
| `production` | AAB | 内部テストトラック（当面。リリース段階でクローズドテスト → 製品版トラックへ昇格する） |

> **初回セットアップは完了済み（2026-07-26）。** Play Console のアプリ登録・サービスアカウント・初回 AAB 手動アップロード（versionCode 4）まで実施済みのため、以降は「配布手順」の `eas build` → `eas submit`（= `/playstore`）だけで配信できる。

**初回セットアップの記録（別アカウントで再構築する場合の手順）:**
1. [Google Play Console](https://play.google.com/console) のデベロッパーアカウントを登録（$25 買い切り。電話番号は `+81` + 先頭 0 なしの国際形式）
2. Play Console でアプリを作成（パッケージ名 `com.yoshiydp.lyricsapp`。**パッケージ名は最初にアップロードした AAB で確定し変更不可**）
3. Google Cloud（`lyrics-app-492415`・iOS OAuth と同じプロジェクト）でサービスアカウント `play-publisher@lyrics-app-492415.iam.gserviceaccount.com` を作成して JSON キーを発行し、**Play Console の「ユーザーと権限」から通常ユーザーと同様に招待**して「Lyrics App」への リリース権限を付与する（旧「API アクセス」ページは廃止済み）。あわせて Google Cloud 側で **Google Play Android Developer API を有効化**する（未有効だと `eas submit` が PERMISSION_DENIED になる）
4. JSON キーをリポジトリ直下の `credentials/google-play-service-account.json` に配置する（`credentials/` は gitignore / easignore 済み。**絶対にコミットしないこと**）
5. **最初の 1 本目の AAB のみ Play Console の画面から手動アップロードが必要**（以降は `eas submit` で自動化できる）。新規アプリの初回公開はストア反映まで 30 分〜数時間かかる

> **補足:** アプリ情報（ストア掲載情報など）の設定が未完了の状態で `eas submit` が失敗する場合は、`releaseStatus: "draft"` を一時的に `submit.<profile>.android` へ追加してドラフトとして提出できる。セットアップ完了後は削除してよい（デフォルトは即時公開の `completed`）。

**配布手順（セットアップ完了後）:**
```bash
# 1. ビルド（AAB）
eas build --profile staging --platform android

# 2. Play Console 内部テストトラックへアップロード
eas submit --profile staging --platform android
```

**テスターへの配布:**
1. Play Console → テスト → 内部テスト → 「テスター」タブでテスターの Google アカウント（メールアドレス）をリストに追加
2. 「リンクをコピー」で参加 URL を取得し、LINE やメールで送る
3. テスターはリンクを開いて「参加」→ Play ストアからインストール（TestFlight のような専用アプリは不要）

> **代替手段:** Play Console を経由せず配布したい場合は **Firebase App Distribution**（APK 配布・審査なし）も利用できる。ただしテスター側にインストール用アプリ（App Tester）の導入が必要になるため、基本は Play 内部テストを使う。

#### EAS ビルドの注意点

**アーカイブサイズ**
- EAS はプロジェクト全体を圧縮してアップロードする
- `.easignore` で不要ファイルを除外しないとアップロードに時間がかかる（または失敗する）
- 除外対象: `node_modules`、`api`（Lambda コード）、`.aws-sam`（SAM ビルドキャッシュ）、`docs/` など
- `.easignore` を変更した場合は必ずコミットしてからビルドを実行する

**Node.js バージョン**
- EAS Build サーバーの Node は `eas.json` の各ビルドプロファイルの `node` で固定する（ストア配信用の `staging` / `production` に `24.22.1` を設定済み。`.nvmrc` / CI / Lambda ランタイムと同じ 24 系）
- `development` / `development-device` プロファイルは `node` 未指定で EAS のイメージ既定値（SDK 54 のイメージは Node 20.19.4）が使われる。開発ビルドも Node 24 で揃えたい場合は同じ `node` を追加する

**Yarn 4 (Berry) の認識**
- EAS Build サーバーはデフォルトで Yarn Classic を想定している
- このプロジェクトは Yarn 4.12.0 を使用しているため、`eas-build-pre-install.sh` で Corepack を有効化している
- `package.json` の `eas-build-pre-install` スクリプトも同様の役割（二重対策）
- `eas-build-pre-install.sh` は EAS がビルド前に自動実行するフックファイル（削除しないこと）

```bash
# eas-build-pre-install.sh の内容
corepack enable
corepack prepare yarn@4.12.0 --activate
```

**ビルド失敗時の確認手順**
1. `eas build:view <build-id>` でステータス確認
2. Expo ダッシュボード（https://expo.dev）でログを確認
3. `Install dependencies` フェーズで失敗している場合は Yarn バージョン不一致が疑われる
4. ローカルで `yarn install --immutable` を実行して lockfile が最新か確認する

**Apple Developer アカウント要件**
- Apple Developer Program（年間 $99）への登録が必要
- チーム ID: `26G8U8BH3V`（運営者の個人登録。2026-12-04 に開発者のチーム `GSAWY4TUK9` からアプリを譲渡）。開発ビルドの `com.yoshiydp.lyricsapp.dev` は開発者のチームに残している
- Bundle ID: `com.yoshiydp.lyricsapp`
- EAS ビルド実行時に Apple ID でログインする（セッションは自動キャッシュされる）
- 譲渡後の最初の `staging` / `production` ビルドでは、Apple ID でログインして運営者のチームを選び、App Store 用の配布証明書とプロビジョニングプロファイルを作り直す（EAS に登録済みのものは旧チーム `GSAWY4TUK9` のもの）

---

### デプロイフロー

ブランチへのマージをトリガーに、GitHub Actions（ESLint + `tsc --noEmit` → Jest → EAS Update）が各チャンネルへ OTA 配信します。lint・型チェック・test のいずれかが失敗した場合は配信が中止されます。

> 型チェック（`yarn typecheck`）は PR / push の CI（`ci.yml`）と各デプロイワークフローの lint ジョブで実行されるため、ローカルでも `yarn lint` / `yarn test:ci` とあわせて通してからコミットする（TASK-109）。

> **ネイティブ依存を追加・更新したら `app.json` の `runtimeVersion` を必ず上げる**（固定文字列方式。例: TASK-121 の react-native-audio-api 追加で `1.0.0` → `1.1.0`、TASK-132 の expo-apple-authentication / expo-crypto 追加で `1.1.0` → `1.2.0`）。上げずにマージすると、そのネイティブモジュールを持たない既存ビルド（TestFlight / Play 内部テスト / 開発ビルド）にも OTA が届き、起動時にモジュール未検出でクラッシュする。上げたあとは新しい runtimeVersion のビルド（`/testflight` / `/playstore`・開発ビルドは `yarn ios` / `yarn android`）を作るまで OTA は誰にも届かない。誤って配信した場合は `eas update:republish --branch <dev|staging|production> --group <直前の正常な group ID>` で旧 runtimeVersion 向けに戻す

> **例外: 同一 Expo SDK 内のパッチ更新（`npx expo install --fix` で揃える `~x.y.z` の差分）は runtimeVersion を上げない**（TASK-131 で 2026-10-23 に判断）。JS からネイティブへの呼び出し面が旧版と同一であること（更新対象パッケージの build JS でネイティブモジュール呼び出しを base と比較）を確認したうえで据え置く。ネイティブ側の修正（expo-updates / expo-file-system のセキュリティ修正など）は OTA では届かず次回の TestFlight / Play / 開発ビルドで反映されるため、リリース時にビルドを作る。呼び出し面に差分がある場合やメジャー / SDK 更新は従来どおり上げる

```
feature/TASK-X ──PR──▶ dev ──────▶ EAS Update: dev チャンネル（開発側 AWS: lyrics-dev-api）
      │  実機確認 OK 後
      └────────PR──▶ develop ────▶ EAS Update: staging チャンネル（運営側 AWS: flexq-stg-api）
                        │  検証 OK 後
                        └──PR──▶ master ▶ EAS Update: production チャンネル（運営側 AWS: flexq-prod-api）
```

- `dev` ブランチはマージ専用の実機確認場所。リリース区切りごとに `develop` で強制リセットして未マージ機能の滓を溜めない
- 旧 `staging` ブランチは削除済み（2026-08-14）。ブランチは `dev` / `develop` / `master` の 3 本のみ

#### dev への配信（日常の実機確認）

1. feature ブランチから `dev` への PR を作成・マージ
2. ワークフロー `Deploy to Dev (EAS Update)` が dev チャンネルへ配信（API URL は Secrets の `EXPO_PUBLIC_API_BASE_URL_DEV`）
3. 実機の開発ビルド（`development-device` プロファイル）を完全終了 → 再起動する（dev の**チャンネル URL**で開いてある端末は最新が開く。ランチャーの Updates タブから特定の update を開いた端末はその版に固定されるため、「Go home」→ **Updates** → `dev` → 最新を選び直すかチャンネル URL を開き直す。「開発ビルド（実機検証用）」の「新しい配信を開く」を参照）
4. Lambda（`api/` 配下）に変更がある場合は、あわせて `lyrics-dev-api` へ手動 SAM デプロイ（`/deploy-api-dev`）

#### staging への配信（リリース前検証）

1. dev で実機確認が済んだ feature ブランチから `develop` への PR を作成・マージ（`/task-done` が Notion 更新とあわせて自動化）
2. ワークフロー `Deploy to Staging (EAS Update)` が staging チャンネルへ配信（API URL は Secrets の `EXPO_PUBLIC_API_BASE_URL` = 運営側 stg）
3. TestFlight / Google Play 内部テストのビルド（`--profile staging`）もこの環境に接続する
4. Lambda 変更がある場合は `flexq-stg-api` へ手動 SAM デプロイ（`/deploy-api-stg`・`AWS_PROFILE=flexq-ops`）

#### production への配信（リリース）

1. `develop` から `master` への PR を作成・マージ（`/pr-master`）
2. ワークフロー `Deploy to Production (EAS Update)` が production チャンネルへ配信（API URL は Secrets の `EXPO_PUBLIC_API_BASE_URL_PROD` = 運営側 prod）
3. Lambda 変更がある場合は `flexq-prod-api` へ手動 SAM デプロイ（`AWS_PROFILE=flexq-ops`）

#### スキーマ変更（api/template.yaml）の反映

テーブル追加・GSI 追加などのスキーマ変更は、**dev → staging → production の順に手動 SAM デプロイで昇格**させる（コマンドは「AWS API Gateway」の「SAM デプロイ（手動）」参照）。各段階で動作確認を済ませてから次の環境へ進める。

> 旧 `Sync Schema to Production` ワークフローは旧アカウント（`lyrics-prod-api`）向けだったため廃止済み（TASK-77）。スキーマ反映は上記の手動 SAM デプロイのみで行う。

**GitHub Secrets（現行）:**

| Secret 名 | 説明 |
|-----------|------|
| `EXPO_TOKEN_2` | EAS デプロイ用トークン |
| `EXPO_PUBLIC_API_BASE_URL_DEV` | dev API Gateway URL（開発側 `lyrics-dev-api`） |
| `EXPO_PUBLIC_API_BASE_URL` | staging API Gateway URL（運営側 `flexq-stg-api`） |
| `EXPO_PUBLIC_API_BASE_URL_PROD` | production API Gateway URL（運営側 `flexq-prod-api`） |
| `JWT_SECRET_PROD` | production 用 JWT シークレット（運営側 prod の値と一致させる） |
| `AWS_ACCESS_KEY_ID_OPS` / `AWS_SECRET_ACCESS_KEY_OPS` | 運営者アカウントの `flexq-deploy` キー（現在どのワークフローからも未使用。CI から SAM デプロイする場合に使う） |

### パスエイリアス

`@/` は `src/` に対応します。`tsconfig.json`、`babel.config.js` (module-resolver)、`jest.config.js` (moduleNameMapper) で設定されています。

### スタイリング

- グローバルカラーパレット: `src/globalStyles/colors.ts` (ゴールドアクセントのダークテーマ)
- コンポーネントスタイルは React Native の `StyleSheet.create()` を使用し、各コンポーネントと同じ場所に配置

### テスト

テストはソースファイルと同じ場所に配置します (`Component.tsx` の隣に `Component.test.tsx`)。`@testing-library/react-native` を使用。Expo モジュールとアイコンのモックは `__mocks__/` と `jest.setup.js` にあります。

### E2E テスト（Maestro）

E2E テストのフローは `.maestro/flows/` に YAML 形式で管理します。iOS シミュレーター・Android エミュレーターの両方で実行できます。

**ディレクトリ構成（`docs/test-cases.md` ベース）:**

```
.maestro/
├── config.yaml            # ワークスペース設定（flows の glob）
├── scripts/               # runScript 用 JS（dev API を直叩きするデータ準備・後始末）
└── flows/
    ├── helpers/           # 共通ヘルパー（launch-app / login / hide-keyboard など。glob 対象外）
    └── <セクション番号-slug>/   # docs/test-cases.md のセクションに対応
        └── <ケースID>-<slug>.yaml   # 例: 08-project-edit/PE-11-track-deleted-notice.yaml
```

- 各フローは docs/test-cases.md のケース ID を代表 ID としてヘッダーコメント（ID / シナリオ名 / 前提条件 / 操作手順 / 期待結果 / 備考）に記載し、`tags` にセクション ID（例: `PE`）とケース ID（例: `PE-11`）を付与する
- 削除や異常状態など UI 操作では準備しにくい前提データは、フロー内の `runScript`（`.maestro/scripts/*.js` + `http`）で dev API を直接呼び出してセットアップ・後始末する。テストデータ名には `e2e-` prefix を付け、セットアップ時に前回の残骸を掃除して冪等にする（例: `pe11-setup.js`）。作成に外部 API の実行（Replicate 等）が必要なデータは demo アカウントの既存サンプルを読み取り専用で使い、`updatedAt` の更新やブックマークで一覧先頭に出す（例: `sy05-setup.js`）
- リスト項目の `Pressable` は子テキストがグループ化され、ラベルが「タイトル, 日付 …」の連結になるため `'.*タイトル.*'` の部分一致で探す。表示領域の狭い内側の ScrollView では枠外の項目も階層上は「表示中」扱いになり `scrollUntilVisible` → `tapOn` が枠外をタップして失敗するため、対象を先頭に出す前提データにする
- ネイティブ UI を伴う操作のうち、**iOS の写真ピッカー（PHPicker）は Maestro から操作できる**ため自動化している（`07-new-project/NP-07`）。グリッドの写真は `id: PXGGridLayout-Info` + `index` で選び、`allowsEditing: true` のトリミング画面は `(選択|Choose)` をタップする（トリミング画面は端末が日本語でも英語表記になることがある）。事前にシミュレーターへ画像を入れておくこと（`xcrun simctl addmedia <udid> <画像>`）
- DocumentPicker（ファイル選択）と Android の写真ピッカーは E2E 対象外（導線表示までを検証し、実操作は `docs/test-cases.md` の手動確認に残す）
- **iOS の共有シート（`Share.share` が開く UIActivityViewController）の中は tapOn しない**: シートは別プロセスの画面で、中の要素の座標がシート基準で返るため、`tapOn: 'Copy'` などはシートの外（閉じる領域）を押してシートを閉じてしまう。内容はアクセシビリティに公開されるテキストでアサートし（テキスト共有は本文全文、ファイル共有はファイル名とサイズ。例: `16-quick-memo/QM-11`）、`tapOn: id: 'PopoverDismissRegion'` で閉じる。コピー・「ファイル」に保存まで確かめたい場合は、シート左上の絶対座標を足した `point` で押す（初回のタップは無視されることがあり 2 回押す）手動検証にとどめる

**実行前提:**
- `yarn start` で開発サーバーを起動済み（dev 環境に接続）。非対話で起動する場合は `CI=1 npx expo start`（ファイル監視なし。ソース変更後は再起動が必要）
- iOS シミュレーターまたは Android エミュレーターに開発ビルド（expo-dev-client）をインストール済み（初回のみ `yarn ios` / `yarn android`）
- **手動ログアウトは不要**（各フローが起動時に `clearState` + `clearKeychain` でアプリ状態を初期化し、ログイン画面から開始する。Expo Dev Client のランチャー画面・初回ダイアログ・Continue 後に残る開発メニュー（iOS は `Close`、Android は back）、iOS のパスワード保存ダイアログ（`今はしない`）も `helpers/launch-app.yaml` / `helpers/login.yaml` が自動処理する）

**実行方法:**

```bash
maestro test .maestro                    # 全フロー（config.yaml の glob で実行）
maestro test .maestro --include-tags=PE  # セクション単位（tags で絞り込み）
maestro test .maestro/flows/02-sign-in/SI-04-login.yaml  # 単一フロー（ファイル指定）
scripts/e2e-ban.sh                       # アカウント停止（AS）フロー。BAN 前提のため通常実行（config.yaml の excludeTags: requires-ban）から除外されている
# デバイスが複数接続されている場合は明示指定（例: Android エミュレーター）
maestro --device emulator-5554 test .maestro
```

**モック API 前提のフロー（`tags: mock`）:** 認証コード入力ステップのように、dev（AWS）では実際のメール受信が必要で自動化できないケースはモック API サーバー前提のフローとして用意している（固定コード `123456`）。`config.yaml` の `excludeTags` により通常実行（`maestro test .maestro`）からは除外される。

```bash
yarn mock:server                             # 別ターミナルで起動（http://localhost:3000）
# .env.local に EXPO_PUBLIC_API_BASE_URL=http://localhost:3000 を設定して yarn start
# Android エミュレーターの場合は事前に adb reverse tcp:3000 tcp:3000 を実行する

# 実行はファイル（またはセクションディレクトリ）を直接指定する
maestro test .maestro/flows/03-register/RG-07-invalid-verification-code.yaml
maestro test .maestro/flows/04-password-reset/PW-04-invalid-verification-code.yaml
```

> **`maestro test .maestro --include-tags=mock` は使えない**（ワークスペース指定では `config.yaml` の `excludeTags` が優先され 0 件になる）。ディレクトリ指定は非再帰のため `.maestro/flows` ではなく `.maestro/flows/<セクション>` を指定する（`maestro test .maestro/flows/03-register --include-tags=mock` は動作する）。

> Android エミュレーターは `adb reverse tcp:8081 tcp:8081` により `localhost:8081` で Metro に接続できる（`expo start` から `a` で起動すれば自動設定）。

**テストアカウント（dev）:** `demo@example.com` / `password123`
**チュートリアル用アカウント（dev）:** `yoshihisa.watanabe.info+tutorial@gmail.com` / `password123`（`27-tutorial` のフローとチュートリアル・ヒント動画の撮影専用。プロジェクト・メモ・録音が 0 件の状態が前提のため、各フローが `.maestro/scripts/tutorial-account-reset.js` でそれらを全件削除してから始める。トラック「Sample Beat」1 本だけを持つ。demo アカウントはプロジェクトがあるため初回チュートリアルは出ない）
**BAN 検証用アカウント（dev）:** `e2e-ban@example.com` / `password123`（`25-account-suspension` のフロー専用。`scripts/e2e-ban.sh` が BAN → フロー実行 → 解除を行う。demo アカウントを BAN すると他の全 E2E が巻き添えになるため共用しない。アカウントが無い場合はアプリの新規登録（メール認証コードあり）で作成する）

**前提データ:** `PL-05` / `PE-01` / `PS-03` / `PS-04` は demo アカウントに 1 件以上のプロジェクト、`AP-01` は 1 件以上のトラックが dev 環境に存在することを前提とする。プロジェクト名などの可変データはアサートせず、固定 UI 要素（id）でアサートする。

**フロー作成時のルール:**
- アプリの起動・ログインは共通ヘルパーを使う（起動のみ: `helpers/launch-app.yaml` / ログインまで: `helpers/login.yaml`）
- `tapOn` のターゲットはラベル (`<Text>`) ではなくプレースホルダーテキスト（`<TextInput>` に紐づく）を使う
- `inputText` の入力値は ASCII のみにする（Android の Maestro は非 ASCII 入力をサポートしない。日本語テキストのマッチ（`tapOn` / `assertVisible`）は可能）
- テキスト入力後は `helpers/hide-keyboard.yaml` を `runFlow` してキーボードを閉じてからボタンをタップする（iOS: `pressKey: Enter` / Android: `hideKeyboard` のプラットフォーム分岐。`pressKey: Enter` を直接使わない）
- プラットフォーム固有の操作は `runFlow` の `when: platform: iOS` / `when: platform: Android` で分岐する
- ログイン後などアニメーションを伴う画面遷移には `waitForAnimationToEnd` を挟む
- 画面タイトルがアニメーション分割されている場合（例: `PROJECT LIST`）は部分テキストで `assertVisible` する

---

## 実際のCRUD APIへの移行

### アーキテクチャ概要

```
Mobile (Expo)
  ↓ JWT 認証付き REST API
AWS API Gateway
  ↓
Lambda (Node.js + esbuild)
  ↓             ↓
DynamoDB       S3
(メタデータ)  (音源・画像ファイル)
```

**音源・画像ファイルは S3 Presigned URL 経由でアップロード・取得します。**
Lambda は 6MB のペイロード制限があるため、ファイルを Lambda 経由では送受信しません。

### DynamoDB テーブル設計

全テーブルが複合キー構造 `PK=userId, SK=<resourceId>` を使用します。

| テーブル | SAM リソース名 | SK |
|---------|--------------|-----|
| Tracks | `TracksTable` | `trackId` |
| Memos | `MemosTable` | `memoId` |
| Projects | `ProjectsTable` | `projectId` |
| Records | `RecordsTable` | `recordId` |
| Users | `UsersTable` | `userId` |

上記 5 テーブルは **PITR（ポイントインタイムリカバリ）有効**（TASK-107。直近 35 日の任意時点へ別テーブル名で復元できる）。`VerificationCodesTable`（TTL 付きの使い捨て認証コード）は対象外。PITR の有効化はテーブルの置換を伴わない in-place 更新。

### S3 バケット

| バケット | SAM リソース名 | 用途 |
|--------|--------------|------|
| `TrackAudioBucket` | `TrackAudioBucket` | 音源（`tracks/`）・アートワーク（`artworks/`）・プロフィール画像（`profiles/`） |

バケットは **SSE-S3（AES256）のデフォルト暗号化 + パブリックアクセスブロック（4 項目）有効**（TASK-107）。アクセスは全て Presigned URL 経由のため動作影響はなく、どちらもバケットの置換を伴わない。`records/mixed/` のライフサイクルは未実装（`isMixCacheValid` が S3 の実体を確認しないため、欠損時の再生成経路を先に用意する必要がある。`api/template.yaml` のコメント参照）。

Lambda 側の入力上限（`api/lambda/validation.ts`）: username 100 / email 254（形式チェックあり）/ password 8〜128 / タイトル・名前系（memo title・track title・projectName・trackName）255 / リッチテキスト本文（memo body・project body）100,000 文字。超過は 400 `{ message: '<field> is too long' }`。

### 関連ファイル一覧

**インフラ定義**
- `api/template.yaml` — SAM テンプレート（Lambda関数・DynamoDB・S3・API Gatewayの定義）
- `api/package.json` — Lambda の依存関係（`@aws-sdk/client-dynamodb`, `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`, `jsonwebtoken`, `bcryptjs`）

**Lambda ハンドラー**

*共通ユーティリティ*
- `api/lambda/s3.ts` — S3Client シングルトン
- `api/lambda/db.ts` — DynamoDBDocumentClient シングルトン
- `api/lambda/auth-middleware.ts` — JWT 認証ミドルウェア
- `api/lambda/utils.ts` — 共通ユーティリティ
- `api/lambda/ses.ts` — SES（メール送信）クライアント

*認証*
- `api/lambda/post-auth-login.ts` — ログイン（JWT 発行）
- `api/lambda/post-auth-logout.ts` — ログアウト
- `api/lambda/post-auth-register.ts` — ユーザー登録
- `api/lambda/post-auth-reset-password.ts` — パスワードリセット
- `api/lambda/post-auth-apple.ts` — Apple でサインイン（identityToken を検証して照合・ひも付け・新規作成。TASK-132）
- `api/lambda/apple-refresh-token.ts` — Apple の authorizationCode をリフレッシュトークンに交換して保存（サインインと連携で共用・TASK-132）
- `api/lambda/apple-auth.ts` — Apple の identityToken 検証（JWKS）・client_secret の署名・トークンの交換と失効

*トラック*
- `api/lambda/get-track.ts` — トラック一覧取得（S3 Presigned GET URL を生成）
- `api/lambda/get-track-upload-url.ts` — S3 Presigned PUT URL 発行（音源・画像）
- `api/lambda/post-track.ts` — トラックメタデータ保存
- `api/lambda/put-track.ts` — トラック更新
- `api/lambda/delete-track.ts` — トラック削除（S3 + DynamoDB）

*プロジェクト*
- `api/lambda/get-project.ts` — プロジェクト一覧取得
- `api/lambda/get-project-detail.ts` — プロジェクト詳細取得
- `api/lambda/get-project-records.ts` — プロジェクトに紐づくレコード一覧取得
- `api/lambda/post-project.ts` — プロジェクト作成
- `api/lambda/put-project.ts` — プロジェクト更新
- `api/lambda/delete-project.ts` — プロジェクト削除

*レコード（録音）*
- `api/lambda/get-record.ts` — レコード一覧取得
- `api/lambda/get-record-upload-url.ts` — S3 Presigned PUT URL 発行（録音ファイル）
- `api/lambda/post-record.ts` — レコードメタデータ保存
- `api/lambda/put-record.ts` — レコード更新
- `api/lambda/delete-record.ts` — レコード削除（S3 + DynamoDB）

*メモ*
- `api/lambda/get-memo.ts` — メモ一覧取得
- `api/lambda/post-memo.ts` — メモ作成
- `api/lambda/put-memo.ts` — メモ更新
- `api/lambda/delete-memo.ts` — メモ削除

*プロフィール*
- `api/lambda/get-profile.ts` — プロフィール取得（S3 Presigned GET URL を生成）
- `api/lambda/put-profile.ts` — プロフィール更新（username・thumbnailKey）
- `api/lambda/post-profile-link-apple.ts` — プロフィールからの Apple ID 連携（ログイン中のユーザーに appleSub を保存。TASK-132）
- `api/lambda/delete-profile.ts` — アカウント削除（退会。DynamoDB 全テーブル + S3 の該当ユーザーデータを物理削除）

**フロントエンド（hooks）**

*認証*
- `src/hooks/useGoogleAuth.ts` — Google OAuth 認証（expo-auth-session）
- `src/hooks/useAppleAuth.ts` — Apple でサインイン（expo-apple-authentication・iOS のみ。nonce は expo-crypto で生成。TASK-132）
- `src/hooks/useLinkAppleAccount.ts` — プロフィールからの Apple ID 連携（認証シート → link API・Android は案内のみ。TASK-132）

*トラック*
- `src/hooks/useFetchTrack.ts` — トラック一覧取得（updatedAt 降順ソート）
- `src/hooks/useUploadTrack.ts` — ファイル選択 → ID3解析 → S3アップロード → メタデータ保存
- `src/hooks/useUpdateTrack.ts` — トラック更新
- `src/hooks/useDeleteTrack.ts` — トラック削除

*プロジェクト*
- `src/hooks/useFetchProject.ts` — プロジェクト一覧取得
- `src/hooks/useFetchProjectDetail.ts` — プロジェクト詳細取得
- `src/hooks/useUpdateProject.ts` — プロジェクト更新
- `src/hooks/useDeleteProject.ts` — プロジェクト削除

*レコード（録音）*
- `src/hooks/useFetchRecord.ts` — レコード一覧取得
- `src/hooks/useFetchProjectRecords.ts` — プロジェクトに紐づくレコード一覧取得
- `src/hooks/useUploadRecord.ts` — 録音ファイルを S3 にアップロード → レコードとして保存（`projectId` 指定時はプロジェクトに紐づけ）
- `src/hooks/useUpdateRecord.ts` — レコード更新
- `src/hooks/useDeleteRecord.ts` — レコード削除

*メモ*
- `src/hooks/useFetchMemo.ts` — メモ一覧取得
- `src/hooks/useCreateMemo.ts` — メモ作成
- `src/hooks/useUpdateMemo.ts` — メモ更新
- `src/hooks/useDeleteMemo.ts` — メモ削除

*プロフィール*
- `src/hooks/useFetchProfile.ts` — プロフィール取得
- `src/hooks/useUpdateProfile.ts` — プロフィール画像選択 → S3アップロード → プロフィール更新
- `src/hooks/useDeleteAccount.ts` — アカウント削除（退会）API 呼び出し

*UI / アニメーション*
- `src/hooks/useAnimatedSequence.ts` — 要素のフェードイン・スライドアニメーションを管理
- `src/hooks/useScreenAnimation.ts` — タイトル → リストの連続アニメーションをスクリーンレベルで管理

**ユーティリティ**
- `src/utils/authStorage.ts` — JWT トークン（アクセス/リフレッシュ）を SecureStore で永続化・取得・削除
- `src/utils/formatTime.ts` — ミリ秒を `m:ss` 形式の文字列に変換
- `src/utils/formatDate.ts` — Date を `YYYY.MM.DD` 形式の文字列に変換
- `src/utils/getFileExtension.ts` — ファイルパスから拡張子を取得
- `src/utils/getFileName.ts` — ファイルパスから拡張子なしのファイル名を取得
- `src/utils/readId3Artwork.ts` — ID3v2タグから APIC フレームを抽出してアートワークを data URI で返す（部分読み込みで最適化）
- `src/utils/generateWaveform.ts` — 音声ファイルから波形データ（バー配列）を生成
- `src/utils/pendingProjectSettings.ts` — ProjectSettingsScreen での変更を ProjectEditScreen へ受け渡すモジュールレベルキャッシュ
- `src/utils/pendingWaveformData.ts` — 生成済み波形データをプロジェクト ID をキーにモジュールレベルでキャッシュ
- `src/utils/recordingOptions.ts` — expo-av の高音質録音オプション定数（iOS / Android 対応）
- `src/utils/animations.ts` — バウンスなど汎用アニメーション関数（Animated.Value ベース）
- `src/utils/memoShareText.ts` — QUICK MEMO の本文 HTML を共有用の Markdown 記法テキストへ変換（段落 1 つを 1 行にして歌詞の改行を保つ・下線は太字に寄せる）、共有用のファイル名（`タイトル.txt`）を生成（TASK-128）
- `src/utils/shareMemo.ts` — QUICK MEMO の共有。テキスト共有（`Share.share({ message })`）と .txt ファイル（iOS は共有シート、Android は expo-sharing の共有 / SAF でデバイスに保存）を別操作で提供（TASK-128）
- `src/utils/saveToDeviceDirectory.ts` — Android の「デバイスに保存」（SAF）の保存先フォルダの選択・記憶・ファイル作成。録音（`useShareRecord`）とメモで同じフォルダを共用する
- `src/utils/textShareFlow.ts` — テキスト共有の共通の流れ（「テキストで共有 / .txt ファイル」の選択・Android の「共有 / デバイスに保存」・内容が無いときの案内）。QUICK MEMO（TASK-128）とプロジェクト編集のリリック共有（TASK-129、ヘッダーの共有アイコン・歌詞が空なら共有しない）で使う

### S3 Presigned URL の使い方

アップロード時は `GET /data/track-upload-url?contentType=audio/mpeg` で PUT 用署名付き URL を取得し、直接 S3 にアップロードします：

```typescript
// 1. Presigned PUT URL を取得
const { uploadUrl, key } = await DefaultService.getDataTrackUploadUrl({ contentType: 'audio/mpeg' });

// 2. ファイルを Blob として取得して S3 に PUT（Lambda経由では不可）
const response = await fetch(localUri);
const blob = await response.blob();
await fetch(uploadUrl, { method: 'PUT', body: blob, headers: { 'Content-Type': 'audio/mpeg' } });

// 3. key をメタデータとして保存
await DefaultService.postDataTrack({ requestBody: { title, s3Key: key, extention } });
```

取得時は `get-track.ts` Lambda が `s3Key` から Presigned GET URL を生成して返します。クライアントはその URL を直接 `Audio.Sound.createAsync()` に渡します。

### 新しいリソースを追加する手順

例：**新しいリソース "Playlist"** を追加する場合

1. **`api/template.yaml` を更新**
   - DynamoDB テーブルリソースを追加
   - 必要な Lambda 関数を追加（Handler, Policies, Events）
   - `Globals.Function.Environment.Variables` に新しいテーブル名を追加

2. **Lambda ハンドラーを作成** (`api/lambda/`)
   - CRUD の操作ごとにファイルを作成（get, post, put, delete）

3. **OpenAPI 定義を更新**
   - `api/openapi.yaml` にエンドポイント定義を追加し、API クライアントを再生成
   ```bash
   yarn openapi --input api/openapi.yaml --output src/apiClient
   ```
   - API Gateway 用定義が必要な場合は `src/data/*.ts` を更新し `yarn generate:openapi` で `api/openapi-aws.yaml` を再生成

4. **AWS dev にデプロイ**
   ```bash
   cd api && sam build && sam deploy --stack-name lyrics-dev-api --no-confirm-changeset
   ```
   （検証後、staging / production へは「デプロイフロー」のスキーマ反映手順で昇格させる）

5. **フロントエンドの hook を作成** (`src/hooks/`)
   - `useFetch<Resource>.ts` — `DefaultService.get<Resource>()` を呼ぶ
   - `useCreate<Resource>.ts` / `useUpdate<Resource>.ts` / `useDelete<Resource>.ts`

### シードデータの更新

モックデータを変更して AWS に反映する場合：

```bash
# 1. モックデータを編集
src/data/tracks.ts     # トラック
src/data/memos.ts      # メモ
src/data/projects.ts   # プロジェクト
src/data/users.ts      # ユーザー

# 2. API Gateway 用 OpenAPI 定義 (api/openapi-aws.yaml) を再生成
yarn generate:openapi

# 3. Lambda をビルドして AWS dev にデプロイ
cd api && sam build && sam deploy --stack-name lyrics-dev-api --no-confirm-changeset
```

### 注意事項

- **`src/apiClient/` は自動生成のため手動編集不可**。`api/openapi.yaml` を編集 → `yarn openapi --input api/openapi.yaml --output src/apiClient` で再生成する
- **Email フィールドは読み取り専用**（GSI のパーティションキーのため変更不可）
- **シードデータ（legacySource / legacyArtwork）**: `s3Key` を持たない既存トラックは `legacySource`/`legacyArtwork` フィールドにフォールバックする

---

## スラッシュコマンド一覧

| コマンド | 定義ファイル | 用途 |
|----------|-------------|------|
| `/notion` | `.claude/commands/notion.md` | Notion タスクの追加・更新・PR URL 登録・リリースフラグ・ページ追記 |
| `/task-parallel` | `.claude/commands/task-parallel.md` | 複数タスクを worktree + サブエージェントで並行実装 |
| `/task-done` | `.claude/commands/task-done.md` | 検証済みタスクの完了処理（Notion Done + リリース ON + develop PR） |
| `/commit` | `.claude/commands/commit.md` | コミットメッセージ規約（英語タイトル + 日本語本文）でコミット作成 |
| `/codex-review` | `.claude/commands/codex-review.md` | Codex CLI でコードレビュー実行 + 指摘対応 |
| `/pr-dev` | `.claude/commands/pr-dev.md` | 現在のブランチから dev への PR 作成（実機確認用） |
| `/pr-develop` | `.claude/commands/pr-develop.md` | 現在のブランチから develop への PR 作成 |
| `/pr-master` | `.claude/commands/pr-master.md` | develop から master への PR 作成（リリース用） |
| `/deploy-api-dev` | `.claude/commands/deploy-api-dev.md` | dev ブランチから `lyrics-dev-api`（開発者アカウント）への SAM デプロイ |
| `/deploy-api-stg` | `.claude/commands/deploy-api-stg.md` | develop ブランチから `flexq-stg-api`（運営者アカウント）への SAM デプロイ |
| `/testflight` | `.claude/commands/testflight.md` | EAS Build → TestFlight 配信 |
| `/playstore` | `.claude/commands/playstore.md` | EAS Build → Google Play 内部テスト配信（Android） |
| `/handoff` | `.claude/commands/handoff.md` | Mac Mini ⇄ MacBook Air のセッション・メモリ引き継ぎ（`out` / `in` / `clean`。詳細は `docs/claude-code-session-handoff.md`） |

---

## タスク管理（Notion × GitHub 連携）

### 概要

Claude Code から Notion MCP を経由してタスク管理を行う。GitHub との連携により、ブランチ・PR を Notion タスクと紐付けて管理する。

| 連携 | 内容 |
|------|------|
| Notion MCP | Claude Code から Notion を直接操作（タスク作成・更新） |
| GitHub × Notion | PR URL を Notion タスクに紐付け。Notion に GitHub リンクプレビューを表示 |

### Notion データベース

- **場所**: FlexQ タスク管理 > アプリ タスク一覧
- **URL**: https://www.notion.so/350780496c2f80dfaf79cba5e078123c
- **Web（flexq-web-frontend）のタスクは別 DB「FlexQ タスク管理 > Web タスク一覧」（ID は `WEB-X`・https://www.notion.so/7dc1d4159dd34470a0134049d63bb280）で管理する**。このリポジトリの `/notion` はモバイルの `TASK-X` だけを扱う（2026-10-23 に分離）

| プロパティ | 型 | 内容 |
|-----------|-----|------|
| リリース | チェックボックス | 未リリース分の目印。dev での動作確認 + develop マージ完了で ON、master へのリリース PR マージで OFF に戻す |
| タイトル | テキスト | タスク名 |
| 簡単な詳細 | テキスト | 概要（1行） |
| デバイス | セレクト | Android / iPhone |
| フェーズ | セレクト | Phase 1 / Phase 1.5 / Phase 2 / 未定（**新規起票時は必須**。下記「フェーズ運用」参照） |
| 種別 | セレクト | 機能 / バグ / 運用 / 技術的負債 |
| 優先度 | セレクト | Low / Middle / High |
| ステータス | ステータス | Not started / In progress / Done / Pending |
| GitHub PR | URL | 対応する PR の URL |
| 備考 | テキスト | 補足メモ |

### フェーズ運用

タスクは **1 つの DB のまま「フェーズ」プロパティとビューで分ける**（2026-10-31 決定）。DB を分割しないのは、`/notion` の採番（DB 内の最大 TASK-X）・`/task-done`・`/pr-master` のリリースチェック抽出・ブランチ名の `TASK-X` がすべてこの DB を前提にしていることと、フェーズをまたいで同じコード（Replicate 基盤・S3 Presigned URL・Users テーブルなど）を触るタスクが多いため。**ID は `TASK-X` の単一連番を維持し、フェーズを prefix にしない**。ブランチ・PR・リリースの流れ（feature → dev → develop → master）もフェーズで変えず、未完成の Phase 1.5 / 2 の機能は機能フラグで隠してマージする（長期のフェーズブランチは作らない）。

| フェーズ | 範囲 |
|---------|------|
| Phase 1 | リリース済みの現行アプリ。保守・バグ修正・審査対応・運用スクリプト。2026-10-31 時点の既存 135 件はすべてここ |
| Phase 1.5 | AI サンプル音源の生成（既存プリセットの活用など）。スコープは未確定 |
| Phase 2 | ユーザー同士のメッセージ・ファイル共有・SNS 機能。スコープは未確定。UGC を扱うため App Store 審査ガイドライン 1.2（通報・ブロック・モデレーション・利用規約）への対応タスクも同じフェーズで起票する |
| 未定 | フェーズの判断待ち（例: i18n の TASK-74〜76 をどこに置くか） |

ビュー（「アプリ タスク一覧」のタブ）:

| ビュー | 条件 |
|-------|------|
| （既定のテーブル） | 全件 |
| Phase 1（保守） | フェーズ = Phase 1 かつ ステータス ≠ Done |
| Phase 1.5 / Phase 2 | フェーズで絞ったステータス別ボード |
| リリース待ち | リリース = ON（フェーズ横断。従来のリリース運用はそのまま） |
| 未分類 | フェーズが空 or 未定（起票漏れの検知用。定期的に振り分ける） |

Phase 2 に着手するときは、機能ごと（メッセージ / ファイル共有 / SNS）に親タスクを 1 件立て、Notion のサブアイテム（親タスク / サブタスク の自己リレーション）でぶら下げる。Phase 1 / 1.5 では使わないため、プロパティの追加は Phase 2 の着手時に行う。「Web タスク一覧」にも同じ「フェーズ」プロパティを追加済み（種別は無し）。

### ブランチ命名規則

Notion の ID プロパティ（`TASK-X`）をブランチ名の冒頭に付ける：

```
feature/TASK-X-タスクの概要
```

例：
```bash
git checkout -b feature/TASK-4-fix-default-thumbnail
```

### /notion スラッシュコマンド

Notion タスク管理操作は `/notion` スラッシュコマンドで実行する。
コマンド定義: `.claude/commands/notion.md`

#### タスク追加

```
/notion タスクを追加して
タイトル：〇〇〇
詳細：〇〇〇〇
デバイス：iPhone
フェーズ：Phase 1
種別：バグ
優先度：High
```

自動で実施される内容：
- データベースの最大 TASK-X 番号を確認して次の ID を採番
- Notion にタスクを作成（ステータス: Not started）
- ページ本文に `## 詳細` セクションを挿入

フェーズは必須（省略された場合は確認し、判断がつかなければ「未定」で起票する）。種別は省略時に依頼内容から判断して設定する。

#### フェーズ・種別の更新

```
/notion TASK-X を Phase 2 にして
/notion TASK-X の種別をバグにして
```

#### ステータス更新

```
/notion TASK-X を In progress にして   # 作業開始時
/notion TASK-X を Done にして           # マージ完了時
```

#### リリースフラグ更新

```
/notion TASK-X をリリース済みにして    # dev での動作確認完了時（Done + リリース ON）
```

develop への PR 作成まで含めてまとめて行う場合は `/task-done TASK-X` を使う。

#### PR URL 登録

```
/notion TASK-X に PR URL を登録して
https://github.com/sugiyama-toshiharu/flexq-mobile/pull/XX
```

#### ページ内容の追記・更新

```
/notion TASK-X に〇〇を追記して
/notion TASK-X の〇〇を修正して
```

### 運用フロー

タスクの着手からリリースまでの標準フロー。各ステップはスラッシュコマンドで自動実行できる。

```
① 着手          /task-parallel TASK-X ...  最新 develop から worktree + ブランチ作成、
                                           Notion を In progress に更新、並行実装
② 実装・検証    yarn test:ci + yarn lint → /codex-review → /commit
③ dev PR        feature → dev の PR を作成・マージ（GitHub Actions が dev チャンネルへ配信）
                └ Lambda（api/ 配下）に変更がある場合はマージ後に lyrics-dev-api へ手動 SAM デプロイ
④ 実機確認      iPhone / Android（dev チャンネル）で Test plan の項目を確認
⑤ 完了処理      /task-done TASK-X          Notion を Done + リリース ON、develop への PR 作成
⑥ develop 反映  develop PR をマージ（staging チャンネル = 運営側 stg へ配信）→ worktree を掃除
                └ Lambda 変更がある場合は flexq-stg-api へ手動 SAM デプロイ
⑦ リリース      /testflight（TestFlight 配信）・/playstore（Google Play 内部テスト配信）・/pr-master（production リリース）
```

#### ブランチ作成

Notion でタスクの ID（`TASK-X`）を確認し、**最新の origin/develop** からブランチを切る：

```bash
git checkout develop && git pull
git checkout -b feature/TASK-X-brief-description
```

複数タスクを並行する場合は git worktree を使う（`/task-parallel` が自動化）：

```bash
git worktree add ../flexq-mobile-worktrees/TASK-X -b feature/TASK-X-brief-description origin/develop
# develop へのマージ完了後に掃除
git worktree remove ../flexq-mobile-worktrees/TASK-X
```

#### コミットメッセージ規約

`/commit` が自動整形する。手動で書く場合も同じ形式にする：

- **タイトルは英語**の Conventional Commits 形式（`feat:` / `fix:` / `docs:` など）で 70 文字以内。ブランチに `TASK-X` が含まれる場合は末尾に `(TASK-X)` を付ける
- **本文は日本語**で変更の背景・原因・対応内容を記載する（タイトルのみのコミットは不可）
- 末尾に Claude の `Co-Authored-By` トレーラーを付ける

#### コードレビュー（Codex CLI）

コミット前に `/codex-review` を実行し、妥当な指摘に対応してからコミットする。実体は `codex review --base develop`（要 Codex CLI: `npm install -g @openai/codex` + `codex login`）。今回の diff と無関係な既存問題・誤検知は対応せず、その旨を報告する。

#### dev 検証後の develop 反映

feature ブランチは dev へのマージだけでは develop に取り込まれない。**dev（実機）で動作確認が完了したら、同じ feature ブランチから develop への PR を作成してマージする**（`/task-done` が Notion 更新とあわせて自動化）。develop へのマージで staging チャンネル（運営側 stg）へ配信され、リリース前検証・テスター配布の対象になる。同一ファイルを変更したブランチが複数ある場合は、マージ順を決めて 1 本ずつマージする。

#### リリースフラグ

Notion の「リリース」チェックボックスは「**まだ production に出していない未リリース分**」を示すフラグで、1 リリースサイクルごとに ON → OFF と往復させる。

| タイミング | 操作 | 自動化 |
|-----------|------|-------|
| dev で動作確認がとれ、develop へ反映した時点 | **ON** | `/task-done` |
| develop → master のリリース PR をマージした時点 | **OFF に戻す**（ステータスは Done のまま） | `/pr-master` の「マージ後の後処理」 |

TestFlight / Play 内部テスト配信時に、どのタスクが配信対象かをこのフラグで判別する。マージのみで動作確認が未了の場合は ON にせず OFF のままにする。

master に入ったあとも ON のまま残すと、次のリリース PR でどこまでが新規分か判別できなくなるため、**リリース PR のマージ後は必ず該当タスクのチェックを外す**。対象タスクの抽出方法は `.claude/commands/pr-master.md` を参照。

#### ファイルアップロードの mime タイプ

- `get-track-upload-url.ts`: `audio/mpeg`, `audio/wav`, `image/jpeg`, `image/png` のみ受け付ける
- `get-record-upload-url.ts`: 拡張子 `m4a`, `mp3`, `wav`, `aac` のみ受け付ける
