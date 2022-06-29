# Creating a webhook

Open Discord and go to the settings of the channel to which you'd like VeeamNotify to post.

I created a channel called "backups" for this service.

![Channel-edit](https://img.tiga.tech/0c41a84cb8e5d493.png)

Click the "Edit Channel" cog, then navigate to the "Integrations" section, click "Webhooks", and then click "New Webhook".

You'll see something similar to the following:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/10629864/176325063-190a5cfa-b5d9-4664-a707-63510861a052.png">

Now give it a name, upload an image for the avatar if you'd like, and then, most importantly, copy the webhook URL.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/10629864/176325290-aedaa7f7-4a6e-40d7-b83e-7c5454754179.png">

If you'd like to use the avatar that I used, [here it is.](https://raw.githubusercontent.com/tigattack/VeeamNotify/master/asset/thumb01.png)

Now paste the webhook into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!

# Retrieving your Discord user ID

If you wish to be notified when jobs finish in a warning or failed state (see [⚙️ Configuration Options](./%E2%9A%99%EF%B8%8F-Configuration-Options)), you will need your user ID.

Firstly, open Discord's settings and select the "Advanced" section. Here, you will need to enable "Developer Mode".

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10629864/176325573-f5bfb7d8-212a-49ba-b67c-fde8148cf61f.png">

Now find yourself in the member list of any server you're in, right click your username, and click "Copy ID".

<img width="290" alt="image" src="https://user-images.githubusercontent.com/10629864/176325778-dd170197-ffab-4841-a3ad-cc3afc994e3a.png">

Now paste your ID into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!