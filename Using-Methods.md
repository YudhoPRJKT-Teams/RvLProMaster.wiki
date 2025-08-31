#### getMe()

A simple method for testing your bot's authentication token. Requires no parameters. Returns basic information about the bot in form of a [User](https://core.telegram.org/bots/api#user) object.

**Examples Code:**
```python
from YudhoPRJKT import bot, Message

await bot.Methods.getMe()
```

#### sendMessage()
Use this method to send text messages. On success, the sent [Message](https://core.telegram.org/bots/api#message) is returned.

**Examples Code:**
```python
from YudhoPRJKT import bot, Message

await bot.Methods.sendMessage(Message.chat.id, f"<your message>", "Markdown/MarkdownV2/HTML", reply_message=Message.message_id)
```
