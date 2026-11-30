---
title: VSCode拡張機能の公開をPATからOIDC（Trusted Publishing）に移行する
tags:
  - VSCode-Extension
  - GitHubActions
  - OIDC
  - OpenVSX
private: false
updated_at: '2026-11-30T21:35:49+09:00'
id: 34a34503e5a28eff6b50
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

:::note warn
この記事は2026年11月時点の情報です。
PAT廃止スケジュールやCLIの対応状況は今後変わる可能性があります。
:::

# はじめに

VSCode拡張機能の公開には、Personal Access Token(PAT)をGitHub Secretsに登録する方法がよく使われています。ただ、この方法では長期間有効なPATを保存し続ける必要があり、Visual Studio Marketplaceで使うAzure DevOpsのグローバルPATは2027年1月27日に無効化されると案内されています(詳細は[こちら](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/))。

Trusted Publishingに移行すると、GitHub SecretsにPATを置かずに公開できます。この記事では、Visual Studio MarketplaceとOpen VSXでの公開をTrusted Publishingに移行する手順をまとめます。

:::note info
実行環境はNode.js 22以降を想定し、CLIは`@vscode/vsce`と`ovsx`の最新安定版を使います。
:::

# PATとTrusted Publishingの違い

ざっくりまとめると、次のとおりです。

| 項目 | PAT | Trusted Publishing |
| --- | --- | --- |
| 仕組み | 長期間有効な鍵をGitHub Secretsに保存しておく | GitHub ActionsのOIDCトークンを短期間有効な公開用トークンにその都度交換する |
| 有効期限 | Azure DevOpsのPATは最大1年、Open VSXのトークンは削除まで有効 | 数分から15分程度 |
| 公開元の制限 | 任意の環境から公開できる | 登録したリポジトリとワークフローに限定される |
| 管理 | 手動で発行・更新する | 不要 |

GitHub Actionsでは、ジョブに`permissions: id-token: write`を設定するとOIDCトークンを取得できます。Trusted Publishingでは、このOIDCトークンを使って次のような流れで拡張機能を公開します。

```mermaid
sequenceDiagram
    participant Job as GitHub Actionsのジョブ
    participant IdP as GitHub OIDCプロバイダー
    participant Reg as レジストリ

    Job->>IdP: OIDCトークンを要求
    IdP-->>Job: 短期のOIDCトークンを発行
    Job->>Reg: OIDCトークンで公開用トークンを要求
    Reg->>Reg: リポジトリとワークフローを検証
    Reg-->>Job: 短期の公開用トークンを発行
    Job->>Reg: 拡張機能を公開
```

:::note info
Trusted Publishingの登録ではブランチやタグを指定できません。公開元をさらに制限したい場合は、GitHub Environmentsの保護ルールやワークフローのトリガーで制御してください。
:::

# Visual Studio Marketplace側の設定

## Trusted Publishingポリシーを作成する

まずはVisual Studio Marketplaceで、対象のPublisherのTrusted Publishingポリシーを作成します。

