# Ruby on Rails チュートリアルの進め方

## 始めに

Ruby on Rails チュートリアルは、インターネットに接続されたPCで
実施されることを前提に書かれているため、共有化LAN上の端末では
そのまま実施できない


## ネットワーク設定

### hosts

共有化LAN内リポジトリを登録

/etc/hostsに以下の設定を追加
xx.xx.xx.xx test.crm.local


### github互換サイト

チュートリアル内でgithubと指定されている項目については、
以下リンク先のgitbucketで試すことができる。

`http://test.crm.local/gitbucket`

トップページの`create new account`からユーザー登録を行う。


### gemオプションの設定

gemはruby言語のライブラリ管理ツール。
標準設定でインターネット上のリポジトリである
https:/rubygems.org/を参照するが、以下の手順で
社内リポジトリを設定するように変更できる。

```
$ gem source
*** CURRENT SOURCES ***
https://rubygems.org/

$ gem source -r https://rubygems.org/
$ gem source -a http://test.crm.local/gems/
$ gem source
*** CURRENT SOURCES ***
https://test.crm.local/gems/

```

### railsのインストール

`rails -v`でバージョンが表示されない場合、以下のコマンドでrailsを
インストールする。
10分ほど時間を要し、また画面上の応答もしばらく無いが、放置して待つ。

`gem install rails`

終了後、再度以下のコマンドでバージョンを確認。

`rails -v`



### rails アプリケーションの初期化

以下の通り--skip-bundleを指定して初期化時のダウンロードを飛ばす

`rails new [app name] --skip-bundle`

飛ばさない場合一部の未登録gemについてエラーが出る。

`bundler: command not found: spring`


### 使用gemの設定

チュートリアルに記載されているGemfileの通りバージョンを指定すること。



