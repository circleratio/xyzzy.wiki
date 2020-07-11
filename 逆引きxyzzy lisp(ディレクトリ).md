# 目次
* [ディレクトリの作成](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90)
* [中身が空でないディレクトリを削除する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E4%B8%AD%E8%BA%AB%E3%81%8C%E7%A9%BA%E3%81%A7%E3%81%AA%E3%81%84%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
* [ディレクトリ名を変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%90%8D%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [ディレクトリの詳細情報を得る](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%82%92%E5%BE%97%E3%82%8B)
* [ディレクトリのファイルモードを変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%A2%E3%83%BC%E3%83%89%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [ディレクトリの所有者とグループを変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E6%89%80%E6%9C%89%E8%80%85%E3%81%A8%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [ディレクトリの最終アクセス時刻と最終更新日時を変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E6%9C%80%E7%B5%82%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E6%99%82%E5%88%BB%E3%81%A8%E6%9C%80%E7%B5%82%E6%9B%B4%E6%96%B0%E6%97%A5%E6%99%82%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [カレントディレクトリの取得と変更](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%82%AB%E3%83%AC%E3%83%B3%E3%83%88%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%8F%96%E5%BE%97%E3%81%A8%E5%A4%89%E6%9B%B4)
* [ディレクトリ内のファイル名を得る](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%82%92%E5%BE%97%E3%82%8B)
* [ディレクトリ内のファイル名のソート(大文字・小文字の区別あり)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%81%AE%E3%82%BD%E3%83%BC%E3%83%88%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97%E3%81%AE%E5%8C%BA%E5%88%A5%E3%81%82%E3%82%8A)
* [ディレクトリ内のファイル名のソート(大文字・小文字の区別なし)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%81%AE%E3%82%BD%E3%83%BC%E3%83%88%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97%E3%81%AE%E5%8C%BA%E5%88%A5%E3%81%AA%E3%81%97)
* [ディレクトリかどうかを確認する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%8B%E3%81%A9%E3%81%86%E3%81%8B%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B)
* [ワイルドカードにマッチした全ファイルに対して処理を行う](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%AF%E3%82%A4%E3%83%AB%E3%83%89%E3%82%AB%E3%83%BC%E3%83%89%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E5%85%A8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)
* [ディレクトリ内の全ファイルに対して処理を行う](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E3%81%AE%E5%85%A8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)
* [ディレクトリ内の全ファイルに対して処理を行う](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E3%81%AE%E5%85%A8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)

# ディレクトリの作成
```
(create-directory "c:/temp/test")
=> t
```
ディレクトリは再帰的に作ることができる．
すなわち，"c:/temp" が空ディレクトリの状態から
```
(create-directory "c:/temp/test/test2/test3")
```
を実行しても問題なくディレクトリを作成できる．

# 中身が空でないディレクトリを削除する
```
(delete-directory "c:/temp/test")
=> t
```

# ディレクトリ名を変更する
[ファイル名を変更する|逆引きxyzzy lisp(ファイルアクセス)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)#%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)に同じ．

# ディレクトリの詳細情報を得る
[ファイルの詳細情報を取得する|逆引きxyzzy lisp(ファイルアクセス)](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)#%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)に同じ．

# ディレクトリのファイルモードを変更する
できない．

# ディレクトリの所有者とグループを変更する
できない．

# ディレクトリの最終アクセス時刻と最終更新日時を変更する
```
(set-file-write-time "c:/temp/test2" (get-universal-time))
=> t
```

# カレントディレクトリの取得と変更
xyzzyはバッファごとに作業ディレクトリを持つ．
```
(default-directory)
=> "C:/usr/xyzzy/"

(cd "..")
=> t
(default-directory)
=> "C:/usr/"
```

# ディレクトリ内のファイル名を得る
directory関数を使う．
```
(directory "c:/temp")
=> ("test.txt" "testib2c.log")

(directory "c:/temp" :file-info t)
=> (("test.txt" 32 3506167444 9 nil) ("testib2c.log" 32 3506168144 0 nil))

(directory "c:/temp/*.log" :wile t)
=> ("testib2c.log")
```
指示できるオプションは以下の通り．
- **absolute**: 結果をフルパスで取得する．
- **recursive**: サブディレクトリを検索する．
- **depth**: recursive指定時の再帰の深さ．
- **wild**: ワイルドカード指定．リストも可．
- **file-only**: ファイルのみ検索．
- **directory-only**: ディレクトリのみ検索．
- **show-dots**: ディレクトリとして "./" と "../" を加える．
- **count**: 表示されるファイルの個数を制限する．
- **callback**: 見つかったファイルを引数にして funcall する．
- **file-info**: ファイル属性を取得する．get-file-info で得られるものと同じ．

# ディレクトリ内のファイル名のソート(大文字・小文字の区別あり)
```
(sort (directory "c:/cygwin") #'string<)
=> ("Cygwin.bat" "Cygwin.ico" "bin/" "cygdrive/" "dev/" "etc/" "home/" "lib/" "tmp/" "usr/" "var/")
```

# ディレクトリ内のファイル名のソート(大文字・小文字の区別なし)
```
(sort (directory "c:/cygwin") #'string-lessp)
=> ("bin/" "cygdrive/" "Cygwin.bat" "Cygwin.ico" "dev/" "etc/" "home/" "lib/" "tmp/" "usr/" "var/")
```

# ディレクトリかどうかを確認する
```
(file-directory-p "c:/temp")
=> t
```

# ワイルドカードにマッチした全ファイルに対して処理を行う
```
(defun action-match (path action)
  (let ((dir (directory-namestring path)))
    (mapcar (lambda (f)
	      (let ((p (concat dir f)))
		(if (file-directory-p p)
		    nil
		  (funcall action p))))
	    (directory path))))
=> action-match

(action-match "c:/cygwin/cyg*" 'print)
=> "c:/cygwin/Cygwin.bat" 
   "c:/cygwin/Cygwin.ico" 
   (nil "c:/cygwin/Cygwin.bat" "c:/cygwin/Cygwin.ico")
```

# ディレクトリ内の全ファイルに対して処理を行う
「ワイルドカードにマッチした全ファイルに対して処理を行う」で定義した action-match 関数を使う。
```
(action-match "c:/cygwin/*" 'print)
```

# ディレクトリ内の全ファイルに対して処理を行う
Common Lisp のパス名では "**" という表現で任意の数のディレクトリにマッチさせることができる…はずが、xyzzy では動かない様子。

そこで次のようにする。
```
(defun action-match-recur (path action)
  (mapcar (lambda (f)
	    (let ((p (concat path f)))
	      (if (file-directory-p p)
		  (action-match-recur p action)
		(funcall action p))))
	  (directory path)))
=> action-match-recur

(action-match-recur "c:/cygwin/home/" 'print)
```
