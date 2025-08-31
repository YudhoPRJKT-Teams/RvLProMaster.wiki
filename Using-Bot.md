**Keep Running BOT**
```python
from YudhoPRJKT import RunBOT
import asyncio

**"<code puts in here>"**

if __name__ == "__main__":
 try:
  asyncio.run(RunBOT(always_run=True, save_polling=True)
 except KeyboardInterrupt:
  print('\nBot Stopped')
```

**Handle Message**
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
```
