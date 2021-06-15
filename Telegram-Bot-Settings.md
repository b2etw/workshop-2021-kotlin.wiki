# Document https://core.telegram.org/bots/api

# talk to https://t.me/botfather
![](https://raw.githubusercontent.com/b2etw/workshop-2021-kotlin/main/images/bot-father-1.png)

# new a bot
![](https://raw.githubusercontent.com/b2etw/workshop-2021-kotlin/main/images/bot-father-2.png)

# getUpdates
```
GET https://api.telegram.org/bot${token}/getUpdates
```

# sendMessage
```
POST https://api.telegram.org/bot${token}/sendMessage
Header Content-Type: application/json
{
    "chat_id": ${user_id},
    "text": "Hello Vincent"
}
```