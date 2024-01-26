Hotwire

#turob stream request
## *.turbo_stream.* ビューファイルが存在
クライアント側にビューファイルで指定したturbo frameもしくはidで指定した領域がそんざいしなければ、無視される？　body外に置かれて表示される。

## *.turbo_stream.* ビューファイルが存在せず、*.html.*が存在
bodyがビューファイルの内容で置き換わる。

#redirect_toでリダイレクトさせた場合
例ダイレクト先でも、turbo stream requestとして扱われる。
画面全体を書き換えたい場合は、*.html.*ビューファイルでびょうがする必要がある。

#ActiveRecord
##validation
 validates :accepted, inclusion: { in: [true, false] }

[【Rails】modelでboolean型の値をvalidationしたい。【ActiveRecord】 \#Rails \- Qiita](https://qiita.com/mktakuya/items/a13c2175f0f0d9871038)