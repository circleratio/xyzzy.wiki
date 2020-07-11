# 目次
* [文字入力](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%96%87%E5%AD%97%E5%85%A5%E5%8A%9B)
	* [バッファ内で入力プロンプト](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E5%86%85%E3%81%A7%E5%85%A5%E5%8A%9B%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88)
	* [ミニバッファで入力](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E5%85%A5%E5%8A%9B)
	* [ミニバッファで補完入力+履歴管理をする(デフォルトの履歴に間借り)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E8%A3%9C%E5%AE%8C%E5%85%A5%E5%8A%9B+%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E3%82%92%E3%81%99%E3%82%8B(%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E5%B1%A5%E6%AD%B4%E3%81%AB%E9%96%93%E5%80%9F%E3%82%8A))
	* [ミニバッファで補完入力+履歴管理をする(履歴管理用の変数を定義する)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E8%A3%9C%E5%AE%8C%E5%85%A5%E5%8A%9B+%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E3%82%92%E3%81%99%E3%82%8B(%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E7%94%A8%E3%81%AE%E5%A4%89%E6%95%B0%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B))
* [ダイアログ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0)
	* [ダイアログでのボタン選択を case で場合分け](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0%E3%81%A7%E3%81%AE%E3%83%9C%E3%82%BF%E3%83%B3%E9%81%B8%E6%8A%9E%E3%82%92-case-%E3%81%A7%E5%A0%B4%E5%90%88%E5%88%86%E3%81%91)
	* [対話的な Yes/No の問い合わせ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E5%AF%BE%E8%A9%B1%E7%9A%84%E3%81%AA-yes%2Fno-%E3%81%AE%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B)
	* [情報ダイアログを表示](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%83%85%E5%A0%B1%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0%E3%82%92%E8%A1%A8%E7%A4%BA)
* [ポップアップ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97)
	* [ポップアップリストを呼び出す](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%83%AA%E3%82%B9%E3%83%88%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99)
	* [文字列のポップアップ表示](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%96%87%E5%AD%97%E5%88%97%E3%81%AE%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E8%A1%A8%E7%A4%BA)
文字入力バッファ内で入力プロンプトミニバッファで入力ミニバッファで補完入力履歴管理をするデフォルトの履歴に間借りミニバッファで補完入力履歴管理をする履歴管理用の変数を定義するダイアログダイアログでのボタン選択を-case-で場合分け対話的な-yesno-の問い合わせ情報ダイアログを表示ポップアップポップアップリストを呼び出す文字列のポップアップ表示# 目次
* [文字入力](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%96%87%E5%AD%97%E5%85%A5%E5%8A%9B)
	* [バッファ内で入力プロンプト](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E5%86%85%E3%81%A7%E5%85%A5%E5%8A%9B%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88)
	* [ミニバッファで入力](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E5%85%A5%E5%8A%9B)
	* [ミニバッファで補完入力+履歴管理をする(デフォルトの履歴に間借り)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E8%A3%9C%E5%AE%8C%E5%85%A5%E5%8A%9B%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E3%82%92%E3%81%99%E3%82%8B%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E5%B1%A5%E6%AD%B4%E3%81%AB%E9%96%93%E5%80%9F%E3%82%8A)
	* [ミニバッファで補完入力+履歴管理をする(履歴管理用の変数を定義する)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9F%E3%83%8B%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%81%A7%E8%A3%9C%E5%AE%8C%E5%85%A5%E5%8A%9B%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E3%82%92%E3%81%99%E3%82%8B%E5%B1%A5%E6%AD%B4%E7%AE%A1%E7%90%86%E7%94%A8%E3%81%AE%E5%A4%89%E6%95%B0%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B)
