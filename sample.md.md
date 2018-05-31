# 6を返すRubyスクリプト
シンプルなRubyスクリプトの書き方を紹介します。

## main.rb
main関数の呼び出し

```ruby
main
```

メイン関数

```ruby
def main
  puts func(5)  # func5の結果を出力
end
```
 
メインから呼ばれる関数
 
```ruby
def func(num)
  1 + num    # 1 + num(5)なので今回は6が返る
end
```
 
