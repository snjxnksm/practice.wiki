# Chocolatey
https://chocolatey.org/  
Windows版のパッケージ管理システム。  
yumやapt-getなどと同じもの。  

## Chocolateyのインストール

https://chocolatey.org/  
このサイトにアクセスし、powershellコマンドを  
コマンドプロンプトにコピペするだけ。  
か～んた～ん。

---
### プロダクトの検索
```
C:\Windows\system32>choco search ruby
```
---
### プロダクトのインストール
```
C:\Windows\system32>cinst ruby -y
```
---
### プロダクトのアンインストール

```
C:\Windows\system32>choco uninstall ruby
```
---
### インストールしたものの確認
```
C:\Windows\system32>choco search -l
```
---
### インストールしたもの全部のupgrade
```
C:\Windows\system32> choco upgrade all
```
---
## 将来的な話。

Windows10では、OneGetというパッケージ管理が搭載されるが、そこからChocolateyのリポジトリも参照される模様。  
http://www.softantenna.com/wp/windows/oneget/

名称は OneGetから PackageManagementへ変更になった模様 。