* [ダイアログ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0)
	* [ダイアログでのボタン選択を case で場合分け](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0%E3%81%A7%E3%81%AE%E3%83%9C%E3%82%BF%E3%83%B3%E9%81%B8%E6%8A%9E%E3%82%92-case-%E3%81%A7%E5%A0%B4%E5%90%88%E5%88%86%E3%81%91)
	* [対話的な Yes/No の問い合わせ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E5%AF%BE%E8%A9%B1%E7%9A%84%E3%81%AA-yesno-%E3%81%AE%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B)
	* [情報ダイアログを表示](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%83%85%E5%A0%B1%E3%83%80%E3%82%A4%E3%82%A2%E3%83%AD%E3%82%B0%E3%82%92%E8%A1%A8%E7%A4%BA)
* [ポップアップ](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97)
	* [ポップアップリストを呼び出す](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%83%AA%E3%82%B9%E3%83%88%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99)
	* [文字列のポップアップ表示](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(GUI)#%E6%96%87%E5%AD%97%E5%88%97%E3%81%AE%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E8%A1%A8%E7%A4%BA)

# 文字入力
## バッファ内で入力プロンプト
```
(defvar *prompt* "> ")

(defun eval-line ()
  (interactive)
  (if (save-excursion
	(goto-bol)
	(looking-at (concat "^ *" *prompt*)))
      (let ((cmd (buffer-substring (match-end 0)
				   (progn
				     (goto-eol)
				     (point)))))
	(insert (concat "\n"
			(eval-cmd cmd)))))
  (insert (concat "\n" *prompt*)))

(defun eval-cmd (cmd) ; 実際に使うときは書き換えること!
  cmd)
```

## ミニバッファで入力
```
(defun minibuf-prompt (prompt display-as-password)
  (let ((ans ""))
    (loop
      (minibuffer-prompt (concat prompt
				 (if display-as-password
				     (substitute-string ans "." ".")
				   ans)))
      (let ((c (read-char *keyboard*)))
	(case c
	  ((#\RET #\C-j) (return ans))
	  ((#\C-h #\C-?) (if (> (length ans) 0)
			     (setq ans (subseq ans 0 (1- (length ans))))))
	  (#\C-g (quit))
	  (t (setq ans (format nil "~A~C" ans c))))))))

(minibuf-prompt "test:" t)
```

## ミニバッファで補完入力+履歴管理をする(デフォルトの履歴に間借り)
```
(setq foo-history '("abc" "def" "ghi"))
=> ("abc" "def" "ghi")

(defun foo ()
  (interactive)
  (list
   (let ((*minibuffer-default-history* foo-history))
     (prog1
	 (completing-read
	  "foo: "
	  '("foo" "bar" "baz")
	  :must-match nil
	  :case-fold t)
       (setq foo-history *minibuffer-default-history*)))))
```

## ミニバッファで補完入力+履歴管理をする(履歴管理用の変数を定義する)
```
(setq *test-history* '("history1" "history2" "history3"))
=> ("history1" "history2" "history3")

(setf (get 'test-minibuf 'ed::minibuffer-history-variable) '*test-history*)
=> *test-history*

(defun test-minibuf ()
  (interactive)
  (completing-read "cmd: "
		   '("cmd1" "cmd2" cmd3 cmd4)
		   :case-fold t
		   :default "default"
		   :history 'test-minibuf
		   :must-match nil))
```
変数の定義に setq  でなく define-history-variable を使うと、xyzzy の終了時にファイルに履歴を保存してくれるようになる。

# ダイアログ
## ダイアログでのボタン選択を case で場合分け
```
(case (message-box "Are you ready?" nil
		   '(:yes-no-cancel :question :button1))
  (:yes "yes")
  (:no "no")
  (:cancel "cancel")
  (t "Not to be reached"))
=> "yes"
```

## 対話的な Yes/No の問い合わせ
```
(yes-or-no-p "yes or no?")
=> t
```

## 情報ダイアログを表示
```
(msgbox "buf: ~A" (selected-buffer))
=> :ok
```

# ポップアップ
## ポップアップリストを呼び出す
```
(defun func ()
  (popup-list
   '("123" "abc" "xyz")
   #'(lambda (x) (msgbox "\"~A\" selected" x))))
```

## 文字列のポップアップ表示
ツールチップ風の表示。
```
(popup-string "test!" (point) 1)
```
最後の引数(表示時間)は省略可。
