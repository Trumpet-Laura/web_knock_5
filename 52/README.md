# 課題52：SQLでテーブルを作成
- 任意のデータ構造（例：ユーザ情報，商品情報等）を想定し，`CREATE TABLE`文でテーブルを作成すること．
- カラム名・型を工夫し，`PRIMARY KEY`，`NOT NULL`，`UNIQUE`などの制約を適切に設定すること．

## 実行したSQL文
#### テーブル作成
```
$ sqlite3 sample.db
sqlite> CREATE TABLE users (
   ...>     id          INTEGER PRIMARY KEY AUTOINCREMENT,
   ...>     username    TEXT    NOT NULL UNIQUE,
   ...>     email       TEXT    NOT NULL UNIQUE,
   ...>     name        TEXT    NOT NULL,
   ...>     age         INTEGER CHECK (age >= 0),
   ...> );
```
- id：`PRIMARY KEY`（主キー）であり、その行を一意に識別する。ほかの行と重複できない。
- username, email：必須で、他のユーザと重複してはいけないため、`NOT NULL` と `UNIQUE`
- name：`NOT NULL`
- age：不正な値を許さない`CHECK`
#### データを入れる
```
sqlite> INSERT INTO users (username, email, name, age) VALUES
   ...>     ('sanohayatodazo',  'hayato@example.com', '佐野 勇斗',   28),
   ...>     ('jinto_1215',      'jinto@example.com',  '吉田 仁人',   26),
   ...>     ('acro_daichi',     'daichi@example.com', '塩﨑 太智',   26),
   ...>     ('JUTARO_y',        'jutaro@example.com', '山中 柔太朗', NULL),
   ...>     ('shunta.happyred', 'shunta@example.com', '曽野 舜太',   24);
```


## テーブル定義が確認できるコマンド（.schema）の結果
```
sqlite> .schema users
CREATE TABLE users (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    username    TEXT    NOT NULL UNIQUE,
    email       TEXT    NOT NULL UNIQUE,
    name        TEXT    NOT NULL,
    age         INTEGER CHECK (age >= 0),
);
```
テーブル
```
id  username         email               name         age         
--  ---------------  ------------------  -----------  ---  
1   sanohayatodazo   hayato@example.com  佐野 勇斗    28   
2   jinto_1215       jinto@example.com   吉田 仁人    26   
3   acro_daichi      daichi@example.com  塩﨑 太智    26   
4   JUTARO_y         jutaro@example.com  山中 柔太朗       
5   shunta.happyred  shunta@example.com  曽野 舜太    24   
```
