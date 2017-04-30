# Mastoom for Android/iOS の TODO

https://github.com/kmycode/mastoom の issues を汚染するのもアレなのでとりあえずここに挙げておきます。

* [] 画面全般 - スワイプでインスタンスを切り替えたいけど、じゃあ Timeline(Home/Local/Federated) 切り替えはどうする？
* 通知 - 複数アカウントから通知を１つの View にまとめたいが…
* 1Timeline の表示件数 - 3000 だとメモリ的にキツイ（落ちる）
* Image に不正な URL 与えると落ちる → FFImageLoading が必要そう
* アプリ終了時に API も停止する（今は止まらない）
* アクティブでない画面の Streaming はできれば止めたい(通知以外は)
* 端末Sleep時も Streaming は止めたい
* Streaming 止めると復帰の時に補間しなきゃいかんのが面倒
* 複数アカウントへのマルチTOOT
* 最初の認証時のパスワード入力欄がキーボードで隠れちゃう