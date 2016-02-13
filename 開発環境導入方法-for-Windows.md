### 起動方法

1. Ruby、Rails、sqlite3 をインストールする。( ruby 2.0.0p647 ( 2015-08-18 )[i386-mingw32]、Rails 4.2.5、SQLite version 3.8.6 ) インストール方法は他サイトを参照。
2. master または develop ブランチをプッシュする。( master : リリース、develop : 開発中 )
3. トップフC:\work\notopochi\Gemfile.lockォルダに、[Gemfile.lock](Gemfile.lock)　を追加する。( テキストをコピーし、Gemfile.lock の新規ファイルを作成し、貼り付ける )
4. Gemfile で、<br>
~~~~
group :production do<br>
　　gem 'pg'<br>
end<br>
~~~~
となっている箇所で、pg → sqlite3 に変更する。( なぜか、sqlite3 にしないとうまくいかない。postgres が導入されていれば、ここは変えなくてもよい。たぶん )<br>
5. コマンドプロンプトでdb フォルダに移動し、rake db:migrate を実行する。<br>
6. コマンドプロンプトでトップフォルダで、rails s コマンドを入力する。<br>
7. http://localhost:30000/ にアクセスする。<br>

※　ユーザー登録は、データベースに直接ユーザー登録する必要がある。( noto_poti_users にuserid, loginname, loginpassword, name に適切な値を入力する。ログイン画面で、userid,loginpassword を入力する。 次の画面でnameが表示されればOK )