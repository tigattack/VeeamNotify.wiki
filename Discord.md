# Creating a webhook

1. In Discord, choose a channel to which you'd like VeeamNotify to post and open the channel settings.
    <details>
      <summary>Screenshot</summary>
      <img alt="Channel settings" src="https://github.com/user-attachments/assets/70679f5d-5726-4cbb-8ae2-02f07ef06b1c">
    </details>

2. In the channel settings, navigate to Integrations -> Webhooks and select "New Webhook".
    <details>
      <summary>Screenshot</summary>
      <img width="500" alt="Channel webhooks" src="https://user-images.githubusercontent.com/10629864/176325063-190a5cfa-b5d9-4664-a707-63510861a052.png">
    </details>

3. Name the webhook, upload an image for the avatar if you'd like, and then, most importantly, copy the webhook URL:
    <details>
      <summary>Screenshot</summary>
      If you'd like to use the avatar that I used, you can find it <a href="https://raw.githubusercontent.com/tigattack/VeeamNotify/master/asset/thumb01.png">here</a>.
      <br>
      <img width="500" alt="Webhook settings" src="https://user-images.githubusercontent.com/10629864/176325290-aedaa7f7-4a6e-40d7-b83e-7c5454754179.png">
    </details>

3. Now paste the webhook into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!

# Retrieving your Discord user ID

If you wish to be notified when jobs finish in a warning or failed state (see [⚙️ Configuration Options](./%E2%9A%99%EF%B8%8F-Configuration-Options)), you will need your user ID.

1. Open your Discord client's settings
2. Navigate to the "Advanced" section
3. Enable "Developer Mode"
    <details>
      <summary>Screenshot</summary>
      <img width="700" alt="Enabling Discord's developer mode" src="https://user-images.githubusercontent.com/10629864/176325573-f5bfb7d8-212a-49ba-b67c-fde8148cf61f.png">
    </details>

4. Send a message somewhere or find yourself in a server's member list, then right click your username and click "Copy ID".
    <details>
      <summary>Screenshot</summary>
      <img width="290" alt="image" src="https://user-images.githubusercontent.com/10629864/176325778-dd170197-ffab-4841-a3ad-cc3afc994e3a.png">
    </details>

5. Paste your ID into the relevant field in your VeeamNotify `conf.json`, and enjoy your notifications!