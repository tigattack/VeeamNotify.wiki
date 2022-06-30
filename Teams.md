# Creating a webhook

Open Teams and open the connectors menu of the channel that you'd like VeeamNotify to post in.

I have a channel labelled "Backups" just for this service.

<img width="400" alt="Channel-edit" src="https://i.imgur.com/YwvH7KB.png">

While hovering the channel, click on the 3 dots displayed on the right and select "Connectors"

If this is the first time you're utilizing webhooks in this team, the connector may not be enabled by default.

You can enable the Incoming Webhooks connector by searching "Webhook" and clicking "Add" on the first option.

![Add-Webhook](https://i.imgur.com/KoBROUp.png)

You will be shown the connector overview screen, which you can click "Add" on once again.

<img width="600" alt="Channel-edit" src="https://user-images.githubusercontent.com/20720278/176753917-afc1d845-ca3e-4d0f-b1f7-c541021df20a.png">

After this, you repeat the first step to get to the connectors menu. The difference will be that now the "Incoming Webhook" connector will show in the "Connectors for your team" section.

From here you can click "Configure" on the "Incoming Webhook" connector.

![Configure-Connector](https://user-images.githubusercontent.com/20720278/176754508-adb0a1ed-dc1b-4bd4-b7cd-503e4489f49a.png)

After you click Configure, you'll be brought to a screen where you have to enter the Name for the webhook and the Image (optional)

<img width="600" alt="Configure-Webhook" src="https://user-images.githubusercontent.com/20720278/176754880-b8e00f6e-53dd-4d58-95ff-1663a70e0ec5.png">

After you populate the name, you click the "Create" button which will refresh the prompt with a new element containing the Webhook URL. You can either copy it manually or using the "Copy to Clipboard" button.

<img width="600" alt="Copy-Webhook" src="https://user-images.githubusercontent.com/20720278/176756305-fb559929-bf2b-44ee-ba2a-d6fd524a1a8a.png">

Now paste the webhook into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!