# 注意事項

進めたところまで追記すること

## インストール
1号はぼくが去年組んでた奴の上に立ててありますが,　新しいのは
http://www.finnie.org/software/raspberrypi/ubuntu-rpi3/ubuntu-16.04-preinstalled-server-armhf+raspi3.img.xz
からおとしてきます. (教科書と同じです)

Wi-fiがつながらなくて死ぬほど不便するので, 
https://github.com/ryuichiueda/raspimouse_book_ubuntu_init/blob/master/after_os_install.bash
にてパッチを当てます。(でもすぐにはつながらないはずですから, 下の設定をしないんとストレス死待ったなしです

iwconfigを行い, wlan0/1が出現していれば勝ちです.
そうでない場合, 現状使ってるethとの競合が考えられるので, オフライン作業に切り替えて,
sudo ifdown eth0 などで対処し, wpa ないし Network-Managerとかの auto eth を無効化

sudo vi /etc/systemd/system/network-online.target.wants/networking.service
内部のタイムアウト設定を見直す(明らかに5minはかったるい)

### パッチ後
英語キーになれてないひとは日本語化
105キーを選び日本語化

sudo が ubuntu ユーザーにアソシエートされてないので
/etc/hosts
127.0.1.1    おなまえ
を設定

http://404-notfound.jp/archives/374#more-374
これを見ながら, 

/etc/wpa_supplicant/wpa_supplicant.conf
と
/etc/network/interfaces
を
記入(はっきり行ってこのコンソールのフォントは見づらいのでよく誤打を見逃します, 最後にここを8回見なおしてね)

再起動して, 繋がるかどうか見ます

### 地獄のトラブルシューティング黙示録
- つながらない時
/var/log/syslog 内部をチラチラ見ながら. もーいっそalias登録しちゃえ

- エラーログの見分け方

デバイスが認証されてない→ ifup / ifdown が失敗する.
 → ifconfig/iwconfig からデバイスの存在を確認し, もう一度ifup/down,　ifconfigでデバイスを操作する
 → ifup / ifdown　・ ifconfig中に失敗する
 →→ ツリーアドレスに誤りがある. デバイスのアドレスを書き換える必要がある. 上記パッチを適応.
 →→ ネットワークデバイスが例えば eth と wlan で競合している. auto 設定を lo のみに限定しておく.

wpa_supplicantの起動エラー
 → ctrl_interfaceの指定に間違いがある. wpa_supplicant.confを指定し直す.
※古いバージョンの記述がネット内にまだ結構残っています。注意
※現状 ver2.4 の wpa_supplicant を使用中, 404-not found 神拳が炸裂

ca_certのパス間違い→ ca cert : no such file or directry :walking_man: 
パスワード間違い→ Failed to load root certificateis error:
 → 設定を見直す

価値の低い情報: DHCPDISCOVER の応答ログ, デーモンの機動ログなど. エラー内容が類推できない.

## 電装関係
### ボード
しっかりとメスとオスが接触していることを確認すること.
接点は

 - RasPi-PiMouse間
 - フロントのセンサボード-メインボード間

にある. 接触が悪いとセンサの返り値がゼロになったりする.

当たり前だが, **端子露出部を迂闊に触らない**こと.
接続・分離などの動作は**電源を落としてから行う**こと.

### バッテリ
Li-Po 11.1V 1000mAの3セルバッテリを使う. 必ず専用のバランス充電器を使うこと.
現状使っているのは[近藤科学 BX-10L](http://kondo-robot.com/faq/bx-10l_howtouse)
である. 
**必ず,**
 - 取説をよむこと[公式より](http://kondo-robot.com/faq/bx-10l_howtouse)
 - バッテリのコネクタがきちんと刺さっていること
 - モードが赤色(Li-Poモード)になっていること
 - 充電が開始されていること(点滅)
 - 約 1 h後に充電が終了したこと(常時点灯)
が完了するまでをよどみなく行うこと

また, バッテリが充電済みか充電前かをわかるようにしておくこと.

**充電池は大きなエネルギーを蓄えるため,　常に過放電・衝撃・過充電などで**
**発火・破裂の危険を伴います. 十分注意して扱ってください.**

## システム

- /sys/class/gpio/export　は二重のライトが禁止されています.
また, 権限周りについても注意してください.
- /dev/rt*で始まるファイルでスクリプタは公式のdriverである rtmouse.ko を insmod することで獲得できますが,
boot のたびに呼び出してください. bashrcにでも書き込んどけばOK.

- rtmouse.koをビルドする際に, パッチ当てた後で実行するとビルドに失敗します。

- うちのRaspi_Ubuntu は一応Ubuntu Serever 16.04.1 LTS　のarmhf版ですが, デバイス名は14相当の eth0 だの wlan0だのです.
あとUbunut14用のドライバで動きます. カーネルが4.4系列で一緒なんで無問題なんだろうなと推測.

- ~現状学内ネットにつながってません. なんでや~
原因見つかりました. 
https://github.com/ryuichiueda/raspimouse_book_info/issues/1