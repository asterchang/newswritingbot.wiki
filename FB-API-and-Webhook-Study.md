**Preparation Steps**
1. [FB Fan Club](http://www.facebook.com)
- 申請粉絲專頁
- 設定粉絲專頁： 設定 -> 開啟,回覆小幫手 “向傳送訊息給你粉絲專頁的所有人傳送即時回覆” 選項
2. [FB for Developer](https://developers.facebook.com/)
- 申請FB for Developer帳號
- 新增FB Messenger應用程式
- 設定隱私權設定：
  - 產生隱私權條款 [privacypolicies.com]()
  - 設定隱私政策網址
3. 撰寫Messenger Bot Python應用程式
- 撰寫本機版程式 pymessenger + Flask + ngrok [參考教學](https://www.twilio.com/blog/2017/12/facebook-messenger-bot-python.html)
- 放置到 Heroku [參考教學](https://www.twilio.com/blog/2018/02/facebook-messenger-bot-heroku-python-flask.html)
4. 連結FB Messenger應用程式
- 其他步驟
- 開啟 FB Messenger應用程式
- **Remark: _FB Messenger 必須送交FB審核，通過後才可以開放給一般使用者使用_**

***

**Tool and Pacakge**
- IDE: Python (IDE PyCharm)
- [Flask](http://flask.pocoo.org/): web service endpoint
- [pymessenger](https://github.com/davidchua/pymessenger): 運用Bot Class所提供的方法回傳訊息
- [ngrok](https://ngrok.com/): 產生一個對外部的連結
  - [Mac 安裝方法](https://gist.github.com/jwebcat/ecaac7bc7ee26e01cd4a)
  - ngrok http {port #}
- [Heroku](https://dashboard.heroku.com/apps)
  - Install [Heroku CLI (command line interface)](https://devcenter.heroku.com/articles/heroku-cli)
  - To view log: heroku logs -a {APPNAME}
- GitHub