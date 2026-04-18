# IaCハンズオン README
## 概要

本リポジトリは、「Software Design 2026年05月号の第1特集ITインフラ集中講座」  
**第3章クラウドコンピューティングとIaC**のハンズオン手順をまとめたものです。
  
Terraformを用いて、最小構成のAWS環境を構築し、構築したEC2へのアクセスまでを体験します。  

**作成されたリソースは課金対象となる場合があります。作業後は不要なリソースを必ず削除してください。**

## 構成

- Region: オレゴン（us-west-2）
- VPC（10.0.0.0/16）
- Public Subnet（10.0.1.0/24）
- Internet Gateway
- Route Table（0.0.0.0/0 → IGW）
- Security Group（Session Manager用、ポート22は不要）
- EC2（t3.micro）+ IAM インスタンスプロファイル（Session Manager用）

<img src="./img/diagram.png" width="50%">

### 構成における注意事項
- リージョンは、オレゴン（us-west-2）を前提としています。
- 本サンプルではVPC（10.0.0.0/16）およびPublic Subnet（10.0.1.0/24）を作成します。   
  同一アカウント内で同じCIDRを使用している場合、作成に失敗する可能性があります。  

## 前提条件

本ハンズオンを実施するには、以下の環境が必要です。

- AWSアカウント
- AWS CloudShellを利用できるブラウザ環境
- 本ハンズオン用のIAM権限（後述の「IAMの準備」を参照）

## IAMの準備

本ハンズオンでは、以下のIAMポリシーを付与したユーザーが必要です。

- AmazonEC2FullAccess
- AWSCloudShellFullAccess
- IAMFullAccess
- AmazonSSMFullAccess

### ハンズオン用ユーザーを作成を行う場合

1. IAMコンソール →「ユーザー」→「ユーザーを作成」
2. ユーザ名に`terraform-hands-on` などの名前を入力
3. 「許可を追加」で次のポリシーをアタッチ

- AmazonEC2FullAccess
- AWSCloudShellFullAccess
- IAMFullAccess
- AmazonSSMFullAccess

<img src="./img/iam.png" width="50%">  

「ユーザーは次回のサインイン時に新しいパスワードを作成する必要があります」にチェックをつけて作成される場合は、「IAMUserChangePassword」も自動でアタッチされます。  
  
ユーザ作成後に、作成したユーザーでAWSマネジメントコンソールにログインしなおし、CloudShellを起動します。

**本ハンズオンでは、説明を簡略化するため広い権限を付与しています。  
実際の運用では、最小権限のポリシーを使用してください。**

**参考：** IAMの詳細は [AWS IAM のドキュメント](https://docs.aws.amazon.com/iam/) を参照してください。

## CloudShellの起動

1. AWSマネジメントコンソールにログイン
2. AWSコンソール右上のリージョンメニューから「オレゴン（us-west-2）」に変更
3. 画面上部のツールバーにある **CloudShell** アイコン（`>_`マーク）をクリック
4. 初回起動時は環境準備に1分程度かかります
5. シェルプロンプトが表示されたら準備完了です

<img src="./img/region_cs.png" width="50%">  

コマンド入力確認した例：
~~~bash
~ $ uname -n
ip-XXX-XXX-XXX-XXX.us-west-2.compute.internal
~~~

## Terraformのインストール

CloudShellにはTerraformがプリインストールされていないため、手動でインストールします。

`~/.local/bin` はホームディレクトリ配下のため永続化されます。  
一度インストールすれば、CloudShellのセッションが切れても再インストール不要です。


### インストール用ディレクトリ作成
~~~bash
mkdir -p ~/.local/bin
~~~

### ダウンロード（https://developer.hashicorp.com/terraform/downloads で最新版を確認）
~~~bash
wget https://releases.hashicorp.com/terraform/1.14.6/terraform_1.14.6_linux_amd64.zip
~~~

### 解凍して配置
~~~bash
unzip terraform_*.zip
mv terraform ~/.local/bin/
rm terraform_*.zip
~~~

### PATHを追加
~~~bash
echo 'export PATH="$PATH:$HOME/.local/bin"' >> ~/.bashrc
source ~/.bashrc
~~~

### バージョン確認
~~~bash
terraform -v
~~~

バージョン確認結果出力例：
~~~
~ $ terraform -v
Terraform v1.14.6
on linux_amd64
~~~

## AWS認証の確認

CloudShellでは、ログインしているIAMユーザーの認証情報が自動的に利用されます。  
以下のコマンドで現在の認証情報を確認します。

~~~bash
aws sts get-caller-identity
~~~

出力例：
~~~bash
~ $ aws sts get-caller-identity
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-username"
}
~~~

