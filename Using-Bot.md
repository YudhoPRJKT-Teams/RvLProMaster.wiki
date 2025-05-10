#### Handle Message
```python
from YudhoPRJKT import RunBOT, Message, bot

@bot.command("/start")
async def command_start():
  await bot.Methods.sendMessage(
  Message.chat.id,
  f"*Hi I'm Bots*",
  "MarkdownV2",
  reply_message=Message.message_id,
)
