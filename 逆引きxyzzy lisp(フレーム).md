# 目次
* [フレームを作成する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0)#%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
* [フレームを削除する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0)#%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
* [フレームの名前を変更する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0)#%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%81%AE%E5%90%8D%E5%89%8D%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [フレームを検索する](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0)#%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%82%92%E6%A4%9C%E7%B4%A2%E3%81%99%E3%82%8B)
* [カレントのフレームを調べる](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0)#%E3%82%AB%E3%83%AC%E3%83%B3%E3%83%88%E3%81%AE%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%82%92%E8%AA%BF%E3%81%B9%E3%82%8B)

# フレームを作成する
```
(setq frame (new-pseudo-frame "frame test"))
=> #S(editor::pseudo-frame name "frame test" winconf nil save-p nil selected-fn nil deleted-fn nil)
```

# フレームを削除する
```
(delete-pseudo-frame frame)
=> t

(delete-all-pseudo-frames t)
=> t
```

# フレームの名前を変更する
一度選択してから変更する必要がある。
```
(select-pseudo-frame frame)
=> nil

(rename-pseudo-frame "renamed")
=> "renamed"
```

# フレームを検索する
```
(find-pseudo-frame "renamed")
=> #S(editor::pseudo-frame name "renamed" winconf nil save-p nil selected-fn nil deleted-fn nil)
```

# カレントのフレームを調べる
```
(selected-pseudo-frame)
=> #S(editor::pseudo-frame name "renamed" winconf nil save-p nil selected-fn nil deleted-fn nil)
```
