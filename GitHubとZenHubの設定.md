# 手順

## 代表者の決定

- チームの代表者の方を一人決めてください。
- 以降の設定作業は基本的に代表者の方におこなって頂くことを前提にしていますが、メンバーで作業を分担して頂いても問題ありません。
  - ここら辺はメンバー同士で相談して自由に決めて頂ければと思います。

## GitHub Organizationの作成と招待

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

- 代表者の方は、[こちら](https://docs.github.com/ja/github/getting-started-with-github/fork-a-repo)のドキュメントを参照して、[zsksample_rails01](https://github.com/kenta-polyglot/zsksample_rails01)リポジトリを、先ほど作成したOrganizationにforkしてください。

## Teamの作成と招待

- 代表者の方は、[こちら](https://docs.github.com/ja/github/setting-up-and-managing-organizations-and-teams/creating-a-team)のドキュメントを参照して、先ほど作成したOrganizationに「administrators」というTeamを作成してください。
  - 「Team visibility」は「Visible」を選択してください。
  - 作成したTeamの「Members」タブで、チームメンバーを招待しておいてください。

## リポジトリに対するチームの権限設定

- 代表者の方は、forkしてきたリポジトリの「Settings」タブを選択してください。
- Settings画面で「Manage Access」を選択してください。
- 「Invite teams or people」ボタンをクリックしてください。
- 「オーガニゼーション名/administrators」チームを選択してください。
  - 「administrators」だけだと関係ないチームも表示されるので注意してください。
- 「オーガニゼーション名/administrators」チームに対して「Admin」権限を選択して、招待を完了させてください。

## ZenHub Extensionのインストール

- 全てのメンバーの方は、[こちら](https://www.zenhub.com/extension)のリンク先から、ブラウザのZenHub用拡張機能をインストールしておいてください。
  - ブラウザはChromeまたはFirefoxが前提となります。

## ZenHubの設定

- 代表者の方は、[app.zenhub.com](https://app.zenhub.com/)にアクセスしてください。
- 「Sign in with GitHub」ボタンが表示される場合はクリックしてください。
  - まだZenHubアプリケーションの認証が済んでいない場合は「Authorize ZenHub」画面が表示されるので、この画面で「Organization access」の下に、先ほど作成したOrganizationが表示されていることを確認して、そのOrganizationの右側に表示される「Grant」ボタンをクリックしてZenHubアプリケーションのOrganization Accessを有効にした上で、「Authorize ZenHubIO」ボタンをクリックしてください。
  - 「Authorize ZenHubIO」ボタンをクリックすると、「Select an Organization」ダイアログが表示されますので、次の手順に進んでください。
- 「Select an Organization」ダイアログが表示されたら、先ほど作成したOrganizationが表示されているか確認してください。
  - 先ほど作成したOrganizationが表示されていない場合は、代表者の方のGitHubアカウントの「Settings」(GitHubの画面右上のプルダウンで表示されます)を選択し、表示される設定画面の左のタブから「Applications」を選択し、さらに「Authorized OAuth Apps」を選択し、表示されるアプリケーションから「ZenHub」を選択してください。
  - するとZenHubアプリケーションの設定画面が表示されますので、画面下部の「Organization access」で、先ほど作成したOrganizationにチェックが入っていない場合は、「Grant」ボタンをクリックしてアプリケーションを承認してください。
  - 以上でZenHub上で先ほど作成したOrganizationが表示されるようになりますので、[app.zenhub.com](https://app.zenhub.com/)に再度アクセスしてください。
- 「Select an Organization」ダイアログで先ほど作成したOrganizationが表示されるようになっていたら、そのOrganizationを選択してください。(6個以上Organizationに所属している場合は6個目以降はデフォルトでは表示されないので、その場合はダイアログの「Show all」ボタンをクリックしてください)
- 画面左に「Create new Workspace」というボタンが表示されますのでクリックしてください。
- 「Create new Workspace」画面で、「Workspace name」に「zsksample_rails01」と入力し、「Connected repos」で「+ Add Repos」ボタンをクリックし、さきほどforkしてきた「zsksample_rails01」リポジトリを選択し、「Add」ボタンをクリックしてください。
- 「Create new Workspace」画面に戻りますので、画面下部の「Next」ボタンをクリックしてください。
- 次の画面では画面右下の「Complete Board Setup」ボタンをクリックしてください。

## Boardの設定

- 先ほどforkしてきたGitHubのリポジトリをブラウザで表示してください。(app.zenhub.comではなくGitHub上でリポジトリを表示してください)
- ブラウザにZenHub拡張機能がインストールされていれば、リポジトリ画面上部の「Pull Request」や「Actions」等のタブが表示されている箇所に、新たに「ZenHub」というタブが表示されているはずなので、選択してください。
  - うまく表示されない場合は何度かリロードしてみてください。
- ZenHubのBoard画面が表示されるので、「Icebox」「Backlog」「Review/QA」パイプラインを削除してください。(削除は各ボードの右側の歯車ボタンから実行できます)
- 新しく「Epic」「ToDo」というパイプラインを作成してください。(パイプラインの作成は画面右側の「Add a pipeline」から実行できます)
- パイプラインを並び替えて下記のような順序にしてください。
![スクリーンショット 2020-07-10 17 11 13](https://user-images.githubusercontent.com/1457528/87132412-c908ba80-c2d0-11ea-9e8f-9b63f86d718c.png)
- 以上でBoardの設定は完了です。

## Boardの確認

- 全てのメンバーの方は、forkされたリポジトリにアクセスし、「ZenHub」タブをクリックしてBoardが正しく表示されているか確認してください。
  - 「ZenHub」タブが表示されていない場合は、ブラウザにZenHub拡張機能がインストールされているか確認してください。

## Milestoneの設定

- マイルストーンは、Scrum開発の「スプリント期間」に該当します。ZenHubにおいてはBoard画面での絞り込みや、「[バーンダウンチャート](https://www.ryuzee.com/contents/blog/3548)」の表示等に使用されます。
- まず、マイルストーンの数と期間を決定します。マイルストーンの数はとりあえず3つ、期間は月曜日〜日曜日までの一週間とします。
  - もし今が「2020/07/08(水)」なら、マイルストーンは下記の3種類にしてください。(現在の日付に応じて変更してください)
    - マイルストーン1：「2020/07/06(月)〜2020/07/12(日)」
    - マイルストーン2：「2020/07/13(月)〜2020/07/19(日)」
    - マイルストーン3：「2020/07/20(月)〜2020/07/26(日)」
- マイルストーンの期間が決定したら、ZenHubのBoardの右上の「New Issue」ボタンの右横の「+」ボタンをクリックし、表示されるプルダウンで「Milestone」を選択してください。画面上部のタブに「Issue」が表示されるようになります。
- 「Create a new Milestone」画面が表示されるので1つめのマイルストーンを作成してください。もし今が「2020/07/08(水)」なら、1つめのマイルストーンは下記のように作成してください。(Start DateとEnd Dateは画面右側のカレンダーで入力してください)
  - Milestone Title：20200712
  - Start Date：2020/07/06
  - End Date：2020/07/12
- 「Create Milestone」ボタンをクリックしてマイルストーンを作成してください。
- 同様な要領で、2つめと3つめのマイルストーンを作成してください。
- 以上でマイルストーンの作成は完了です。ここで作成したマイルストーンは、後でZenHub上でIssueを作成する際に使用します。

## Story Pointの追加

- ストーリーポイントは「見積り工数」のことです。
- デフォルトで「1, 2, 3, 5, 8, 13, 21, 40」(フィボナッチ数列になっています)のストーリーポイントが設定されていますが、このチーム開発体験プロジェクトでは「0.1, 0.2, 0.3, 0.5, 0.8」のストーリーポイントを新たに追加します。
  - 「0.1 = 1時間」「1 = 1日」と想定してください。
- ZenHubのBoard画面で、「New Issue」ボタンをクリックしてください。
- 「Create a new Issue」画面で、右側に表示される「Estimate」を選択してください。
- 表示されるダイアログの「Filter Estimates」と表示されているテキストボックスに「0.1」と入力してください。
- ダイアログの下部に「Create a new Story Point」という領域が表示されるのでクリックしてください。
- これで新しいストーリーポイントが作成されます。同様な手順で「0.2, 0.3, 0.5, 0.8」のストーリーポイントも作成して、Issueは作成せずに右上の「☓」ボタンをクリックしてIssue画面を閉じてください。

## Labelの追加

- ラベルは、Issueを分類する際に使用します。チーム開発において必須というわけではありませんが、ラベルを付加しておくとタスクの視認性が高まったり、ZenHubのBoard画面でラベルによる絞り込み等が可能になります。
- fork済みのリポジトリで、まだIssueが未作成の場合は何か新しいIssueを作成してください(タイトルは「First Issue」等で構いません)
  - IssueはZenHubのBoard画面の「New Issue」ボタンから作成できます。通常のIssue画面から作成したい場合は、リポジトリの「Settings」画面で「Issues」にチェックを入れてください。
- Issueを作成すると、そのリポジトリ画面の上部の「Pull requests」や「Action」等が表示されている領域に「Issues」というタブが追加されているので選択してください。
- Issue一覧画面の右側に表示される「New Issue」ボタンの左横に「Labels」というボタンが表示されているのでクリックしてください。
- Label一覧画面が表示されるので、追加したいLabel(例えば「feature」とか「design」とか「refactor」など)があればここで追加してください。
  - ラベルの種類としては[こちら](https://enpedia.rxy.jp/wiki/GitHub%E3%81%A7%E3%82%88%E3%81%8F%E4%BD%BF%E3%81%86%E3%83%A9%E3%83%99%E3%83%AB%E3%81%AE%E4%B8%80%E8%A6%A7)のドキュメント等が参考になるでしょう。

## GitHubリポジトリの設定変更

- fork済みのGitHubリポジトリ画面を表示して「Actions」タブを選択してください。
- 「I understand my workflows, go ahead and enable them」ボタンをクリックして、GitHub Actionsを有効にしてください。
- 次に、後述する「ブランチ保護設定」用に、GitHub Actionsのワークフローを一回実行します。下記の手順でプルリクエストを作成してください。
  - fork済みのGitHubリポジトリ画面でREADME.mdを選択してください。
  - README.mdが表示されたら、右上の鉛筆ボタンをクリックして、編集モードにしてください。
  - README.mdの先頭行に「# GitHub Actionsのワークフロー実行用に追記」と追記してください。
  - 画面下部の「Commit changes」の領域で「Create a new branch for this commit and start a pull request」を選択してください。
  - 「Propose changes」ボタンをクリックしてください。
  - 「Open a pull request」画面で、コメント欄を一旦全削除して、「GitHub Actionsのワークフロー実行用にREADMEを変更」とだけ入力して「Create pull request」ボタンをクリックしてください。
  - 以上で、.github/workflows/check.ymlに記載されているCheckワークフローが実行されます。初回実行はやや時間がかかります。
    - もしCheckワークフローが失敗した場合は、プルリク画面の「Check / check (pull_request)」の右側に表示される「Details」リンクからワークフローの結果画面を表示して、画面右上の「Re-run jobs」を実行してください。(Cache用アクションのPost処理が時々失敗することがあります)
    - もし「Re-run jobs」を実行しても失敗する場合は、この段階では一旦放置して頂いて構いません。(ワークフローを1回実行すればGitHubに認識されて後述する「ブランチ保護」の設定で選択できるようになるため)
    - ワークフローが成功しても失敗しても、この手順で作成したプルリクは不要なので、Closeしておいてください。
- 次に、fork済みのGitHubリポジトリ画面の右上の「Settings」を選択して設定画面を表示してください。
- 設定画面の「Merge button」の領域で「Allow squash merging」のみをチェックしてください。
  - この設定をしておくと、プルリクがマージされる際にコミットが一つにまとめられます。(コミットメッセージはそのまま残ります)
- さらに「Automatically delete head branches 」もチェックしておいてください。マージ後に作業ブランチが自動で削除されるようになります。
- 下記のような状態になっていればOKです。
![スクリーンショット 2020-07-12 11 44 37](https://user-images.githubusercontent.com/1457528/87237803-5402c580-c435-11ea-839e-ff557925ea63.png)
- 設定画面の左メニューで「Branches」を選択してください。
- 「Default branch」で「develop」が選択されていることを確認してください。
  - このチーム開発体験サービスでは、デフォルトブランチはmasterではなくdevelopを使用します。masterはHerokuへのリリース用ブランチとなります。
- 「Branch protection rules」で、下記の3つのルールを追加してください。この設定により、
  - ルール1：
    - Branch name pattern：「*」
    - Protect matching branches：
      - 「Require status checks to pass before merging」をチェック
      - 「Require branches to be up to date before merging」をチェック
      - 「Status checks found in the last week for this repository」で「check」をチェック
    - Rules applied to everyone including administrators：
      - 「Allow force pushes」をチェック
      - 「Allow deletions」をチェック
  - ルール2：
    - Branch name pattern：「master」
    - Protect matching branches：
      - 「Require pull request reviews before merging」をチェック
        - 「Required approving reviews」で「1」(デフォルト値)を選択
      - 「Require status checks to pass before merging」をチェック
        - 「Require branches to be up to date before merging」をチェック
        - 「Status checks found in the last week for this repository」で「check」をチェック
  - ルール3：
    - Branch name pattern：「develop」
    - Protect matching branches：
      - 「Require pull request reviews before merging」をチェック
        - 「Required approving reviews」で「1」(デフォルト値)を選択
      - 「Require status checks to pass before merging」をチェック
        - 「Require branches to be up to date before merging」をチェック
        - 「Status checks found in the last week for this repository」で「check」をチェック

## Herokuアプリケーションの作成

- 代表者の方は、Herokuのアカウントをまだ持っていない場合は[heroku.com](https://jp.heroku.com/)にアクセスしてユーザー登録してください。
- Herokuの[Dashboard](https://dashboard.heroku.com/apps)にアクセスしてください。
- 画面右上の「New」から「Create new app」を選択してください。
- 「Create new App」画面で「App name」に適当なアプリケーション名を入力してください。良いアプリケーション名が浮かばない場合は「zskteam-20200710-160452-rails」等で良いでしょう。(Herokuアプリケーションの最大文字数は30文字なので注意してください)「Choose a region」はデフォルトのUnited Statesをそのまま選択しておいてください。
- 「Create app」ボタンをクリックして、アプリケーションの作成を完了してください。

## Herokuデプロイ用のGitHub Secretsの作成

- fork済みのGitHubリポジトリ画面を表示して「Settings」タブを選択してください。
- 設定画面の左メニューの「Secrets」を選択してください。
- 下記のSecretsを作成してください。
  - HEROKU_APP_NAME：先ほどHerokuで作成したアプリケーション名を入力してください。
  - HEROKU_LOGIN：Herokuでアプリケーションを作成した方の、Herokuアカウントのメールアドレスを入力してください。
  - HEROKU_API_KEY：Heroku画面の右上のユーザアイコンから「Account settings」を選択し、アカウント設定画面下部の「API Key」の箇所で「Reveal」ボタンを押して表示される値を入力してください。
- ここで作成したSecretsは、masterブランチにマージが発生した際に実行される、GitHub ActionsのDeployワークフローで使用されます。(ワークフローは.github/workflows/deploy.ymlで定義されています)

## チーム専用のSlackワークスペースの作成

- 代表者の方は、このチーム開発作業専用のSlackワークスペースを新たに作成してください。
  - Slackチャンネルではなく、Slackワークスペース自体を新たに作成してください。
- Slackワークスペース名は何でも構いません。良い命名が浮かばなければGitHub Organizaionと同じ名前で作成しておいてください。
- 新しく作成したSlackワークスペースに、メンバーおよびメンターの方を招待してください。
- 新しく作成したSlackワークスペースに、「reminders」というPublicチャンネルを作成しておいてください。
- 上記以外のチャンネルは、チーム内で相談して自由に作成してください。
- コミュニケーションのメインで使用するチャンネルの「チャンネル情報」の「説明」の欄に、チーム開発で使用するGitHubリポジトリのURLを記入しておいてください。

## GitHubのScheduled Remindersの導入

- [Scheduled Reminders](https://docs.github.com/en/github/setting-up-and-managing-organizations-and-teams/managing-scheduled-reminders-for-your-team)は、GitHubとSlack連携用のSlackアプリです。
- 代表者の方は、チーム用のGitHub OrganizationのSettings画面を表示してください。
- 左側のメニューの「Scheduled reminders」を選択してください。
- 「Add your first reminder」ボタンをクリックしてください。
- Scheduled Reminderの設定画面が表示されます。「Authorize Slack Workspace」ボタンが表示されている場合はそれをクリックして、既に作成済みのチーム開発用のSlackワークスペースにサインイン＆権限リクエストを承認してください。「Slack workspace」領域が表示されている場合は次の手順に進んでください。
- 「Slack workspace」の左側のプルダウンで、先ほど作成したSlackワークスペースを選択してください。もし対象のSlackワークスペースが表示されない場合は、プルダウンの「Add slack workspace」を選択し、表示されるSlackの権限リクエスト画面で対象のSlackワークスペースを選択(右上のプルダウンでワークスペースを切り替えられます)して承認してください。「GitHub が選択したチャンネルで以下を実行する権限をリクエストしています」の画面ではとりあえず「すべてのパブリックチャンネル」を選択しておいてください。
  - もしSlackの権限リクエスト画面でも対象のSlackワークスペースが表示されない場合は、まずはそのブラウザで対象のSlackワークスペースにログインしてください。
- 「Slack workspace」の右側のテキストボックスに、「reminders」と入力してください。
- 「Days」で全ての曜日を選択してください。(表示が「Weekdays」から「Everyday」に変わります)
- 「Times」はデフォルトの「9:00 AM」を選択しておいてください。
  - 毎日この時間にSlackに通知がおこなわれるようになります。時間を調整したい場合はチームで相談して任意の時間を設定してください。
- 「Tracked repositories」はデフォルトの「All repositories」を選択しておいてください。
- 「ignore drafts」がチェックされていることを確認してください。
- 「Require review requests」がチェックされていることを確認してください。
- 「Create reminder」ボタンをクリックしてください。
- これで、指定した時間(この場合は毎日午前9時)に、Slackのremindersチャンネルにリマインドが通知されるようになります。
- 次に、チームの全メンバーの方は、個人のGitHubアカウントのSettings画面を表示してください。(GitHub画面の右上のプルダウンの下部の「Settings」ボタンから遷移できます)
- 左側のメニューの「Scheduled reminders」を選択してください。
- 代表者の方の設定作業によって、既にこのチーム用のScheduled Reminderが1件作成されているはずなので、そちらの右側の鉛筆ボタンをクリックしてください。
- Scheduled Reminderの設定画面が表示されます。「Authorize Slack Workspace」ボタンが表示されている場合はそれをクリックして、既に作成済みのチーム開発用のSlackワークスペースにサインイン＆権限リクエストを承認してください。「Slack workspace」領域が表示されている場合は次の手順に進んでください。
- 「Slack workspace」の下部のプルダウンで、先ほど作成したSlackワークスペースが選択されていることを確認してください。
- 「Days」で全ての曜日を選択してください。(表示が「Weekdays」から「Everyday」に変わります)
- 「Times」はデフォルトの「9:00 AM」を選択しておいてください。
- 「Review requests assigned to you」がチェックされていることを確認してください。
- 「Enable real-time alerts」をチェックして、さらに次のサブ項目を全てチェックしてください。
  - You are assigned a review
  - Your team is assigned a review
  - Your PR is approved or has changes requested
  - Someone comments on your PR
  - Someone comments in a thread you're in
  - You are mentioned in a comment
  - Someone merges your pull request
  - Your PR has merge conflicts
  - Your PR has failed CI checks
    - テキストボックスには「Check」と入力してください。(注：ここはまだちょっとうまく動作しないのでGitHub Communityで質問中です)

# 備考

- app.zenhub.comのBoardは、ZenHub Extensionがインストールできないブラウザからのアクセス用なので、通常はGitHubのリポジトリに表示される「ZenHub」タブからBoardやIssueの管理をおこなうようにしてください。
- GitHubリポジトリ上でのプルリクでのやりとりその他は、作業完了後も常にPublicな状態になります。勝又のTwitter等でシェアされたりする場合もありますのであらかじめご了承ください。