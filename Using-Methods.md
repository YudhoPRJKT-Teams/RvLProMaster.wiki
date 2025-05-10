### sendMessage
use this methods for sending the message
```python
from YudhoPRJKT import bot, Message

await bot.Methods.sendMessage(Message.chat.id, f"<your message>", "Markdown/MarkdownV2/HTML", reply_message=Message.message_id)
```
### getMe
use this methods for testing connectivity your bots
```python
from YudhoPRJKT import bot, Message

await bot.Methods.getMe()
```
