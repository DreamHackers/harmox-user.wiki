# ローカル
### 入る
```
psql -l
psql postgres
```

### 見る
```
# 一覧
\d;

# ユーザ
\du;

# 定義
\d bots;
```

### 作る
```
# ユーザ
create role root with login password 'password' superuser;
bashから：createuser -P -s root を実行後、パスワードを2度入力
```

### クエリプラン
```
explain analyze select * from bots;
```

# 本番
https://postgres.heroku.com/databases/harmox-database

### 入る
```
heroku pg:psql --app harmox DATABASE
```