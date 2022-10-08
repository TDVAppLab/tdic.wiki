

## 詳細フロー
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
- FR : Instruction.tsを更新
- FR : EditInstruction.tsxを更新

取得、作成、更新を行い、問題ないことを確認

### DEV・STAGING DBを更新
接続文字列を変更して、Azureの検証環境を更新する
~~~
dotnet ef database update
~~~

### 本番DBを更新
接続文字列を本番にした後、上と同じコマンドを実行する
ローカル環境からも動かして、とりあえず動くことを確認する
念のためすべてのDBの履歴テーブルを見て、反映されていることを確認する(代表で本番DBを表示)

![image](https://user-images.githubusercontent.com/65025326/188262785-08a992cc-1af7-494b-be74-d0ff7a55fb7e.png)

### 接続文字列をlocalに戻す(azureへの接続文字列を捨てる)
問題があったときにロールバックするためにもう少し後の方がいいかもしれないが、githubに入ってしまわないようにこの段階で破棄。

### WebApをステージング環境に更新
・wwwrootも更新してから

### WebApを本番環境に更新
・ステージング環境で問題なければ、本番環境も更新する

### NULLを解消
![image](https://user-images.githubusercontent.com/65025326/188263271-06d5bf5d-3e4d-4cf7-bd8c-25f7988bdbac.png)

オブジェクトからnull許容を外し(?を外す)。Dtoからも。
![image](https://user-images.githubusercontent.com/65025326/188263887-979906e0-b7ee-4c0a-a7d2-cff931ecc703.png)

### マイグレーション
 dotnet ef migrations add addInstructionCamandDisplaysetsetNotNull

### ローカル環境のDB更新
 dotnet ef database update

![image](https://user-images.githubusercontent.com/65025326/188263949-962f98c5-93b1-47e8-a1e4-5559d3e705f2.png)

動かしてみて、問題ないことを確認

### AzureのDB3個を更新

### WebApをデプロイ


## 備考
・開発DB(db_core)の更新
・「__EFMigrationsHistory」にcore2の内容を書き込む。これで、起点がここになる。

・以下のコマンドを実行(しても、今の段階ではなにもおこらない)
dotnet ef database update