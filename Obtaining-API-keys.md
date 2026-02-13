# How to get specific API keys:

## **last.fm**

Firstly, head over to [here](https://www.last.fm/api/authentication) and click "**apply for a key**". This will take you to a "**Create API account**" form, your contact email should be automatically filled out using the email tied to your last.fm account. The only other field requiring an input is "**Application name**", lets call it `mediamultitool`.

Once you filled out the Application name, completed the captcha and hit submit, you should be shown your API key and secret, looking like this:
> Note: the key and secret shown in the screenshot are for illustration purposes only and not a valid key/secret

<img width="793" height="282" alt="image" src="https://github.com/user-attachments/assets/56274aa7-a366-42ed-8ffc-ae9b0a45430a" />

Now, copy your API key and place it in config.toml file in the `lastfm_api_key` field, this can be done by doing `mmt -c`.