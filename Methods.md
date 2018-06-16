The response methods for requests are identical to those of Telegram-Bot-Api, mode of use, and the names of each are extremely similar to the API, so if you want to know more information about them, read the [Telegram-BOT documentation -API](https://core.telegram.org/bots/api).

But, do not worry, because I'll leave below some examples of how to use api methods in this project

To use in any script just import it this way: `from TelegramBOT import function_name`
```python
#Exemple:
from TelegramBOT import sendMessege
def any():
  sendMessage(chat_id=11093123, text='this is an example of text')
  return False
```
But you can also import all the dependencies of the project at once - like this:`from TelegramBOT import *`
```python
#Exemple:
from TelegramBOT import *
def any():
  sendMessage(chat_id=11093123, text='this is an example of text')
  return False
```