このようにIAMユーザーのARNが表示されれば認証は正常です。

エラーが表示される場合

問題が解決しない場合は、以下を確認してください。
- AWSマネジメントコンソールにログインしているか
- CloudShellを再起動または削除して環境を再作成
- IAMユーザーに適切な権限が付与されているか

## Terraform作業ディレクトリの準備

作業用ディレクトリをホームディレクトリ配下に作成し、移動します。

~~~bash
mkdir -p ~/terraform-demo
cd ~/terraform-demo
~~~

## Terraformコード（main.tf）

本ハンズオンで使用するTerraformコードはGitHub（本リポジトリ）に用意されています。

以下のコマンドで `main.tf` をダウンロードします。

~~~bash
curl -O https://raw.githubusercontent.com/rotekxyz/sd-itinfra-terraform-hands-on/refs/heads/main/main.tf
~~~

ファイルがダウンロードできたことを確認します。

~~~bash
cat main.tf
~~~

出力例：
~~~bash
~ $ cat main.tf
# ------------------------------------------------------------
# Terraform / AWS Provider
# ------------------------------------------------------------
# 利用するAWS providerのバージョンを定義
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# ... 中略 (omitted) ...

# ------------------------------------------------------------
# Output
# ------------------------------------------------------------

# 作成されたEC2インスタンスID
# Session Manager接続時の確認に利用
output "instance_id" {
  value = aws_instance.instance.id
}
~~~

`main.tf`の中身が表示されれば、Terraformコードの準備は完了です。

## AWSが自動生成するデフォルトリソースについて

今回のVPCを作成すると、AWSは以下のデフォルトリソースを自動生成します。

- デフォルトルートテーブル
- デフォルトセキュリティグループ
- デフォルトネットワークACL

これらはTerraformで定義していなくても存在します。  
そのため、AWSコンソールでは本節で作成したリソース以外にも表示される場合があります。

たとえばルートテーブルが2つ表示されても、Terraformが管理しているのは本ハンズオンで定義したリソースのみです。

## IaC（Terraform）の基本操作

### 初期化（プロバイダープラグインのダウンロード）
~~~bash
terraform init
~~~

**terraform init** の出力例（問題ない場合）: `Terraform has been successfully initialized!`が表示される

### フォーマット確認
~~~bash
terraform fmt
~~~

**terraform fmt** の出力例（問題ない場合）: 変更がない場合は何も表示されない。  
フォーマットした場合はファイル名（例: `main.tf`）が表示される。

### 構文検証
~~~bash
terraform validate
~~~

**terraform validate** の出力例（問題ない場合）:`Success! The configuration is valid.` が表示される

### 現環境と定義の差分確認
~~~bash
terraform plan
~~~

`terraform plan`を適用すると、構成差分が表示されます。  
今回だと`Create`=新規に作成する構成が差分として表示されます。  

~~~bash
terraform-demo $ terraform plan
data.aws_ami.al2023: Reading...
data.aws_ami.al2023: Read complete after 0s [id=ami-XXXXXXXXXXXXXXXXX]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the
following symbols:
  + create

Terraform will perform the following actions:

  # aws_iam_instance_profile.ssm will be created
  + resource "aws_iam_instance_profile" "ssm" {
      + arn         = (known after apply)
      + create_date = (known after apply)
      + id          = (known after apply)
      + name        = "tf-demo-ssm-profile"
      + name_prefix = (known after apply)
      + path        = "/"
      + role        = "tf-demo-ssm-role"
      + tags_all    = (known after apply)
      + unique_id   = (known after apply)
    }
    〜　略　〜
