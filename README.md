# Social Hub Telegram Mini App (starter)

This is a free, static first version of your personal Telegram social dashboard.

## What it does
- Provides shortcuts to Instagram, Facebook, TikTok and X.
- Includes a shared caption/comment composer.
- Copies your text so you can paste it into the selected platform.
- Uses Telegram's Mini App JavaScript SDK when opened inside Telegram.
- Does not collect or store social passwords.

## Important limitations
This starter is a dashboard, not an unofficial login proxy. It cannot force social networks to render inside Telegram's embedded browser. Some providers may open their own app or an external browser, and some features may require the official app.

It does not automatically publish posts, like, follow, comment or send DMs. Those actions require platform-supported APIs and approved permissions:
- Instagram: business account API permissions can support publishing and comment management.
- Facebook: the standard public Graph API does not provide general publishing as a personal profile; Page workflows are different.
- TikTok: direct posting requires an approved developer app and `video.publish` authorization; unaudited clients have restrictions.
- X: posting through the API depends on current API access and plan.

## Free hosting using GitHub Pages
1. Sign in to https://github.com/ and create a **public** repository, for example `social-hub`.
2. Upload `index.html` from this folder to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Your URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/social-hub/`
6. Open the URL in Safari first and test the four buttons.

GitHub Pages is free for public repositories. GitHub controls its current plan and usage limits.

## Connect it to Telegram
1. Open https://t.me/BotFather and send `/newbot`.
2. Follow the prompts to create a bot. Save its token privately; never paste it into this website or share it with anyone.
3. In BotFather, use `/setmenubutton`, choose your bot, set the button title to `Open Social Hub`, and provide your GitHub Pages HTTPS URL.
4. Open your new bot in Telegram and tap **Open Social Hub**.

If your BotFather interface offers Mini App creation/configuration, you can also configure the app there and use its generated Mini App link.

## What is needed for automatic publishing later
Automatic publishing needs separate developer apps and official OAuth permissions. Never ask users to type social passwords into this project. The next development stage would need a secure backend for OAuth token handling, encrypted storage, callback URLs, and platform-specific API integrations. Free static hosting alone cannot securely run that backend.
