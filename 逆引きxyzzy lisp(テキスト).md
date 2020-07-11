# 目次
* [テキストに属性を設定する(色、書体など)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)#%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%81%AB%E5%B1%9E%E6%80%A7%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B%E8%89%B2%E6%9B%B8%E4%BD%93%E3%81%AA%E3%81%A9)
	* [設定、変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)#%E8%A8%AD%E5%AE%9A%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
	* [属性を調べる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)#%E5%B1%9E%E6%80%A7%E3%82%92%E8%AA%BF%E3%81%B9%E3%82%8B)
	* [削除する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)#%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
	* [指定した正規表現にマッチした部分に色を付ける](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)#%E6%8C%87%E5%AE%9A%E3%81%97%E3%81%9F%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E9%83%A8%E5%88%86%E3%81%AB%E8%89%B2%E3%82%92%E4%BB%98%E3%81%91%E3%82%8B)

# テキストに属性を設定する(色、書体など)
## 設定、変更する
```
(set-text-attribute 1 10 'attr1 :bold t)
=> t

(modify-text-attributes 'attr1 :foreground 1 :strike-out t :underline t)
=> t
```

## 属性を調べる
list-text-attributes の結果は set-text-attributes に apply させることができる。
```
(list-text-attributes)
=> ((1 10 attr1 :foreground 1 :underline t :strike-out t))

(find-text-attribute-point 5)
=> 1
   10
   attr1
   1
   nil
   nil
   t
   t
   nil
   nil
```

## 削除する
```
(delete-text-attributes 'attr1)
=> t

(delete-text-attribute-point 5)
=> nil

(clear-all-text-attributes)
=> t
```
## 指定した正規表現にマッチした部分に色を付ける
```
(defun highlight-pattern (regexp color)
  (interactive)
  (delete-text-attributes 'all)
  (goto-char (point-min))
  (while (scan-buffer regexp :regexp t)
    (let ((from (point))
          (to (+ (point) (length (match-string 0)))))
      (set-text-attribute from to 'all :foreground color :bold t))
    (forward-char)))

(highlight-pattern ":[a-z]+" 4)
```
