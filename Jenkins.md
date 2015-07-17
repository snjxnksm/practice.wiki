# Jenkins

http://jenkins-ci.org/  
Jenkinsとは、ビルドやデプロイなどを自動的にやることで、人間の手を定型処理から解放してくれる有能な執事である。たぶん。  
繰り返し行う作業をJenkins氏に任せることによって、開発者は開発に専念できる（はずだが、わりとJenkins氏の介護に人月がかかったりもする）。

https://wiki.jenkins-ci.org/display/JA/Jenkins

## インストール

[[Java]]が動くようにしておくこと。少なくともjdk1.5以上を準備する。

### 手動でインストール

* http://jenkins-ci.org/ からwarファイルを入手する。  
 * [[tomcat]]などが用意されていれば、そのままwarファイルをデプロイしてやる。
 * コマンドラインから起動する場合は、以下のようにする。これで `http://localhost:8080/` でアクセスできる。  
`> java -jar jenkins.war`  
* http://jenkins-ci.org/ からインストーラを入手してインストールする。  
Windows版の場合はきっとこちらが便利。  
インストーラを使った際には、サービスの登録まで自動でやってくれる模様。  

### yumからインストール
http://pkg.jenkins-ci.org/redhat/ など参考に  

1. リポジトリを追加する。  
どこかに適当なディレクトリを掘って、そこに移動する。  
`> wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo`  
`> rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key`
2. yumでインストールする。  
`> sudo yum -y install jenkins`  
3. 実行  
`> sudo service jenkins start`  

### All In One !

さすが僕らの bitnami そこにしびれる憧れる。  
https://bitnami.com/stack/jenkins

## apache と連携

外部公開の手順はいろいろあるが、ここではすでに動作しているapacheにリバースプロキシで連携させる設定を追加してみる。
https://snjx.info/jenkins/  

1. /etc/sysconfig/jenkins を編集する。  
最終行付近に、JENKINS_ARGSがあるので、そこにURLのプレフィクスを設定する。  
`JENKINS_ARGS="--prefix=/jenkins"`  
これで、 `http://localhost:8081/jenkins` で接続するようになる。
2. /etc/httpd/conf.d/jenkins.conf を新規作成する。  
`> cat /etc/httpd/conf.d/jenkins.conf`  
`ProxyPass        /jenkins http://localhost:8081/jenkins nocanon`  
`ProxyPassReverse /jenkins http://localhost:8081/jenkins`  
`ProxyRequests    off`  
`AllowEncodedSlashes on`  
`  `  
`<Proxy http://localhost:8081/jenkins*>`  
  `Order deny,allow`  
  `Allow from all`  
`</Proxy>`  
`> `   
3. 各サービスを再起動する。  
`> service jenkins restart`  
`> service httpd restart`

## 最初のセキュリティ設定
Jenkinsは結構強力なツールで、わりとなんでもできちゃうので、まず管理者ユーザを作ったうえでanonymousでは何もできないようにしておく。
https://snjx.info/jenkins/  

1. ログイン認証の追加
 11. Jenkinsの管理＞グローバルセキュリティの設定  
「セキュリティを有効化」にチェック  
 12. アクセス制御＞ユーザー情報＞「Jenkins のユーザーデータベース」、「ユーザーにサインアップを許可」にチェック  
 13. アクセス制御＞管理権限＞「ログイン済みユーザーに許可」にチェック  
 14. 保存 (トップ画面に戻される)  
2. ユーザ作成
 21. Jenkinsのトップ＞「Jenkinsの管理」＞「ユーザの管理」＞「ユーザ作成」
 22. 「ユーザー名」、「パスワード」、「パスワードの確認」、「フルネーム」、「メールアドレス」を入力して、サインアップ
3. 権限付与
 31. Jenkinsの管理＞グローバルセキュリティの設定
 32. アクセス制御＞ユーザー情報＞「ユーザーにサインアップを許可」　のチェックオフ
 33. アクセス制御＞ユーザー情報＞管理権限＞「行列による権限設定」 にチェック
 34. 登録済みユーザー名(自分)を入力して、追加
 35. ユーザー名(自分) の行のチェックを全てオン
 36. 匿名ユーザー の行のチェックを全てオフ 
 37. 匿名ユーザー の行のチェックを全てオフ 
 