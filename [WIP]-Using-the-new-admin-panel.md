> [!CAUTION]
> **The new admin panel is not released yet!** It is currently in active development, unstable and **super unsecure**.
>
> This page exists so that the shift to this new panel can be prepared. If you are curious to try this new panel, you can look at [this pull request](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/pull/502) and rebase your install on this. This operation is meant for power users, no support will be given on how to run development version of the bot (unless you intend to contribute).
> Do not run this in production, it is unstable and subject to multiple breaking changes that will break installations.

Ballsdex now uses Django to power its admin panel. It is a much more powerful, stable and efficient system than the old fastapi admin panel.

# Configuring the panel

Before using this panel, you must configure Discord OAuth2.

1. Go to the [Discord developer portal](https://discord.com/developers) and click on your application
2. Click the "OAuth" tab
3. Copy the application ID and paste it in your `config.yml` file, next to `client-id: ` (don't forget to leave a space after the colon)
4. Generate your application secret and paste it in the config file, next to `client-secret: `
5. Add a new redirect URI: `http://localhost:8000/complete/discord/` (the trailing slash is important)
6. Save the changes

> [!CAUTION]
> Keep your application secret hidden at all times, it must never be shared (like your bot token)! If you have suspicion this file was leaked, immediately reset it in your developer portal.

In addition, you can also create a webhook for notifications from the admin panel, such as a new user registering or more in the future. This is optional but recommended:

1. Go to a Discord text channel that's only viewable by you or other admins
2. Open the settings, then the integrations menu, then create a Webhook
3. Copy the URL, and paste it next to `webhook-url: ` in the config file

You should now be good to go. Run `docker compose up -d admin-panel` to start the admin panel, and open http://localhost:8000/ in your browser. Click the "Login with Discord" button and follow the steps. If you are the bot owner, then you will have the superuser status automatically assigned.

> [!IMPORTANT]
> If the application is owned by a team, set `team-members-are-owners` to true in the config file, otherwise you won't get access.

# Using the panel

Once you are logged in, you will see the panel's home page, with multiple options appearing on the sidebar.

The "Authentication and authorization" section should be ignored unless you serve the panel on the internet, it contains the user accounts and permission groups. "Python social auth" should also be ignored and not tampered with, it contains the Discord OAuth2 data that allows you to login.

The "Ballsdex models" section is what you are looking for, it has all the models from the bot:
- `BallInstances` represents instances of a ball that were obtained by a player. You can use that to give balls to players, delete then, modify attributes or look at its trade history. Searching via hexadecimal ID is supported.
- `Balls` is where you create your countryballs (or whatever your bot is themed after). It's the first thing you want to visit, more details below.
- `Economies` is for the little icon on the top right of cards. By default, you'll have communist and capitalist economies (but you can set none).
- `Players` contains the list of all players. You can change their settings, view their inventory, trade history, or latest catches (to hunt for farmers). Searching by Discord ID works.
- `Regimes` represents the backgrounds of your cards. Each ball must have a regime assigned. By default you have 3 available: democracy, dictatorship and union.
- `Specials` is for making some ball instances special with a custom background and a special catching phrase. They can have start and end dates for limited-time events, a custom phrase to display when caught, and ofc the special background to apply. Using a rarity of 0 renders it unobtainable by the public, but can still be applied by admins.
- `Trades` has the list of all trades performed. Clicking on a trade will show all of its contents.

> [!NOTE]
> The admin panel will always use the Ballsdex vocabulary (countryballs). If you have set a custom name for your bot or your collectibles, don't worry, they will be used throughout the bot itself.

## Creating your first countryball

Click the "Add" button next to "Balls", or click the "Add ball" button on the top left if you have opened the balls tab. You will be presented with a form to fill. If the label on the left side is bold, it means a value is required, otherwise it's optional.

- `Country` is the name of your collectible
- `Health` and `Attack` are base stats. They will be applied a +/-20% bonus when caught (customizable in `config.yml`)
- `Rarity` defines how rare the ball will be when spawning. Setting a rarity of 0 will make the ball unspawnable (but it will still appear in completion and user commands!)
- `Emoji ID` is where you set the ID of your ball, displayed in a lot of places. Here's how to fill this value:
  1. Create an emoji in a server **that you share with your bot**, if the bot isn't in the server it won't work
  2. Write the emoji in your chat bar, for example `:djibouti:`, but do not send the message yet
  3. Prepend an antislash `\` to your emoji: `\:djibouti:`
  4. Now send the message
  5. You will have send something of the form `<:djibouti:123456789123456789>`. Copy only the number part, and paste it in this field.

> [!WARNING]
> Do not attempt to use application emojis from the developer portal, they are not supported yet.

- `Economy` is for setting the icon at the top right of your card. You can leave this blank.
- `Regime` sets the background of your card, this is required.

Then you have a section for assets. You must upload two files:

- The **wild card** is the file that will be sent in the chat when the ball spawns. It's usually a file, but you can upload a video, a GIF, an mp3... anything that embeds in Discord.
- The **collection card** is the image used when generating the card.
- `Credits` is where you credit the artists of both uploaded assets.

> [!CAUTION]
> **You must have the permission to use the images you are uploading!!**
>
> Not everything you find on Google is free to use, unless it is clearly labelled as **Creative commons** (there is a filter in Google images for that).
> Unless you are the artist, you must have explicit permission from the artist to use their assets in your bot. This may come at the cost of a license.
> **Violating licenses exposes you to a DMCA complaint, which can lead to both your bot and your own account getting banned from Discord.**
>
> All art used by Ballsdex is licensed to the Ballsdex Team and cannot be reused by other bots without permission from their artists. However, the MIT-licensed files included in the bot repository (such as the default backgrounds) are free to use.

<!--
Some of the new features:

- Preview of the card while editing a countryball
- Form validation (no more error 500 when you type something wrong)
- Better display and forms
- Bulk edition of countryballs
- Edition history of items
- Easy browsing of trade history
- Permissions
  - You can create permissions to view, edit, create or delete items
  - Permissions are given on an individual basis or with groups
  - Two groups "Staff" and "Admin" are created by default, and assigned to users with permissions to use the `/admin` command
- Discord OAuth2
  - No need to create accounts and remember a password, you login with Discord
  - The owner of the bot, or team members if you have a Discord developer team, and co-owners defined in `config.yml` get full access
  - Users with staff roles (defined in `root-role-ids` and `admin-role-ids` in `config.yml`) also get access with appropriate permissions
-->