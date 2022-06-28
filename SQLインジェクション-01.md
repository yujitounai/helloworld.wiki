## SQLインジェクション-01

単純なSQLインジェクション

## 脆弱なソースコード (PHP) 

```
$id = filter_input(INPUT_GET,"id");
$sql = "SELECT * FROM users where id =".$id." limit 1";
$stmt = $pdo->prepare($sql);
```

## 攻撃方法

`/user.php?id=2-sleep(1)`

