You should have your machine updated, and have Python (3.5 +) and pip (8.1+) installed

```
# Tested on Ubuntu 14.04, 15.04 and 16.04, Debian 7, Linux Mint 17.2

Cloning the repository:
$ git clone https://github.com/DialogWizards/Friday.git

## To install the required libraries, execute: 
$ pip install -r requirements.txt
```

 - **Before doing anything, take a look at the bot's settings**

> • Make sure privacy is off (more information on the [Bots official FAQ page](https://core.telegram.org/bots/faq#what-messages-will-my-bot-get)). Send `/setprivacy` for [BotFather](http://telegram.me/BotFather) To check the current setting.

 - **After installation, open the project folder and with a text editor and make the following changes in the config.py file:**


> • Set `TOKEN` with the authentication token received from [BotFather] (http://telegram.me/BotFather) (in the `token` field that is on the `BOT`).
>
> •  Set the `host` of your server on which the bot worked via webhook (in the `host` field that is on the `Sys`).
>
> •  Set your Telegram ID in `admin` (in the `sudo` field that is on the `Sys`).
>


> • Set the support group ID (in the `suporte` field that is on the `Sys`).
>
> • Set the logs group ID (in the `logs` field that is on the `Sys`).
>

 - **Once you have done everything and run the base, go to**: [http://host:port/webhook_int](http://host:port/webhook_int)
After doing so, the base will start receiving the data via webhook, and this you will do only the first time.