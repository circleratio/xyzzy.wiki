# 目次
* [スペシャル変数](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E3%82%B9%E3%83%9A%E3%82%B7%E3%83%A3%E3%83%AB%E5%A4%89%E6%95%B0)
* [定数](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E5%AE%9A%E6%95%B0)
* [構造体](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93)
	* [構造体を定義する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B)
	* [構造体データを作成する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
	* [構造体データの読み書き(スロットの読み書き)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%AA%AD%E3%81%BF%E6%9B%B8%E3%81%8D%E3%82%B9%E3%83%AD%E3%83%83%E3%83%88%E3%81%AE%E8%AA%AD%E3%81%BF%E6%9B%B8%E3%81%8D)
	* [構造体データのコピー](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%B3%E3%83%94%E3%83%BC)
	* [構造体の比較](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E6%A7%8B%E9%80%A0%E4%BD%93%E3%81%AE%E6%AF%94%E8%BC%83)
* [変数，関数の一覧を取得する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%83%BC%E3%82%BF%E5%9E%8B)#%E5%A4%89%E6%95%B0%E9%96%A2%E6%95%B0%E3%81%AE%E4%B8%80%E8%A6%A7%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)

# スペシャル変数
```
(defvar x 10 "test")
=> x

x
=> 10

(symbol-plist 'x)
=> (lisp::variable-documentation "test")

(defun get-x ()
  x)
=>get-x

(get-x)
=> 10
```

スペシャル変数はダイナミックスコープになるので注意。
```
(let ((x 100))
  (get-x))
=> 100
```

# 定数
スペシャル変数の一種。
```
(defconstant *const* 100)
=> *const*

(setq *const* 10)
=> 定数は変更できません: *const*
```

# 構造体
Common Lisp の構造体は、データ型だけでなく、コンストラクタやアクセス関数も自動的に生成する。

## 構造体を定義する
```
(defstruct struct-test
  (a 10)
  (b 20)
  c)
=> #<structure-definition: struct-test>
```

defstruct はデータ型の定義と必要な関数の定義を行うが、実際にデータを生成するわけではないので注意。

## 構造体データを作成する
```
(setq mst (make-struct-test))
=> #S(struct-test a 10 b 20 c nil)

(setq mst (make-struct-test :a 0 :b 1 :c 2 ))
=> #S(struct-test a 0 b 1 c 2)
```

## 構造体データの読み書き(スロットの読み書き)
```
(struct-test-a mst)
=> 0

(setf (struct-test-a mst) -1)
=> -1

(struct-test-a mst)
=> -1
```

## 構造体データのコピー
```
(setq mst2 (copy-struct-test mst))
=> #S(struct-test a -1 b 1 c 2)
```

## 構造体の比較
```
(setq mst1 (make-struct-test :a 0 :b 1 :c 2 ))
=> #S(struct-test a 0 b 1 c 2)

(setq mst2 (make-struct-test :a 0 :b 1 :c 2 ))
=> #S(struct-test a 0 b 1 c 2)

(eql mst1 mst2)
=>nil

(equal mst1 mst2)
=> nil

(equalp mst1 mst2)
=> t
```

# 変数，関数の一覧を取得する
```
(defun print-symbol (sym)
  (when (or (fboundp sym) (boundp sym))
    (insert "\n")
    (insert (format nil "~A ~A ~S"
		    (if (fboundp sym) "関数" "   ")
		    (if (boundp sym) "変数" "   ")
		    sym))))
(do-symbols (i)
  (print-symbol i))
```
