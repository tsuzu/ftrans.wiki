# ftrans
- できるだけ手軽にファイルを転送するためのコマンドラインツールです。

# 特徴
- P2Pを利用しているため即時かつ高速な転送が可能
- シングル&スタティックリンクバイナリ
- バイナリを落としてくるだけで即利用可能
- 純粋なGo言語
- ホスト環境から仮想マシンや、PCからVPSなどへの設定ファイル等の転送に便利

# インストール
[Releases](https://github.com/cs3238-tsuzu/ftrans/releases)から最新のバイナリをダウンロードするか、goがインストールされている場合はgo getでインストール可能です

# 使い方
Tagsからリンクをコピーして、
```
curl -sSL [link to binary] > ftrans  # Windowsではftrans.exe
chmod +x ftrans
```

一方のコンピュータ上で
```
$ ftrans send .vimrc ~/.ssh/id_rsa.pub portrait.jpg
20XX/XX/XX XX:XX:XX Your password: password
```

他方のコンピュータで
```
$ ftrans rec -p password
```

とするだけで転送が可能です。  
"-p"オプションを利用すれば任意のパスワードを設定できます。
***※パスワードを自分で設定した場合は他人にわからないものにしてください。***

# ロードマップ
- シグナリングサーバ経由でのE2EEを可能にし、より安全なファイル転送のサポート
    - これによりMITM攻撃のリスクが大幅に軽減され安全な通信が可能になります。
- パスワードの自動生成
    - 人間がランダムなパスワードを考えようとしても完全なランダムとはなり得ないため自動生成を利用可能にしセキュリティを向上します。

# 自前シグナリングサーバ 
`ftrans --mode server`で起動するとシグナリングサーバが起動します。環境変数LISTEN(デフォルト :80)でListenするので<span>ws&#58;//your.address/ws</span>のようにftransの-sigオプションに渡してください。  
HTTPSは未実装のためリバースプロキシ等を利用して行うようにしてください。([traefik](https://traefik.io)オススメです)

# ftrans -h
```
Usage of ftrans:
  ftrans [options] password [file paths...]
  If no path is passed, this runs as a reciever.

  To launch a signaling server: ftrans --mode server

  -mode string
        Server(signaling server) or client(sender or receiver) (default "client")
  -sig string
        Signaling server address (default "wss://ftrans.cs3238.com/ws")
  -stun string
        STUN server addresses(split with ',') (default "stun.l.google.com:19302")
  -v    Show version
```

# Q&A
- Q. 多段NAT構成になっていて接続できない。
- A. 基本的にはその場合利用できませんが、LAN内部にSTUNサーバを設置することで利用できるようになる場合があります。