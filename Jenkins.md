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
```
> java -jar jenkins.war
```
* http://jenkins-ci.org/ からインストーラを入手してインストールする。  
Windows版の場合はきっとこちらが便利。

### yumからインストール

1. リポジトリを追加する。  
`> wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo`  
`> rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key`
2. yumでインストールする。  
`> sudo yum -y install jenkins`  
3. 実行  
`> sudo service jenkins start`  

### All In One !

さすが僕らの bitnami そこにしびれる憧れる。
https://bitnami.com/stack/jenkins


