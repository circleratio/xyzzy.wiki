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