~~~

ここで重要なのは、GUI操作ではなく「コード定義との差分」で構成を管理している点です。  
計画内容を確認したら、`terraform apply` で適用します。

### 計画を確認してから適用
~~~bash
terraform apply
~~~

`terraform apply` 実行時、以下の確認プロンプトが表示されます。`yes` を入力して適用します。

~~~
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: 
~~~

`yes` を入力すると適用が開始されます。数分後、以下のような出力が表示されます。

~~~
Apply complete! Resources: 11 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-0123456789abcdef0"
~~~

Outputs:に表示される`instance_id` は Session Manager で接続する際に使います。

## Session Manager で接続確認

ブラウザからSession Managerを使ってEC2に接続します。

1.	EC2コンソールを開く（リージョンが オレゴン / us-west-2 であることを確認）
2.	左メニューのインスタンスを開く
3.	Terraformで作成されたインスタンス（instance_id に対応するもの）を選択
4.	接続をクリック
5.	Session Managerタブを選択し、接続をクリック
6.	ブラウザ内にターミナルが表示されます

<img src="./img/ec2.png" width="50%">  

接続できたらターミナルで`exit`コマンドで接続を終了します。

~~~bash
exit
~~~

（「終了」またはブラウザタブを閉じてもセッションを終了できる）

## Terraformのstateについて

Terraformは`terraform.tfstate`というファイルに、作成したリソースの状態（state）を保存します。

このファイルには、Terraformが管理しているリソースの情報が記録されています。
たとえば次のような情報です。

- VPC ID
- EC2インスタンスID
- Security Group設定
- IAMロール・インスタンスプロファイル

Terraformはこのstateを参照することで、現在の状態とコードの定義を比較し、差分を表示します。
本ハンズオンではローカルバックエンドを使用しているため、`terraform.tfstate`はCloudShellの作業ディレクトリに保存されます。

~~~bash
terraform-demo $ ls -l terraform.tfstate 
-rw-r--r--. 1 cloudshell-user cloudshell-user 19763 Jan  1 00:00 terraform.tfstate
~~~

⚠️ 注意 ⚠️
-	`terraform.tfstate`は削除しないでください。Terraformが管理しているリソースの状態が分からなくなります。
-	`terraform.tfstate`はGitなどのバージョン管理には含めないでください。

実務では通常、S3などのリモートバックエンドを利用してstateを共有・保護します。

## destroyの実施

Terraformでは、`terraform apply`で作成したリソースを
`terraform destroy`でまとめて破棄できます。

CloudShellを起動し以下を実行します。

~~~bash
terraform destroy
~~~

`terraform destroy`を実行すると、以下の確認プロンプトが表示されます。

~~~
Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: 
~~~

`yes`を入力すると削除が実行されます。

削除が完了すると以下のメッセージが表示されます。

~~~
Destroy complete! Resources: 11 destroyed.
~~~

Terraformでは、stateファイルを基準に作成されたリソースを管理しています。
そのため `terraform destroy` を実行すると、stateに記録されたリソースがまとめて削除されます。
同じ定義に対して再び `terraform apply` を実行すれば、環境を再作成することも可能です。

**重要：**
- CloudShellを閉じる前に必ず `destroy` を実行してください
-	リソースが残っているとEC2などの利用料金が発生し続けます

## まとめ
ここまで、Terraformを使ってインフラをコードで扱う基本的な流れを体験しました。
その流れを整理すると、次のようになります。

- 差分で構成を確認する  
- 定義を適用して環境を作成する  
- 必要であれば削除し、再作成できる

この一連の流れが、Terraformによるインフラ管理の基本的な流れです。
まずは小さな構成を自分で定義してみること。それが、インフラ設計を自分でコントロールする第一歩になります。

## 参考（公式ドキュメント）

- Terraform Documentation
https://developer.hashicorp.com/terraform/docs
- AWS CloudShell User Guide
https://docs.aws.amazon.com/cloudshell/
- AWS Systems Manager Session Manager
https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html

---

## ライセンス

本リポジトリのコードはMIT Licenseのもとで公開しています。  
詳細は [LICENSE](LICENSE) を参照してください。