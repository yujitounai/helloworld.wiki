# サーバーサイドテンプレートインジェクション

## 脆弱なソースコード　（go Template)

```
package main

import (
  "html/template"
  "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
  //var name = ""
  r.ParseForm()                     // Parses the request body
  x := r.Form.Get("name")

  var tmpl = `<!DOCTYPE html><html><body>
<form action="/" method="post">
    First name:<br>
<input type="text" name="name" value="">
<input type="submit" value="Submit">
</form><p>` + x + ` </p></body></html>`

  t := template.New("main") //name of the template is main
  t, _ = t.Parse(tmpl) // parsing of template string
  t.Execute(w, "Hello")
}

func main() {
  server := http.Server{
    Addr: "0.0.0.0:5090",
  }
  http.HandleFunc("/", handler)
  server.ListenAndServe()
}
```

## 攻撃する方法 XSSだけ？

`{{printf "ssti" }}`

`{{printf "%s" "ssti" }}`

`{{define "T1"}}<script>alert(1)</script>{{end}} {{template "T1"}}`


## 参考

http://blog.takemyhand.xyz/2020/05/ssti-breaking-gos-template-engine-to.html

```
package main

import (
	"fmt"
	"html/template"
	"net/http"
)

type User struct {
	ID       int
	Email    string
	Password string
}

func (u User) getPassword() string {
	return u.Password
}

func main() {
	var user1 = &User{1, "ameya@gmail.com", "ameya#123"}

	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		var tmpl = fmt.Sprintf(`
<html>
<head>
<title>SSTI</title>
</head>
<h1>SSTI Research</h1>
<h2>No search results for %s</h2>
<h2> Hi {{ .Email }}<h2>
</html>`, r.URL.Query()["q"][0])

		t, err := template.New("page").Parse(tmpl)

		if err != nil {
			fmt.Println(err)
		}

		t.Execute(w, &user1)
	})
	http.ListenAndServe(":80", nil)
}
```
