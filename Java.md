# Java
javaです。java。あの有名なJava  
以下、ダウンロードする場合は事前に[[oracle開発者ライセンス]]の取得が必要となる。  
+ [Java （日本語）](http://www.oracle.com/technetwork/jp/java/index.html)
+ [Java ダウンロードサイト](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
 + [Java アーカイブ（過去Verはこちらから）](http://www.oracle.com/technetwork/java/archive-139210.html)

# 各環境向けインストール（手動編）
基本的には、インストーラを手に入れて実行し、パスを通すという手順。

### Windows
1. 上記DLサイトより、Win向けを落としてくる。
2. インストールする。
 21. インストールする際には、「C:\Java\jdk1.7.0_40」とかにする。  
     間に空白とか入れないほうが無難。
3. 環境変数を追加する
 31. JAVA_HOME=C:\Java\jdk1.7.0_40
 32. PATH=%JAVA_HOME%\bin

これでひとまず、動くはず。

### RHELクローン
1. 上記DLサイトより、*.rpm.binを取ってくる。
2. 実行権限をつけ、rootにsuし、実行する。

これでOK。

### Mac

1. 上記DLサイトより、*.dmgを取ってくる。
2. とってきた*.dmgを実行する。

これでOK。

# 各環境へインストール（パッケージ管理編）
パッケージ管理を使ったJavaのインストール方法。

## Windows

[[Chocolatey]]を使う。

```
> cinst jdk7
または
> cinst jdk8
```
これで、環境変数「JAVA_HOME」まで面倒見てくれる。

## RHELクローン

おなじみyumを使う
１行目が実行環境で、２行目が
```
# yum install java-1.7.0-openjdk
# yum install java-1.7.0-openjdk.devel
```
java8の場合は1.8にする。
```
# yum install java-1.8.0-openjdk
# yum install java-1.8.0-openjdk.devel
```

## Mac

[[homebrew]]+caskでインストールできる。

```
brew cask install java
```