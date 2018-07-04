The response methods for requests are identical to those of Telegram-Bot-Api, mode of use, and the names of each are extremely similar to the API, so if you want to know more information about them, read the [Telegram-BOT documentation -API](https://core.telegram.org/bots/api).

But, do not worry I'll explain: To use the [Telegram-BOT documentation -API](https://core.telegram.org/bots/api)methods in the base, simply import it as follows: "`from main import api`" and use it as follows
```python
#Exemple:
from main import api
def any():
  api.sendMessage(chat_id=11093123, text='this is an example of text')
  return False
```