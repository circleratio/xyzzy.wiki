# 目次
* [URLの取得](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(HTTP)#url%E3%81%AE%E5%8F%96%E5%BE%97)
* [URLエンコード/デコードする](https://github.com/circleratio/xyzzy/wiki/%E9%80%86%E5%BC%95%E3%81%8Dxyzzy-lisp(HTTP)#url%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%83%87%E3%82%B3%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B)

# URLの取得
```
(with-open-stream (stream (connect "www.yahoo.co.jp" "https" :ssl t))
  (format stream "GET / HTTP/1.1\n")
  (format stream "Host: www.yahoo.co.jp\n")
  (format stream "Connection: close\n")
  (format stream "\n")
  (let (line)
    (while (setq line (read-line stream nil))
      (insert line "\n"))))
```
リファレンスに載っている例をそのまま入力すると返ってこない．
HTTP1.1ではデフォルトで keep-aliveが有効であるため．
したがって，Connection: close を追加してやる．

# URLエンコード/デコードする
標準では Shift_JIS としてエンコードする．
UTF-8N あたりにしておくのがよいように思う．
```
(si:www-url-encode (map-internal-to-utf-8 "あいうえお"))
=> "%E3%81%82%E3%81%84%E3%81%86%E3%81%88%E3%81%8A"

(map-utf-8-to-internal (si:www-url-decode "%E3%81%82%E3%81%84%E3%81%86%E3%81%88%E3%81%8A"))
=> "あいうえお"
```

