# 目次
* [リストの集計](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E9%9B%86%E8%A8%88)#%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E9%9B%86%E8%A8%88)
	* [リストに含まれる要素の数を数える](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E9%9B%86%E8%A8%88)#%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AB%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E8%A6%81%E7%B4%A0%E3%81%AE%E6%95%B0%E3%82%92%E6%95%B0%E3%81%88%E3%82%8B)

# リストの集計

## リストに含まれる要素の数を数える
```
(defun take-head (n lst)
  (if (= n 0) nil
    (cons (car lst) (take-head (1- n) (cdr lst)))))

(defun count (num lst)
  (setf (nth (- num 1) lst) (+ (nth (- num 1) lst) 1))
  lst)

(defun count-list (lst result)
  (if (= (length lst) 0) result
    (count-list (cdr lst) (count (car lst) result))))

(count-list '(1 2 3 3 2 1 1 2) '(0 0 0))
=> (3 3 2)
```
