# ReceptionBotとは
Twitch配信者向けの[チャットボット](https://ja.wikipedia.org/wiki/%E4%BA%BA%E5%B7%A5%E7%84%A1%E8%84%B3)です。
以下の機能が実装されています。
* 初めてコメントした視聴者がいた時に、メッセージとSEで配信者に通知します。
* チャットに参加した視聴者を確認できます。

また、好みに応じて以下の機能を使用できます。
* OBSをWebSocket経由で制御できます。
* レイドが来たことが検知できます。
* イベント時にキーボード入力を模倣できます。
* 任意の文字から始まるコマンドを追加できます。

# ReceptionBotの導入方法
* [https://github.com/L4yLa/TwitchBots](https://github.com/L4yLa/TwitchBots)のページ上で、Code -> Download ZIPで一式まるごとDLできます。

![ダウンロード方法](https://github.com/L4yLa/TwitchBots/wiki/images/get_bot.png)

* readme.mdに従って必要情報を取得し、以下の情報を.envファイルに追記します。
  * TMI_TOKEN：OAuthパスワード（botのアカウントを連携してください）
  * CLIENT_ID：Twitch DevelopersのクライアントID
  * BOT_NICK：botのアカウント名
  * BOT_PREFIX：コマンドの先頭文字（デフォルトは'!'です）
  * CHANNEL：#参加するチャンネル名

* Botと同じディレクトリに、"beep.wav"というファイル名で通知音のwaveファイルを配置します。
  * そのうち著作権上の問題が無いものを用意して追加します。

* Receptionbotの起動 または Run_Receptionbot のショートカットをダブルクリックして起動します。
