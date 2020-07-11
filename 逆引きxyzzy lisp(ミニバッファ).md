# 目次
* [ミニバッファでパスワード入力](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E3%83%91%E3%82%B9%E3%83%AF%E3%83%BC%E3%83%89%E5%85%A5%E5%8A%9B)

# ミニバッファでパスワード入力
```
(defun minibuffer-input-password (prompt)
  (interactive)
  (let ((ans ""))
    (loop
      (minibuffer-prompt (concat prompt (repeat-string "." (length ans))))
      (let ((c (read-char *keyboard*)))
	(case c
	  (#\RET (return ans))
	  (#\C-g (quit))
	  (#\C-h (setq ans (subseq ans 0 (- (length ans) 1))))
	  (t (setq ans (format nil "~a~c" ans c))))))))
```
