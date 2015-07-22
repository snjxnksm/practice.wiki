# maven

http://maven.apache.org/


## インストール
[[Java]]をインストールしておくこと。
手動かyumでインストールしたのち `mvn -v` でバージョンが表示されればOK。

### 手動でインストール
1. ダウンロードする。  
以下のURLから環境にあったファイルを取得する。  
http://maven.apache.org/download.cgi  
2. 適当な場所に解凍する。
3. パスを通す。

### yumからインストール
CentOSなどのバージョンによってはうまくいかない。以下の手順はCEntOS6向け。  
1. リポジトリを追加する。  
` > wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo`  
` > sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo`  
2. yumでインストールする。  
` > yum install -y apache-maven`

CentOS5以下の場合は、上記 @repos.fedorapeople.org@ からrpmを取得してyumからローカルrpmのインストールをトライしてみてもいいかもしれない。自己責任でね。

### windowsでchoco
Windowsでも、[[chocolatey]]がインストールされていれば１動作でインストールできる。  
` > cinst maven `
