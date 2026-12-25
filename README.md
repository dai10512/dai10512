# 小山内 大輔（Daisuke Osanai）

沖縄在住のソフトウェアエンジニアです。React / Next.js のフロントエンド、Python / FastAPI の API、生成 AI を使った機能、AWS の構築に携わっています。モバイルは Flutter の実務経験が約5年（2021年12月〜）あります。前職は地方自治体の職員です。

個人開発では、自分が欲しいものを作っています。実装には Claude Code を使い、設計の判断と最終確認は自分で行っています。

## 個人開発

### API・クラウド・生成 AI

- **allergy-log**（[使う](https://d27om6tbb5akgl.cloudfront.net/app)・[コード](https://github.com/dai10512/allergy-log)）：アレルギーの症状と、その時の天気・PM2.5・花粉を並べて記録するアプリ。自作の MCP サーバーで、Claude との会話から記録と振り返りができる。技術：Python、PostgreSQL、MCP、AWS（ECS Fargate・RDS・Cognito・CloudFront）、Terraform
- **[メモ検索・要約 API](https://github.com/dai10512/hono-my-app)**：意味の近いメモを探すベクトル検索と、AI が検索や要約の道具を選んで答えるチャットの学習用プロジェクト。技術：TypeScript、Hono、Supabase、Gemini、Cloudflare Workers
- **フリロ**（試作・コードは非公開）：センサーの測定値を場所と時刻つきで記録し、管理画面で変化を見る業務システム。技術：Flutter、FastAPI、PostgreSQL、React、AWS CDK
- **[Hunyuan3D-2 の Mac 移植版](https://github.com/dai10512/hunyuan3d-2-mac)**（非公式）：画像から 3D モデルを作る AI を、NVIDIA の GPU がない Apple シリコンの Mac で動くように修正。技術：Python、PyTorch（MPS）

### Web・3D

- **わんわんパーク**（[遊ぶ](https://wanwan-park.amplify.app/)・[コード](https://github.com/dai10512/wanwan-park)）：自分の犬と公園で遊ぶ、子ども向けの 3D ブラウザゲーム。main にマージするとテストのあとに自動で公開。技術：JavaScript、Three.js、GitHub Actions、AWS Amplify Hosting
- **クリニック診察シミュレーション**（[遊ぶ](https://k555owzp0m--clinic-simulation2.amplify.app/)・[コード](https://github.com/dai10512/clinic-simulation2)）：医師・看護師・医療事務の役割を選び、診察・予診・受付や会計などの場面を 3D のクリニックで体験する。main にマージするとテストのあとに自動で公開。症例と人物はすべて架空。技術：React、TypeScript、React Three Fiber、zustand、zod、GitHub Actions、AWS Amplify Hosting
- **[3d-toys](https://github.com/dai10512/3d-toys)**：おもちゃの 3D モデルを Python のコードで組み立て、3D プリンター用とゲーム用のデータを同じコードから出力。技術：Python、trimesh、NumPy
- **[合同会社Murikaboshi のホームページ](https://murikaboshi.com/)**：代表を務める会社のサイト。3D の景色を見ながら仕事の内容を読める（コードは非公開）。技術：Next.js、React、TypeScript、Three.js

### Mac のメニューバーアプリ

NetKeeper と WakeKeeper は2つで使うと、カバンや車の中に入れた Mac を、家・出先・CarPlay 中の車のどこでも「ネットにつながって、起きている」状態に保てる。iPhone から Claude（Duet）や Claude Code の Remote Control で話しかけ、その Mac に作業させている。インストール手順は各リポジトリの README にある。

- **[NetKeeper](https://github.com/dai10512/net-keeper)**：iPhone のテザリングが切れたら自動でつなぎ直し、家の Wi-Fi が見えたら戻すアプリ。外出先や車の中でも開発を続けるために作成。技術：Swift、SwiftUI、CoreWLAN、Network
- **[WakeKeeper](https://github.com/dai10512/wake-keeper)**：フタを閉じても Mac を眠らせないアプリ。熱が高いときや電池が減ったときは自動で止まる。技術：Swift、SwiftUI、IOKit
- **[Mic Priority](https://github.com/dai10512/mic-priority)**：決めた優先順位で既定のマイクを自動で切り替え、マイクごとの入力感度も元に戻すアプリ。技術：Swift、SwiftUI、Core Audio

## 資格

- [Meta Back-End Developer Certificate（Coursera）](https://coursera.org/share/11492afa48c800dabf531159d0f085d2)

[exited with code 0]
