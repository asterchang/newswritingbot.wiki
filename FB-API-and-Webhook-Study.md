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
- Flask: a microframework to create web endpoint RESTful API
- PyMessenger
- ngrok: a service that will create a public URL and it allows you to create a secure tunnel to localhost services, even behind NAT (official https://ngrok.com)( Mac instructions https://gist.github.com/jwebcat/ecaac7bc7ee26e01cd4a)
    - ngrok http {port #}
- Heroku (https://dashboard.heroku.com/apps)
    - Install Heriku CLI (command line interface) https://devcenter.heroku.com/articles/heroku-cli
    - To view log: heroku logs -a APPNAME
- GitHub
- (optional) cURL (https://en.wikipedia.org/wiki/CURL)
- FB Developer https://developers.facebook.com/

-=Reference URL=-

- FB Bot 參考教學文章： https://medium.com/mindlayer/for-beginners-a-facebook-bot-tutorial-3bb2063091c7

- 隱私權說明產生器：https://privacypolicies.comhttps://blog.hartleybrody.com/fb-messenger-bot/

- Other Reference:

- https://blog.hartleybrody.com/fb-messenger-bot/

-=Other=-

- pip: pip is a package management system used to install and manage software packages written in Python. Many packages can be found in the Python Package Index. Python 2.7.9 and later, and Python 3.4 and later include pip by default.
- PyCharm 可以依照每個不同的專案選擇需要的 package