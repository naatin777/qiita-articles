---
title: GitHubの草を枯らす方法
tags:
  - GitHub
private: false
updated_at: '2026-12-29T23:33:30+09:00'
id: bd3e5f893e31309bd199
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# この記事について

QiitaやZennを見ていると、GitHubの草（コントリビューショングラフ）を生やすコツや、毎日コツコツ積み上げることの大切さ・モチベーション維持について書かれた記事はたくさん見つかります。

一方で、私自身は過去にアカウントやリポジトリの整理をしていて、知らずに草が消える操作をいくつも踏んでしまい、せっかく積み上げた草をごっそり枯らしてしまった苦い経験があります。

同じ後悔をする人を減らすため、GitHubの草が消えてしまう代表的な3つのパターンと回避・復旧方法をまとめます。

# 方法1：リポジトリを削除する

もっとも直接的なのが、コミットを含むリポジトリ自体を削除する方法です。

リポジトリを削除すると、そのリポジトリに紐づいていた草もプロフィールから消えます。テスト用や練習用のリポジトリを掃除したあとに「あれ、数ヶ月ぶんの草がごっそり抜けている」となるのは、たいていこれが原因です。

なお、削除した直後はキャッシュなどの影響で草が残って見えることがありますが、時間をおいて再集計されると消えます。もし誤って消してしまった場合でも、他のリポジトリとフォーク関係にないなど条件を満たしていれば、削除から90日以内は復元可能です（削除後、復元可能になるまで最大1時間ほどかかることがあります）。

「使わなくなったリポジトリを整理したいだけで、草までは枯らしたくない」という場合は、削除ではなく**Private化＋Archive**にしておくのがおすすめです。プロフィールページの`Contribution settings`で`Private contributions`の表示をオンにしておけば、Privateにしたあとも匿名化された形で草が残り続けますし、Archiveにして読み取り専用へ凍結しても草は消えません。

:::note warn
リポジトリを削除するとコミット履歴やチーム権限なども消えます（復元した場合もチーム権限やリリースの添付ファイルは戻りません）。また、プライベートリポジトリを削除するとそのフォークもまとめて削除されます（パブリックリポジトリの削除ではフォークは削除されません）。
:::

# 方法2：登録メールアドレスを削除する

見落としやすいのが、GitHubアカウントに登録しているメールアドレスの削除です。

GitHubの草は、コミットに記録されたメールアドレスとGitHubアカウントの登録メールアドレスの紐づけで集計されています。そのため、GitHubの`Settings` → `Emails`から過去のコミットに使っていたメールアドレスを削除（または別アカウントへ移動）すると、そのアドレスで行ったコミット分の草が消えます。

もし意図せず消してしまった場合でも、同じメールアドレスをアカウントへ再追加すれば過去のコミットとの紐づけは戻ります。再追加後に草が再集計されて表示が戻るまでには、最大24時間ほどかかります。

# 方法3：Organizationから脱退する・リポジトリの権限を失う

退職やプロジェクト終了などでOrganizationから外れてリポジトリの権限を失うと、条件によってはそのリポジトリ分の草が消えます。

GitHubでコミット分の草が表示されるには、「そのリポジトリの権限を持っている（コラボレーター／Organizationメンバー）」か、「そのリポジトリでPR・Issue・フォークのいずれかを行ったことがある」必要があります。そのため、通常のチーム開発のようにPRを作ってマージしていたリポジトリであれば脱退後も草は残りますが、PRやIssueを一度も作らず`main`ブランチへ直接pushしていたリポジトリは、権限を失ったタイミングで草が消えてしまいます。

なお、退職のタイミングで業務用のメールアドレスもGitHubアカウントから削除すると、PRを作成していたリポジトリも含めて方法2の原因で草が消えてしまうため注意してください。

# 補足：ユーザー名変更で草が消えるのは2017年以前の旧仕様

「GitHubのユーザー名を変更すると草が消える」という話はよく見かけますが、2017年7月18日以降に作成されたアカウントであれば、ユーザー名変更だけで草が消えることは基本的にありません。

ユーザー名変更で草が消えるのは、2017年7月18日より前にアカウントを作成し、数値IDなしの旧形式`noreply`アドレス（`USERNAME@users.noreply.github.com`）でコミットしていたケースに限られます。2017年7月18日以降の現行形式（`12345678+USERNAME@users.noreply.github.com`）や通常のメールアドレス（`example@example.com`）を使っていれば、ユーザー名を変更しても草はそのまま引き継がれます。

:::note info
草自体は残りますが、ユーザー名を変更すると、変更前の`noreply`アドレスで署名したコミットに付く`Verified`（検証済み）バッジは外れます。また、既存リポジトリのURLはリダイレクトされる一方、旧ユーザー名宛ての`@mention`、Gistのリンク、旧プロフィールページのURLはリダイレクトされません。
:::

# まとめ

- **リポジトリの削除**：そのリポジトリ分の草が消える。整理したいだけなら**Private化＋Archive**（＋`Private contributions`オン）がおすすめ。
- **登録メールアドレスの削除**：そのアドレスで行ったコミット分の草が消える（再追加すれば復活する）。
- **Organization脱退・権限喪失**：PRやIssueを一度も作らず直接pushしていたリポジトリ分の草が消える。

草を生やすのは地道な積み上げが必要ですが、枯らすのは設定ひとつで一瞬だったりします。リポジトリ整理やアカウント設定を変更する前に、この記事の内容を思い出してもらえれば幸いです。

# 参考

- [Username reference - GitHub Docs](https://docs.github.com/en/account-and-profile/reference/username-reference)
- [Email addresses reference - GitHub Docs](https://docs.github.com/en/account-and-profile/reference/email-addresses-reference)
- [Troubleshooting missing contributions - GitHub Docs](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions)
- [Contributions on your profile - GitHub Docs](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/managing-contribution-settings-on-your-profile/contributions-on-your-profile)
- [Deleting a repository - GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/deleting-a-repository)
- [Restoring a deleted repository - GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/restoring-a-deleted-repository)
