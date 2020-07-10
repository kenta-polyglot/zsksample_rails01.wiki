# 手順

## GitHub Organizationの作成と招待

- チームの代表者の方を一人決めてください。
- 代表者の方は、[こちら](https://docs.github.com/ja/github/setting-up-and-managing-organizations-and-teams/creating-a-new-organization-from-scratch)のドキュメントを参照して、GitHub Organizationを新規に作成してください。
  - 料金プランは「Free」を選択してください。
  - Organizaion名は何でも構いません。良い命名が浮かばなければ「zskteam-{年月日}-{時分秒}」(例：zskteam-20200710-160452)などでよいでしょう。
  - 「Contact email」には代表者の方のメールアドレスを入力してください。
  - 「This organization belongs to」では「My personal account」を選択してください。
  - 最後に表示される招待画面で、チームの他のメンバーをGitHubアカウント名やメールアドレス等を使ってOrganizationに招待してください。
    - 招待は後でOrganizationの「People」タブからおこなうことも可能です。
  - 招待されたメンバーにはメールが届くので、Organizationに参加しておいてください。
  - 招待したメンバーに対して、Organizationの「People」画面で、それぞれ「Owner」ロールを設定しておいてください。

## サンプルリポジトリをOrganizationにfork

- [こちら](https://docs.github.com/ja/github/getting-started-with-github/fork-a-repo)のドキュメントを参照して、[zsksample_rails01](https://github.com/kenta-polyglot/zsksample_rails01)リポジトリを、先ほど作成したOrganizationにforkしてください。

## Teamの作成と招待

- [こちら](https://docs.github.com/ja/github/setting-up-and-managing-organizations-and-teams/creating-a-team)のドキュメントを参照して、先ほど作成したOrganizationに「administrators」というTeamを作成してください。
  - 「Team visibility」は「Visible」を選択してください。
  - 作成したTeamの「Members」タブで、チームメンバーを招待しておいてください。

## リポジトリに対するチームの権限設定

- forkしてきたリポジトリの「Settings」タブを選択してください。
- Settings画面で「Manage Access」を選択してください。
- 「Invite teams or people」ボタンをクリックしてください。
- 「オーガニゼーション名/administrators」チームを選択してください。
  - 「administrators」だけだと関係ないチームも表示されるので注意してください。
- 「オーガニゼーション名/administrators」チームに対して「Admin」権限を選択して、招待を完了させてください。