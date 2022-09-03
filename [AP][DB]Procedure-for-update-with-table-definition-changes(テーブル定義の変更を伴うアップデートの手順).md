test


流れ
### ①DBを更新しない状態で、カラのダミーDBを作ってそこにアップデートをかける
適当な名前のカラのDBを作る。
ターゲットDBの名前を変更する(↓の絵でいうと、「db_date_core」の部分を書き換え)
![image](https://user-images.githubusercontent.com/65025326/188258665-e186a69b-d0a4-4844-90cd-2446e9ec72d1.png)

書き換えたら、以下のコマンドを実行

~~~
dotnet ef migrations add InitialCreate
dotnet ef database update
~~~

実行すると、以下の様にDBにテーブルが生成される。
![image](https://user-images.githubusercontent.com/65025326/188258892-e1e876f9-2a24-41d7-82e1-9849e2bb8b71.png)

### 比較ポイントを履歴テーブルに入れる
「①」の更新履歴(上の絵の内容)を、ローカルのダミーDB、ステージングDB、本番DBの同名テーブルに入れる
![image](https://user-images.githubusercontent.com/65025326/188258973-851c6c1d-9396-4411-9099-fe50b6881819.png)


### ③null許容された状態で、テーブル定義の元になっているオブジェクトをアップデートする
今回は、カメラ自動回転定義と、アイテム表示非表示チェック用のカラムを追加
![image](https://user-images.githubusercontent.com/65025326/188260058-00f6854c-d0f4-421f-bca2-4a7ebf9d8629.png)

### オブジェクトの更新をモデルクラスの更新に反映
マイグレーションクラスを作る(名前は任意。今回は、「addInstructionCamandDisplayset」)
~~~
dotnet ef migrations add addInstructionCamandDisplayset
~~~
![image](https://user-images.githubusercontent.com/65025326/188260160-5906eb3a-8c6e-44aa-95ee-ad24a7ca5c17.png)

### ローカルDBを更新
ローカルDBを更新する
~~~
dotnet ef database update
~~~
![image](https://user-images.githubusercontent.com/65025326/188260264-1cd2a25a-c5f9-4b1b-ac7c-93fffa3ea3f8.png)

### オブジェクトの更新に合わせて、最低限の動作を確認する
まずは、データやり取りを担当するモデルクラス関連を先行で更新する(後からおかしくならないように)
- AP : t_instructionUpdateUDtoを更新
- FR : EditInstruction.tsxを更新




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