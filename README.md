# 小山内 大輔（Daisuke Osanai）

沖縄在住のソフトウェアエンジニアです。React / Next.js のフロントエンド、Python / FastAPI の API、生成 AI を使った機能、AWS の構築に携わっています。モバイルは Flutter の実務経験が約5年（2021年12月〜）あります。前職は地方自治体の職員です。

これからは、フロントエンドでの 3D の描画に力を入れていきます。3D の空間で学ぶ・体験する Web を作りたいと考えています。

個人開発では、自分が欲しいものを作っています。実装には Claude Code を使い、設計の判断と最終確認は自分で行っています。

## 代表作

<table>
<tr>
<td width="50%"><a href="https://github.com/dai10512/allergy-log"><img src="https://raw.githubusercontent.com/dai10512/allergy-log/main/docs/architecture.png" alt="allergy-log の AWS 構成図。CloudFront から内部 ALB を通って Fargate の FastAPI に届き、RDS の PostgreSQL に記録する。ログインは Cognito、AI の答えは Bedrock"></a></td>
<td valign="top">

### allergy-log

**症状を話すだけで、その時の天気と一緒に残る記録アプリ**

- 自作の MCP サーバーで、Claude との会話から記録と振り返りができる
- 天気・PM2.5・花粉を自動でひも付け
- インフラは Terraform で管理し、GitHub Actions で公開

技術：Python、FastAPI、PostgreSQL、MCP、AWS（ECS Fargate・RDS・Cognito・CloudFront・Bedrock）、Terraform

[使う](https://d27om6tbb5akgl.cloudfront.net/app)・[コードと説明](https://github.com/dai10512/allergy-log)

</td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/dai10512/net-keeper"><img src="https://raw.githubusercontent.com/dai10512/net-keeper/main/docs/manga.png" alt="4コマの漫画。Mac をつけたままカバンに入れ、歩きながらや車の中から iPhone の Claude Duet に声で頼むと、カバンの中の Mac で Claude Code が作業を進める"></a></td>
<td valign="top">

### NetKeeper ＋ WakeKeeper

**カバンの Mac に、声で仕事を頼めるようにする2つの Mac アプリ**

「移動中に Mac が眠る・ネットが切れて、AI の作業が止まる」という自分の困りごとを解決するために作成。

- NetKeeper：iPhone のテザリングが切れたら、自動でつなぎ直す
- WakeKeeper：フタを閉じても眠らせない。熱や電池が危ないときは自動で止まる

技術：Swift、SwiftUI、CoreWLAN、Network、IOKit

[NetKeeper](https://github.com/dai10512/net-keeper)・[WakeKeeper](https://github.com/dai10512/wake-keeper)

</td>
</tr>
<tr>
<td width="50%"><a href="https://clinic-simulation2.amplify.app/"><img src="https://raw.githubusercontent.com/dai10512/clinic-simulation2/main/docs/screenshots/doctor.png" alt="診察室の 3D 画面。医師の肩ごしに患者さんが見え、左に質問の選択肢が並ぶ"></a></td>
<td valign="top">

### クリニック診察シミュレーション

**医師・看護師・医療事務の仕事を、ブラウザの 3D で体験する**

- 役割を選び、診察・予診・受付や会計などの場面を進める
- インストールもログインも不要。スマホでも動く
- 症例と人物はすべて架空

技術：React、TypeScript、React Three Fiber、zustand、zod、GitHub Actions、AWS Amplify Hosting

[遊ぶ](https://clinic-simulation2.amplify.app/)・[コードと説明](https://github.com/dai10512/clinic-simulation2)

</td>
</tr>
<tr>
<td width="50%"><a href="https://murikaboshi.com/"><img src="https://raw.githubusercontent.com/dai10512/dai10512/main/murikaboshi.png" alt="合同会社Murikaboshi のトップ画面。山と海に囲まれた 3D の集落を見渡し、手前に会社名が重なる"></a></td>
<td valign="top">

### 合同会社Murikaboshi のホームページ

**3D の集落をめぐりながら、仕事の内容を読める会社のサイト**

- 代表を務める会社のサイト。夜の集落の上を飛び、朝になると町の建物から実績を見られる
- 地形・建物・海は Three.js のコードで組み立てている
- Blender で作った 3D の取り入れにも取り組み中

技術：Next.js、React、TypeScript、Three.js

[見る](https://murikaboshi.com/)（コードは非公開）

</td>
</tr>
</table>

## そのほかの個人開発

### API・クラウド・生成 AI

- **[メモ検索・要約 API](https://github.com/dai10512/hono-my-app)**：意味の近いメモを探すベクトル検索と、AI が検索や要約の道具を選んで答えるチャットの学習用プロジェクト。技術：TypeScript、Hono、Supabase、Gemini、Cloudflare Workers
- **フリロ**（試作・コードは非公開）：センサーの測定値を場所と時刻つきで記録し、管理画面で変化を見る業務システム。技術：Flutter、FastAPI、PostgreSQL、React、AWS CDK
- **[Hunyuan3D-2 の Mac 移植版](https://github.com/dai10512/hunyuan3d-2-mac)**（非公式）：画像から 3D モデルを作る AI を、NVIDIA の GPU がない Apple シリコンの Mac で動くように修正。技術：Python、PyTorch（MPS）

### Web・3D

- **わんわんパーク**（[遊ぶ](https://wanwan-park.amplify.app/)・[コード](https://github.com/dai10512/wanwan-park)）：自分の犬と公園で遊ぶ、子ども向けの 3D ブラウザゲーム。main にマージするとテストのあとに自動で公開。技術：JavaScript、Three.js、GitHub Actions、AWS Amplify Hosting
- **[3d-toys](https://github.com/dai10512/3d-toys)**：おもちゃの 3D モデルを Python のコードで組み立て、3D プリンター用とゲーム用のデータを同じコードから出力。技術：Python、trimesh、NumPy

### Mac のアプリ

- **[Mic Priority](https://github.com/dai10512/mic-priority)**：決めた優先順位で既定のマイクを自動で切り替え、マイクごとの入力感度も元に戻すアプリ。技術：Swift、SwiftUI、Core Audio

## 資格

- [Meta Back-End Developer Certificate（Coursera、全9コース修了）](https://coursera.org/share/11492afa48c800dabf531159d0f085d2)：Django・Python・MySQL での Web API 開発を学習
