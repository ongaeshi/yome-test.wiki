# 6を返すRubyスクリプト
シンプルなRubyスクリプトの書き方を紹介します。

## main.rb
 
メインから呼ばれる関数
 
```ruby
def func(num)
  1 + num    # 1 + num(5)なので今回は6が返る
end
```
 
メイン関数

```ruby
def main
  func(5)  # 引数5を渡す
end
```

main関数の呼び出し

```ruby
main
```

