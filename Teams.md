# Creating a webhook

1. Open Teams and open the connectors menu of the channel that you'd like VeeamNotify to post in.
    <details>
      <summary>Screenshot</summary>
      <img width="400" alt="Teams channel overflow menu" src="https://i.imgur.com/YwvH7KB.png">
    </details>

2. Hover your cursor over the channel name and select "Connectors" from the overflow menu on the right.
    - If this is the first time you're utilizing webhooks in this team, the connector may not be enabled by default.
    - You can enable the Incoming Webhooks connector by searching "Webhook" and clicking "Add" on the first option.
        <details>
          <summary>Screenshot</summary>
          <img alt="Channel connectors" src="https://i.imgur.com/KoBROUp.png">
        </details>
    - You will see the connector overview screen, in which you can click "Add" once again.
        <details>
          <summary>Screenshot</summary>
          <img width="600" alt="Webhook connector overview" src="https://user-images.githubusercontent.com/20720278/176753917-afc1d845-ca3e-4d0f-b1f7-c541021df20a.png">
        </details>

    - After this, you repeat the first step to get to the connectors menu. The difference will be that now the "Incoming Webhook" connector will show in the "Connectors for your team" section.

3. Select "Configure" on the "Incoming Webhook" connector.
    <details>
      <summary>Screenshot</summary>
      <img alt="Configure connector" src="https://user-images.githubusercontent.com/20720278/176754508-adb0a1ed-dc1b-4bd4-b7cd-503e4489f49a.png">
    </details>

4. Set the webhook's name and optionally an image
    <details>
      <summary>Screenshot</summary>
      <img width="600" alt="Webhook settings" src="https://user-images.githubusercontent.com/20720278/176754880-b8e00f6e-53dd-4d58-95ff-1663a70e0ec5.png">
    </details>      

5. Click the "Create" button. This will refresh the prompt with a new element containing the Webhook URL. Copy this.
    <details>
      <summary>Screenshot</summary>
      <img width="600" alt="Copy webhook" src="https://user-images.githubusercontent.com/20720278/176756305-fb559929-bf2b-44ee-ba2a-d6fd524a1a8a.png">
    </details>

6. Paste the webhook into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!