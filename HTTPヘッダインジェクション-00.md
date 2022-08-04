# HTTPヘッダインジェクション/HTTP response header injection

ユーザー入力によってHTTPヘッダに改行コードが書き出され、それによって新たなHTTPレスポンスヘッダを作成される
Set-cookieヘッダでの任意のCookie発行
CORSヘッダ

改行が2つ入れられるとbodyを作成可能 lead to XSS

CWE-113: Improper Neutralization of CRLF Sequences in HTTP Headers ('HTTP Response Splitting')

php/nodejsはヘッダ出力の時に改行をカットするので原理的にできないようになっているはず