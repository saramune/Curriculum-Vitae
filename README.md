# 職務経歴書

## 基本情報
|key|value|
|---|-----|
|Name|古屋啓介(Keisuke FURUYA)|
|X(Twitter)|[@saramune](https://twitter.com/saramune)|
|LinkedIn|[https://www.linkedin.com/in/keisuke-furuya-30a853198/](https://www.linkedin.com/in/keisuke-furuya-30a853198/)|

## 今までしてきたこと

- 技術的な側面
  - クラウドインフラ、Kubernetes を扱いつつ開発者の体験をよくするプラットフォームの提供
    - PR ごとに払い出される一時的な検証環境の構築など、開発者がセルフサービスで利用できるプラットフォームを支えつつ、インフラとしても一日複数回リリースを行うアプリケーションの基盤を維持しました
  - 開発チームの中に入り、セキュリティやインフラ運用の体験向上
    - セキュリティの文化をチームに根付かせるのと同時にクラウドインフラのベースラインを強化しました
      - 年複数回のセキュリティ勉強会の実施、足りていないセキュリティ施策の追加（SASTなど）
      - セキュリティリスクを抱えたサービス当初から存在したインフラ負債の解消
  - AIを使った開発ライフサイクルの導入
    - AI-DLC をチームに持ち込み、リードして、開発プロセスを改善しました
      - AI 時代に合わせた試行錯誤の結果、開発プロセスそのものを変更
- 技術以外の側面
  - チームメンバー / 開発チームの困りごとの解消
    - マネージャー経験はないですが、チームリーダーとしてメンバーの業務のブロッカーを排除するように行動しました
- 技術広報
  - 各種カンファレンスでの登壇・自社の技術アピール
  - エンジニアサマーインターンシップの運営を行い学生へのアトラクト
- コミュニティ運営
  - JAWS-UGのオーガナイズ・Community Builderとしての発信
  - 他社のエンジニアさんとコラボしての勉強会開催

技術 x コミュニケーションハブのようなところが強みです。

## やりたいこと

0→1より1→10が好き。最近はいかに周りの人（チームメンバーや関わるひとたち）が気分良く働けるか、またエンドユーザがどうすれば快適にサービスを利用できるか、というところにフォーカスしています。AI の時代になってもそれは変わらず、考え方としては根っからの SRE 気質です。
技術によって解決できるものは技術で解決したいし、必ずしも何かを作ることがよいとも限らない（ものを作ると運用しないといけない）ので技術以外で解決できないか模索します。

## 職務経歴

### 2025/01 - : SaaS企業

セキュリティエンジニアとして開発チームに配属され開発業務、セキュリティ文化の醸成、インフラ周りの改善に従事しています。

#### 担当業務

- 開発業務
- セキュリティ
  - 全社セキュリティ組織からの施策伝達
  - 開発をしながら運用できるセキュリティ向上施策の検討と啓蒙
  - セキュリティ勉強会の実施
- インフラ周りの整備改善
  - インフラ負債の解消
  - AWS のコストコントロール
  - インフラダッシュボードの整備と眺める会の実施
  - インシデントレスポンスの改善と訓練の実施

### 2022/11 - 2025/12: 副業

インフラエンジニアとしてクラウド環境の構築、運用、改善を実施しました。

#### 担当業務

- WebアプリケーションのGAEからCloud Runへの移行とTerraform化
- バッチ処理のGCEからCloud Runへの移行とTerraform化
- Batchを使った画像処理のインフラ基盤構築とCD周りの整備
- BatchとGPUを使った機械学習のインフラ基盤構築
- Cloud SQLのメジャーバージョンアップ検証

### 2022/02 - 2024/12: SaaS企業

インフラエンジニアとしてクラウド環境の構築、運用、監視、改善を実施しました。

#### 担当業務

- チームリーダーとして
  - チーム間の窓口を担当
  - メンバーの困りごと解消
- AWSのコストコントロール
- 開発チームへのSRE活動の啓蒙
- Platform Engineering観点でのSREロードマップの管理
- 検証環境の改善とPR環境の構築
- ElasticSearchからOpensearchへの移行
- helmfile、Argo CDを用いたEKSの管理（クラスタ更新や諸改善）

### 2018/07 - 2022/01: クラウドインテグレーター

インフラエンジニアとしてクラウド環境の構築、およびクラウド環境を用いたシステムの開発を行いました。小規模な案件を多数担当し、内訳は EC2+RDS のWebシステムが大多数ですが、ECS によるアプリケーション開発のコンサルティング、W-A に則った構築支援も実施しました。

#### 担当業務

- 要件定義・インフラ設計・インフラ構築・障害対応

### 2016/01 - 2018/06: 塾検索メディア運営企業

Webアプリケーションエンジニアとして、自社メディアのフロントエンド/サーバーサイド開発に従事しました。

#### 社内Data Management Platform開発担当(2017/04-10)

自社メディアで使用するレコメンドシステムのため、Data Management Platform開発を行いました。レコメンドのデータベースとしてElasticSearchを社内で初めて使用し、その技術調査、設計、APIの開発を担当しました。開発言語はNode.js(Express)で、インフラはすべてAWS上で運用(EC2, Api Gateway, Lambda)しました。

#### 担当業務

- 要件定義・基本設計・詳細設計
- 実装・テスト・リリース・障害対応

#### 自社メディア開発担当(2016/01-2018/06)

Webアプリケーションエンジニアとして、主に要件定義、設計、開発、リリースまで担当しました。開発言語はPHP (CakePHP 2.X)で、開発環境としてはSubversion、Jenkins、Vagrant、MySQLを利用していました。

#### 担当業務

- 要件定義・基本設計・詳細設計
- 実装・テスト・リリース・障害対応
- 開発環境改善（selenium環境高速化）

### 2011/04 - 2015/12: 関西大手SIer

プログラマとして業務系システムの開発、お客様との折衝を行いました。

#### 客先常駐でのプリンタ制御ソフトウェア開発 (2013/10 - 2015/12)

大手プリンタ開発企業様にて常駐で開発、メンバー管理を行っていました。後輩やパートナーさんの取りまとめ、お客様・オフショアとの調整など管理的な役割が多かったです。

#### 担当業務

- メンバーのスケジュール管理
- お客様/オフショアとの折衝

## ハードスキル

### 実務経験あり

- AWS: 10年
- Google Cloud: 3年
- Kubernetes: 3年
- IaC(Terraform): 7年

### その他

- 英語は日常会話レベル

## 登壇・執筆
- 登壇
  - EKS Auto Modeなにそれおいしいの？: https://speakerdeck.com/saramune/eks-auto-modenanisoreoisiino
  - self-hosted runnersでAWSコスト削減？: https://speakerdeck.com/saramune/self-hosted-runnersdeawskosutoxue-jian
  - インフラ観点で見るセキュリティ〜4Cモデルに倣って〜: https://speakerdeck.com/saramune/inhuraguan-dian-dejian-rusekiyuritei-4cmoderunifang-tute
  - ChatworkのSRE部って実は 半分くらいPlatform Engineering部かもしれない: https://speakerdeck.com/saramune/chatworknosrebu-tuteshi-ha-ban-fen-kuraiplatform-engineeringbu-kamosirenai
  - なんでもかんでもコンテナ化すればいいってもんでもないけどなんでもかんでもコンテナ化したらスッキリしました: https://speakerdeck.com/saramune/nandemokandemokontenahua-surebaiitutemondemonaikedo-nandemokandemokontenahua-sitarasutukirisimasita
  - ACKを活用して使い捨てAWS検証環境を構築している話: https://speakerdeck.com/saramune/ackwohuo-yong-site-shi-ishe-teawsjian-zheng-huan-jing-wogou-zhu-siteiruhua
  - KubernetesとTerraformのセキュリティ/ガバナンス向上委員会 with OPA: https://speakerdeck.com/saramune/gabanansuxiang-shang-wei-yuan-hui-with-opa
  - 夏のAWS Kubernetes祭り！: https://pages.awscloud.com/JAPAN-event-OE-EIB22-WWSO-Compute-Container-20220804-reg-event.html?trk=aws_event_page
  - しくじり先生 on AWS: https://www.youtube.com/watch?v=IQvduOpgF5E
- ブログ
  - https://dev.to/saramune
  - Google Cloud Batchを使ってバッチの処理待ち時間を1/30以下にしたので紹介させて欲しい: https://tech.delm0.jp/entry/2023/04/11/110000
  - Amazon EventBridgeを使ってChatworkにメッセージを送ってみた: https://creators-note.chatwork.com/entry/2022/09/20/111123

## 資格

- AWS認定
  - AWS Certified DevOps Engineer - Professional
  - AWS Certified Security - Specialty

## 所属

- AWS Community Builder: container (2023 ~)
- JAWS-UG SRE支部運営 (2022 ~)
- Japan Datadog User Group運営 (2026 ~)
