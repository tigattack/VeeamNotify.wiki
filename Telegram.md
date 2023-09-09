# Creating a bot

Open telegram and open a new chat with bot "BotFather"

![image](https://github.com/tigattack/VeeamNotify/assets/20720278/f00f746b-84b6-40f3-8334-e69dc923545a)


Send a message with command /newbot to start a new bot creation and follow the steps to give it a name.

![image](https://github.com/tigattack/VeeamNotify/assets/20720278/28defa06-4a63-4690-aafd-d1d0ff5bd5fa)

If you are successful, you'll get a message at the end that the new bot was successfully created and will include a token for the HTTP API, put this in the relevant field in your VeeamNotify `conf.json`

![image](https://github.com/tigattack/VeeamNotify/assets/20720278/31a248d8-d474-4e97-aea1-0aef02f5e9be)

# Getting your chat ID

Next, to get your chat ID, start a message with command "/start" to "RawDataBot"

This will return a lot of unnecessary information however we're only interested in the "id" field under "chat", this will be your chat ID, put this in the relevant field in your VeeamNotify `conf.json`

![image](https://github.com/tigattack/VeeamNotify/assets/20720278/6431d739-37eb-49e7-80c3-703e25c91528)