[Visual Studio Marketplaceの管理画面](https://marketplace.visualstudio.com/manage)を開き、対象のPublisherを選択します。`Trusted Publishing`タブを開いて、`Create`をクリックします。

![Visual Studio MarketplaceのTrusted Publishingタブ](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4148597/f98265a2-1c97-487a-8b73-5e1d587d0bd9.png)

入力する項目は以下です。

| 項目 | 設定値 |
| --- | --- |
| Policy name | `Release workflow`などの識別しやすい名前 |
| Provider | `GitHub Actions` |
| Repository owner | GitHubのユーザー名またはOrganization名 |
| Repository | リポジトリ名 |
| Workflow | `release.yml`など、`.github/workflows`にあるワークフローのファイル名 |
| Environment | GitHub Environmentsを使う場合のみ入力。使わない場合は空欄 |

![Trusted Publishingポリシーの入力フォーム](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4148597/fb6cfe7d-10c9-4e22-bd4a-c58a6b8efca7.png)

入力したら、`Create`をクリックしてポリシーを保存します([詳しい手順はこちら](https://code.visualstudio.com/api/working-with-extensions/publishing-extension))。

:::note info
privateリポジトリの場合は、ポリシーを作成してから48時間以内にワークフローを実行する必要があります。最初のトークン交換に成功すると、ポリシーが永続的に有効になります(詳細は[こちら](https://learn.microsoft.com/azure/devops/extend/publish/overview?view=azure-devops#publish-with-oidc-trusted-publishing))。
:::

## ワークフローを変更する

まず、ジョブの`permissions`に`id-token: write`を追加して、OIDCトークンの取得を有効にします。公開コマンドでは、`--pat`の代わりに`--oidc`を指定します。`VSCE_PAT`は不要になるので、GitHub Secretsから削除し、ワークフロー内の`--pat`指定も削除できます。

```diff
 jobs:
   release:
     runs-on: ubuntu-latest
     permissions:
       contents: read
+      id-token: write
     steps:
       ...
       - name: Publish to Visual Studio Marketplace
-        run: npx vsce publish --packagePath *.vsix --pat ${{ secrets.VSCE_PAT }}
+        run: npx @vscode/vsce publish --packagePath *.vsix --oidc
```

既存のワークフローでGitHub Releaseの作成などに`contents: write`を使っている場合は、その権限を残したまま`id-token: write`だけ追加してください。

ポリシーにEnvironmentを登録した場合は、公開用ジョブにも同じ`environment`を設定してください。

# Open VSX側の設定

Open VSXでは、Trusted Publisherを拡張機能ごとに登録します。登録には次の条件を満たす必要があります。

- 対象namespaceのownerになっている
- Publisher Agreementに同意している
- 対象の拡張機能に、状態が`active`のバージョンが1つ以上ある

そのため、初めて公開する拡張機能では、最初のバージョンをPATで公開してからTrusted Publisherを登録する必要があります。

なお、`package.json`の`publisher`は、Open VSXのnamespaceと大文字小文字まで一致させてください。

## namespaceのownerになる

ここで注意したいのが、namespaceのownerです。Open VSXではnamespaceを作成しただけではownerになりません。最初はcontributorとして登録されるため、このままではTrusted Publisherを登録できません。

ownerになるには、[EclipseFdn/open-vsx.org](https://github.com/EclipseFdn/open-vsx.org)でnamespaceの所有権を申請します。

申請は[Claim namespace ownershipのIssueテンプレート](https://github.com/EclipseFdn/open-vsx.org/issues/new?template=claim-namespace-ownership.yml)から行います。申請するnamespaceを入力して所有権を証明する方法を選択し、`Claim evidence`に必要な情報を入力してIssueを作成します。承認されると、namespaceがverifiedになります。

現在のテンプレートでは、申請に使うGitHubアカウントに12か月以上の公開活動履歴があることも確認項目に含まれています。

## Trusted Publisherを登録する

ownerになったら、Trusted Publisherを登録します。

[Open VSXのTrusted Publishers設定画面](https://open-vsx.org/user-settings/trusted-publishers)を開き、対象のnamespaceを選択します。`Add a trusted publisher`をクリックし、`GitHub`を選択します。

![Open VSXのTrusted Publishers設定画面](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4148597/abe14d89-df71-4701-aa14-93b332cf477d.png)

入力する項目は以下です。

| 項目 | 設定値 |
| --- | --- |
| Publisher | `GitHub` |
| Extension | 対象の拡張機能名 |
| Organization or User name | GitHubのユーザー名またはOrganization名 |
| Repository name | リポジトリ名 |
| Workflow filename | `release.yml`など、`.github/workflows`にあるワークフローのファイル名 |
| Environment name | GitHub Environmentsを使う場合のみ入力。使わない場合は空欄 |

![Open VSXのTrusted Publisher登録ダイアログ](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4148597/fb408fb0-a7c6-4adb-8a01-32d71013193d.png)

入力したら、`Register`をクリックして登録します。

:::note info
privateリポジトリの場合は、登録時に一度だけ表示されるregistration codeをGitHub Secretsに保存し、最初の公開では環境変数`OVSX_REGISTRATION_CODE`に設定します。有効期限は7日間で、登録完了後は削除できます(詳細は[こちら](https://github.com/eclipse-openvsx/openvsx/wiki/Trusted-Publishing#private-repositories))。
:::

## ワークフローを変更する

`ovsx publish`に`--trusted-publishing`を指定します。Visual Studio Marketplaceと同じジョブで公開する場合は、すでに追加した`id-token: write`をそのまま使えます。別のジョブの場合は、そのジョブにも`id-token: write`を設定してください。

```diff
       - name: Publish to Open VSX Registry
-        run: npx ovsx publish *.vsix --pat ${{ secrets.OVSX_PAT }}
+        run: npx ovsx publish *.vsix --trusted-publishing
```

注意点として、`ovsx`では`--pat`または環境変数`OVSX_PAT`が渡されていると、Trusted PublishingよりもPATが優先されます。移行するときは、ワークフローから`--pat`の指定と`OVSX_PAT`の受け渡しを削除し、不要になったGitHub Secretsも削除してください。

`--trusted-publishing`を省略しても、OIDCトークンを取得でき、かつPATが渡されていなければ、自動的にTrusted Publishingが使われます。ただし、フラグを付けておくと、OIDCトークンを取得できない場合にコマンドを確実に失敗させられます([詳しくはこちら](https://github.com/eclipse-openvsx/openvsx/wiki/Trusted-Publishing))。

# まとめ

PATでの公開をやめてTrusted Publishingに移行すると、`VSCE_PAT`と`OVSX_PAT`をGitHub Secretsから削除できます。PATの期限切れでリリースが止まることもなくなるため、運用の手間を減らせます。

VSCodeの拡張機能を作成している方は是非今回の方法を試してみてください！
