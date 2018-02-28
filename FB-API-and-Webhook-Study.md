**Preparation Steps**
1. 建立FB粉絲專頁
  1. ABC
3. FB粉絲專頁 -> 設定 -> 打開,回覆小幫手 “向傳送訊息給你粉絲專頁的所有人傳送即時回覆” 選項
4. 註冊FB for Developer 帳號

-=以下還沒整理=-
***


1. 新增FB應用程式，指定為Messenger應用程式
- 利用privacypolicies.com隱私權產生器，產生網站隱私權，並設定好“隱私政策網址”
- 將Messenger應用程式設定為開啟
- Using Python + Flask + PyMessenger
    - https://www.twilio.com/blog/2017/12/facebook-messenger-bot-python.html
    - https://www.twilio.com/blog/2018/02/facebook-messenger-bot-heroku-python-flask.html
- Bot 必須送交FB審核，一般使用者才可以看得到，否則只有管理員可以跟Bot對話

-=Tool=-

- Programming Language: Python (IDE PyCharm)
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