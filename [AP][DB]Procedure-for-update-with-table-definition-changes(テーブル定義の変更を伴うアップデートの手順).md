test


流れ
* ①DBを更新しない状態で、カラのダミーDBを作ってそこにアップデートをかける
* ②null許容された状態で、テーブル定義の元になっているオブジェクトをアップデートする
* ③「①」の更新履歴を、ローカルのダミーDB、ステージングDB、本番DBに入れる
* ④APの機能部分を更新する
* ⑤動作を確認する
* ⑥データと機能をnull非許容でも動くようにする
* ⑦オブジェクトをnull非許容でも動くようにする
* ⑧接続文字列を変えつつ更新




・DBアップデートの反映
　- appsettings.jsonの接続DB名を変更する「db_core_2に」


・以下のコマンドを実行
dotnet ef migrations add InitialCreate
dotnet ef database update

・db_core2は、現状通りの構成になる。

この時、「__EFMigrationsHistory」に情報が記録される。
この情報が、「今DBはどういう状態だよ」を示している。
EFはこれを読み取って差分を更新するような動きをする。



・開発DB(db_core)の更新
・「__EFMigrationsHistory」にcore2の内容を書き込む。これで、起点がここになる。

・以下のコマンドを実行(しても、今の段階ではなにもおこらない)
dotnet ef database update