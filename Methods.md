These are the Telegram-Bot-Api methods that the base will use to respond to the user

 - `sendMessage`*(chat_id=None, text=None, parse_mode=None,  disable_web_page_preview=None, disable_notification=None,  reply_to_message_id=None,  reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: sendMessage(chat_id=11093123, text='this is an example of text')</pre>
<p>Use this method to send text messages. On success, the message will be by <code>sendTelegram</code> to the user. More detail: <a href="https://core.telegram.org/bots/api#sendmessage">https://core.telegram.org/bots/api#sendmessage</a></p>
</dd>

 - `forwardMessage`*(chat_id=None, from_chat_id=None, disable_notification=None,message_id=None)*
<dd>
<pre>Exemple: forwardMessage(chat_id=11093123, from_chat_id=12121219, message_id=12123)</pre>
<p>Use this method to forward messages of any type. In success, the message is forwarded to the location defined in the function will be by <code>sendTelegram</code> for the user. More detail: <a href="https://core.telegram.org/bots/api#forwardMessage">https://core.telegram.org/bots/api#forwardMessage</a></p>
</dd>

 - `editMessageText`*(chat_id=None, message_id=None,  inline_message_id=None, text=None, parse_mode=None, disable_web_page_preview=None, reply_markup=None, inline_keyboard=None)*
<dd>
<pre>Exemple: editMessageText(chat_id=11093123, text='this is an example of text', message_id=int(12123))</pre>
<p>Use this method to edit text messages and games sent by the bot. If the edited message is sent by the bot, the edited message will be edited by<code>sendTelegram</code>, otherwise nothing will be done. More detail: <a href="https://core.telegram.org/bots/api#editMessageText">https://core.telegram.org/bots/api#editMessageText</a></p>
</dd>

 - `editMessageCaption`*(chat_id=None, message_id=None, inline_message_id=None, reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: editMessageCaption(chat_id=11093123, message_id=int(12123), caption='caption', reply_markup={Parameters})</pre>
<p>Use this method to edit captions of messages sent by the bot or via the bot (for inline bots). On success, if edited message is sent by the bot, the edited message will be edited by <code>sendTelegram</code>, otherwise nothing will be done. More detail: <a href="https://core.telegram.org/bots/api#editMessageCaption">https://core.telegram.org/bots/api#editMessageCaption</a></p>
</dd>

 - `editMessageReplyMarkup`*(chat_id=None, message_id=None, inline_message_id=None, reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: editMessageReplyMarkup(chat_id=11093123, message_id=int(12123), reply_markup={Parameters})</pre>
<p>Use this method to edit only the reply markup of messages sent by the bot or via the bot (for inline bots). On success, if edited message is sent by the bot, the edited message will be edited by <code>sendTelegram</code>, otherwise nothing will be done. More detail: <a href="https://core.telegram.org/bots/api#editMessageReplyMarkup">https://core.telegram.org/bots/api#editMessageReplyMarkup</a></p>
</dd>

 - `answerCallbackQuery`*(callback_query_id=None, text=None, show_alert=None,cache_time=None)*
 
<dd>
<pre>Exemple: answerCallbackQuery(callback_query_id=12123, text='this is an example of text')</pre>
<p>Use this method to send responses to return queries sent from in-line keyboards. The response will be displayed to the user as a notification at the top of the chat screen or as an alert. In success, True is returned by <code>sendTelegram</code>.

Alternatively, the user can be redirected to the specified game URL. For this option to work, you must first create a game for your bot via @Botfather and accept the terms. Otherwise, you can use links like <code>t.me/your_bot?start=XXXX</code> that open your bot with a parameter.More detail: <a href="https://core.telegram.org/bots/api#sendmessage">https://core.telegram.org/bots/api#sendmessage</a></p>
</dd>

 - `sendAdmin`*(chat_id=None, text=None, parse_mode=None,  disable_web_page_preview=None, disable_notification=None,  reply_to_message_id=None,  reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: `sendAdmin`(text='this is an example of text')</pre>
<p>Use this method to send text messages to administrators. On success, the message will be sent by <code>sendTelegram</code> to the user.</p>
</dd>

 - `sendAudio`*(chat_id=None, audio=None, duration=None, disable_notification=None, reply_to_message_id=None, reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: `sendAudio`(text='this is an example of text')</pre>
<p>Use this method to send audio files, if you want Telegram clients to display them in the music player. Your audio must be in the <code>.mp3</code> format. On success, the sent Message is be by <code>sendTelegram</code>. Bots can currently send audio files of up to 50 MB in size, this limit may be changed in the future. More details: <a href="https://core.telegram.org/bots/api#sendAudio"> https://core.telegram.org/bots/api#sendAudio </a></p>
</dd>

 - `sendVoice`*(chat_id=None, audio=None, duration=None, disable_notification=None, reply_to_message_id=None, reply_markup=None, inline_keyboard=None)*
 
<dd>
<pre>Exemple: `sendAudio`(text='this is an example of text')</pre>
<p>Use this method to send audio files if you want Telegram clients to view the file as a playable voice message. For this to work, your audio must be in a <code>.ogg</code> file encoded with <code>OPUS</code> (other formats can be sent as Audio or Document). On success, the sent message be by <code>sendTelegram</code>. Bots currently can send voice messages of up to 50 MB, this limit can be changed in the future. More details: <a href="https://core.telegram.org/bots/api#sendVoice"> https://core.telegram.org/bots/api#sendVoice</a></p>
</dd>

#### * soon more Parameters


## Using methods in functions

To use in any script just import it this way: `from bot import function_name`
```python
#Exemple:
from bot import sendMessege
def any():
  sendMessage(chat_id=11093123, text='this is an example of text')
  return False
```
But you can also import all the dependencies of the project at once - like this:`from bot import *`
```python
#Exemple:
from bot import *
def any():
  sendMessage(chat_id=11093123, text='this is an example of text')
  return False
```