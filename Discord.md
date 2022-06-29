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

Now paste the webhook into the relevant field in your VeeamNotify `conf.json`, and enjoy your notificiations!