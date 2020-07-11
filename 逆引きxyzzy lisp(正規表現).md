# 目次
* [マッチ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%9E%E3%83%83%E3%83%81)
	* [バッファを正規表現とマッチさせる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%82%92%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%A8%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B)
	* [文字列を正規表現とマッチさせる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%A8%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B)
	* [現在のカーソル位置でマッチさせる(前方にマッチ)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E7%8F%BE%E5%9C%A8%E3%81%AE%E3%82%AB%E3%83%BC%E3%82%BD%E3%83%AB%E4%BD%8D%E7%BD%AE%E3%81%A7%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B%E5%89%8D%E6%96%B9%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81)
	* [現在のカーソル位置でマッチさせる(後方にマッチ)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E7%8F%BE%E5%9C%A8%E3%81%AE%E3%82%AB%E3%83%BC%E3%82%BD%E3%83%AB%E4%BD%8D%E7%BD%AE%E3%81%A7%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B%E5%BE%8C%E6%96%B9%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81)
	* [マッチした文字列を取り出す](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99)
	* [マッチした範囲を取得する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E7%AF%84%E5%9B%B2%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)
	* [検索結果の保存，復元](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%A4%9C%E7%B4%A2%E7%B5%90%E6%9E%9C%E3%81%AE%E4%BF%9D%E5%AD%98%E5%BE%A9%E5%85%83)
	* [繰り返し文字とマッチさせる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%97%E6%96%87%E5%AD%97%E3%81%A8%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B)
	* [数字だけ、アルファベットだけとマッチさせる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%95%B0%E5%AD%97%E3%81%A0%E3%81%91%E3%82%A2%E3%83%AB%E3%83%95%E3%82%A1%E3%83%99%E3%83%83%E3%83%88%E3%81%A0%E3%81%91%E3%81%A8%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B)
	* [改行コードを含む文字列にマッチさせる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%94%B9%E8%A1%8C%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E5%90%AB%E3%82%80%E6%96%87%E5%AD%97%E5%88%97%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%95%E3%81%9B%E3%82%8B)
	* [n番目のマッチを見つける](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#n%E7%95%AA%E7%9B%AE%E3%81%AE%E3%83%9E%E3%83%83%E3%83%81%E3%82%92%E8%A6%8B%E3%81%A4%E3%81%91%E3%82%8B)
* [置換](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E7%BD%AE%E6%8F%9B)
	* [正規表現を使ってバッファ中の文字列を置き換える](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E4%B8%AD%E3%81%AE%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E7%BD%AE%E3%81%8D%E6%8F%9B%E3%81%88%E3%82%8B)
	* [検索にマッチしたバッファ中の文字列を別の文字列で置換する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%A4%9C%E7%B4%A2%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E4%B8%AD%E3%81%AE%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E5%88%A5%E3%81%AE%E6%96%87%E5%AD%97%E5%88%97%E3%81%A7%E7%BD%AE%E6%8F%9B%E3%81%99%E3%82%8B)
* [分割](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E5%88%86%E5%89%B2)
	* [パターンで区切られたレコードを読む](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A7%E5%8C%BA%E5%88%87%E3%82%89%E3%82%8C%E3%81%9F%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E8%AA%AD%E3%82%80)
	* [マッチした文字列を全て抜き出してリストへ格納する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E5%85%A8%E3%81%A6%E6%8A%9C%E3%81%8D%E5%87%BA%E3%81%97%E3%81%A6%E3%83%AA%E3%82%B9%E3%83%88%E3%81%B8%E6%A0%BC%E7%B4%8D%E3%81%99%E3%82%8B)
* [バッファ処理](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E5%87%A6%E7%90%86)
	* [バッファ内の特定のパターンに対して処理を行う](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E5%86%85%E3%81%AE%E7%89%B9%E5%AE%9A%E3%81%AE%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)
* [正規表現をコンパイルする](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%82%92%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E3%81%99%E3%82%8B)
* [正規表現に含まれるメタ文字をエスケープする](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%AB%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E3%83%A1%E3%82%BF%E6%96%87%E5%AD%97%E3%82%92%E3%82%A8%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%97%E3%81%99%E3%82%8B)

# マッチ
## バッファを正規表現とマッチさせる
```
(scan-buffer "[a-z]\\{3\\}" :regexp t)
=> nil
```

オプション指示をしなければ、現在のカーソル位置からバッファ末尾までを前方に検索する。

## 文字列を正規表現とマッチさせる
```
(string-match "a.c" "-abc")
=> 1
```
Common Lisp にはない関数．

## 現在のカーソル位置でマッチさせる(前方にマッチ)
```
(defun lookup (regexp)
  (interactive "sRegxep: ")
  (if (looking-at regexp)
      (message "found")
    (message "not found")))
```

## 現在のカーソル位置でマッチさせる(後方にマッチ)
```
(defun lookup-backward (regexp)
  (interactive "sRegxep: ")
  (save-excursion
    (save-restriction
      (narrow-to-region (point-min) (point))
      (goto-char (point-min))
      (if (scan-buffer (format nil "~A\\'" regexp)
		       :regexp t :case-fold nil)
	  (message "found")
	(message "not found")))))
```

## マッチした文字列を取り出す
バッファの場合も文字列の場合も同じ。
```
(scan-buffer "[a-z]+" :regexp t)
=> t

(match-string 0)
=> "abc"
```

## マッチした範囲を取得する
バッファの場合も文字列の場合も同じ。
```
(scan-buffer "[a-z]+" :regexp t)
=> t

(match-beginning 0)
=> 142

(match-end 0)
=> 147
```

## 検索結果の保存，復元
scan-buffer で検索を行った時点の状態を保持できる．
復元を行った後には，match-string, match-beginning, match-end, replace-match を使える． 

これにより，複数の検索結果を使った処理を楽に書ける．
```
(scan-buffer "[a-z]+" :regexp t)
=> t

(setq md (match-data))
=> #(38 39 nil nil nil nil nil nil nil nil nil nil nil nil nil nil nil nil nil nil nil)

(store-match-data md)
=> t
```

## 繰り返し文字とマッチさせる
メタ文字の *, +, ? を使う。

"*" は直前の正規表現の 0 回以上の繰り返しにマッチする。
```
(string-match  "a*c" "abc") => 2
(string-match  "a*c" "ac") => 0
(string-match "a*c" "aaaaaac") => 0
(string-match  "a*c" "c") => 0
(string-match "a*c" "abcccccc") => 2
(string-match "a*c" "abd") => nil
```

"+" は直前の正規表現の 1 回以上の繰り返しにマッチする。
```
(string-match  "a+c" "abc") => nil
(string-match  "a+c" "ac") => 0
(string-match "a+c" "aaaaaac") => 0
(string-match  "a+c" "c") => nil
(string-match "a+c" "abcccccc") => nil
(string-match "a+c" "abd") => nil
```

"?" は直前の正規表現の 0回または 1 回の繰り返しにマッチする。
```
(string-match  "a?c" "abc") => 2
(string-match  "a?c" "ac") => 0
(string-match "a?c" "aaaaaac") => 5
(string-match  "a?c" "c") => 0
(string-match "a?c" "abcccccc") => 2
(string-match "a?c" "abd") => nil
```

## 数字だけ、アルファベットだけとマッチさせる
文字クラスを使う。

```
(string-match "[0-9]" "a") => nil
(string-match "[0-9]" "1") => 0

(string-match "[A-Z]" "M") => 0
(string-match "[A-Z]" "8") => nil
```

[]内で ^ を使うと、「それ以外」を表現できる。
```
(string-match "[^0-9]" "1") => nil
(string-match "[^A-Z]" "M") => nil
```

## 改行コードを含む文字列にマッチさせる
.は「改行文字を除く任意の1文字にマッチ」なので注意。
グルーピングを使うとよい。

```
(string-match "abc.*xyz" "abcdefg\nvwxyz") => nil

(string-match "abc\\(.\\|\n\\)*xyz" "abcdefg\nvwxyz") => 0

(match-string 0)
=> "abcdefg
   vwxyz"
```

## n番目のマッチを見つける
正規表現のグルーピングと match-string を使う。

match-string の引数は次のような意味を持つ。
:0: 正規表現に一致する文字列
:1-9:正規表現中のn番目のカッコに対応する文字列
```
(string-match "1\\(.\\)3\\(.\\)5\\(.\\)" "123456") => 0

(match-string 0) => "123456"
(match-string 1) => "2"
(match-string 2) => "4"
(match-string 3) => "6"

(string-match "\\([a-z]+\\),\\([0-9-]+\\),\\([^ ]+\\)" "tf,000-111-2222,Japan") => 0
(match-string 1) => "tf"
(match-string 2) => "000-111-2222"
(match-string 3) => "Japan"
```

# 置換
## 正規表現を使ってバッファ中の文字列を置き換える
```
(replace-buffer "[a-z]\\{3\\}" "OK" :regexp t)
=> 1
```

## 検索にマッチしたバッファ中の文字列を別の文字列で置換する
```
(scan-buffer "[a-z]+" :regexp t)
=> t

(replace-match "xyz")
=> t
```

# 分割
## パターンで区切られたレコードを読む
```
(split-string "a,b,c/d" "[,/]")
=> ("a" "b" "c" "d")
```

## マッチした文字列を全て抜き出してリストへ格納する
```
(defun string-scan (regexp str)
  (if (string-match regexp str)
      (cons (subseq str (match-beginning 0) (match-end 0))
	    (string-scan regexp (subseq str (match-end 0) (length str))))
    nil))

(string-scan "\\([^ ]+\\):\\([0-9-]+\\)" "inu:000-111-2222 saru:111-222-3333 gomi kiji:222-333-4444")
=> ("inu:000-111-2222" "saru:111-222-3333" "kiji:222-333-4444")
```

# バッファ処理
## バッファ内の特定のパターンに対して処理を行う
```
(defun process-pattern (str)
  (interactive "sPattern: ")
  (goto-char (point-min))
  (while (scan-buffer str :regexp t)
    (msgbox "~A:~A" (point) (match-string 0))
    (forward-char)))
```

次の書き方ではうまく動作しない．

scan-buffer に no-dup を指示すると「ポイントの次の位置」を基点にするため，バッファ先頭にあるパターンにはマッチしないため．
```
(defun process-pattern (str)
  (interactive "sPattern: ")
  (goto-char (point-min))
  (while (scan-buffer "aaa" :no-dup t :regexp t)
    (msgbox "~A:~A" (point) (match-string 0))))
```

# 正規表現をコンパイルする
あまり効果はないので，よほどのことがない限り，使う必要なし．
```
(scan-buffer (compile-regexp "[a-z]+") :regexp t)
=> t
```

# 正規表現に含まれるメタ文字をエスケープする
```
(regexp-quote "[abc](defg)*+")
=> "\\[abc](defg)\\*\\+"
```
