### getUpdates
Use this method to receive incoming updates using long polling ([wiki](https://en.wikipedia.org/wiki/Push_technology#Long_polling)). Returns an Array of [Update](https://core.telegram.org/bots/api#update) objects.
```python
from YudhoPRJKT import bot

await bot.Updates.getUpdates(offset="<your currently offset>")
```
