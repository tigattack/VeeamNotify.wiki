# Creating a bot

1. Open telegram and open a new chat with bot "BotFather"
    <details>
      <summary>Screenshot</summary>
      <img alt="Telegram BotFather chat" src="https://github.com/tigattack/VeeamNotify/assets/20720278/f00f746b-84b6-40f3-8334-e69dc923545a">
    </details>

2. Send a message with command `/newbot` to start a new bot creation and follow the steps to give it a name.
    <details>
      <summary>Screenshot</summary>
      <img alt="Create bot" src="https://github.com/tigattack/VeeamNotify/assets/20720278/28defa06-4a63-4690-aafd-d1d0ff5bd5fa">
    </details>

3. If you are successful, you'll get a message at the end that the new bot was successfully created. This message will include a bot token for the HTTP API. put this in the relevant field in your VeeamNotify `conf.json`
    <details>
      <summary>Screenshot</summary>
      <img alt="Bot creation message with API token" src="https://github.com/tigattack/VeeamNotify/assets/20720278/31a248d8-d474-4e97-aea1-0aef02f5e9be">
    </details>

4. To get your chat ID, send a message to "RawDataBot" with command `/start`

    This will return a lot of information, but all you need is the value of the `id` field under `chat`. This will be your chat ID. Copy this value and put it in the relevant field in your VeeamNotify `conf.json`
        <details>
          <summary>Screenshot</summary>
          <img alt="" src="https://github.com/tigattack/VeeamNotify/assets/20720278/6431d739-37eb-49e7-80c3-703e25c91528">
        </details>

