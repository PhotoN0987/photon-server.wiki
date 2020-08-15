## 新規ユーザー登録API

- ユーザーが新規登録してきた場合の登録
  - [URL] POST http://xxx.xxx.xxx.xxx:3000/api/v1/users/signup

- パラメータ  

|パラメータ名|内容|
|--|--|
|name|ユーザー名|
|email|Eメール|
|password|パスワード|

- レスポンス

|ステータス|内容|
|--|--|
|200|登録成功|
|400|登録失敗(パラメータ不備)|

## ユーザー認証API

- ユーザーの認証API
  - [URL] GET http://xxx.xxx.xxx.xxx:3000/api/v1/users/signin?email=xxx&password=xxx

- パラメータ  

|パラメータ名|内容|
|--|--|
|email |ユーザーのemail|
|password|パスワード|

- レスポンス

|ステータス|内容|
|--|--|
|200|IDとパスワード一致|
|401|IDパスワード不一致|

## プロフィール更新(詳細登録)API

- ユーザーがプロフィールを編集したときの更新API
  - IN :プロフィール情報
  - OUT:更新の成功可否

## S3画像アップロードAPI

- S3画像アップロードAPI
  - [URL] POST http://xxx.xxx.xxx.xxx:3000/api/v1/file

- パラメータ  

|パラメータ名|内容|
|--|--|
|ID |ユーザーのemail|
|Name|パスワード|
|Base64|画像のバイナリをBase64形式に変換したもの|

- レスポンス

|ステータス|内容|
|--|--|
|200|IDとパスワード一致|
|401|IDパスワード不一致|

|body|内容|
|--|--|
|url|登録したURLが返却される|

