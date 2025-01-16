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

### Base fields

- `Country`: The name of your collectible
- `Health` and `Attack`: Base stats, they will be applied a +/-20% bonus when caught (customizable in `config.yml`)
- `Rarity`: Defines how rare the ball will be when spawning. Setting a rarity of 0 will make the ball unspawnable (but it will still appear in completion and user commands!)
- `Emoji ID`: The ID of your ball emoji, displayed in a lot of contexts. Here's how to fill this value:
  1. Create an emoji in a server **that you share with your bot**, if the bot isn't in the server it won't work
  2. Write the emoji in your chat bar, for example `:dracthyr_cool:`, but do not send the message yet\
     ![image](https://user-images.githubusercontent.com/23153234/227786023-14f31ea4-6df4-461d-9700-9b5f91131ad2.png)

  3. Prepend an antislash `\` to your emoji: `\:dracthyr_cool:`\
     ![image](https://user-images.githubusercontent.com/23153234/229498857-3f31c505-d0cf-4fc9-92d5-7f1f670ae00d.png)

  4. Now send the message\
     ![image](https://user-images.githubusercontent.com/23153234/227786108-00660e8e-8aea-4a0a-a8b9-ec8fd0cde41b.png)

  5. You will have sent something of the form `<:dracthyr_cool:1055158711460573325>`. Copy only the number part, and paste it in this field.

> [!WARNING]
> Do not attempt to use application emojis from the developer portal, they are not supported yet.

- `Economy`: The icon at the top right of your card. You can leave this blank.
- `Regime`: Sets the background of your card, this is required.

### Assets

Then you have a section for assets. You must upload two files:

- `Wild card`: The file that will be sent in the chat when the ball spawns. It's usually a file, but you can upload a video, a GIF, an mp3... anything that embeds in Discord.
- `Collection card`: The image used when generating the card. The size of the image should be 1359x731, or a ratio of approximatively 18:10 (it is automatically resized and centered).
- `Credits`: This is where you credit the artists of both uploaded assets.

> [!CAUTION]
> ⚠️ **You must have the permission to use the images you are uploading!!** ⚠️
>
> Not everything you find on Google is free to use, unless it is clearly labelled as **Creative commons** (there is a filter in Google images for that).\
> Unless you are the artist, you must have explicit permission from the artist to use their assets in your bot. This may come at the cost of a license.
>
> **Violating licenses exposes you to a DMCA complaint, which can lead to both your bot and your own account getting banned from Discord.**
>
> All art used by Ballsdex is licensed to the Ballsdex Team and cannot be reused by other bots without permission from their artists. However, the MIT-licensed files included in the bot repository (such as the default backgrounds) are free to use.

### Ability

Finally, you have two fields, `Capacity name` and `Capacity description`, which actually refer to the ability name and description. *My english wasn't as good back then, and it's hard to change it now.*

### Advanced

If you unroll this section, you will find a few settings you probably don't need at first.

- `Enabled`: If unticked, the ball will not spawn (regardless of rarity), appear in `/balls completion` or appear in user-facing commands. You can still spawn it or give it manually using `/admin` commands or this panel.
- `Tradeable`: If unticked, any instance of this ball won't be tradeable at all.
- `Short Name`: When the name is so long that it overflows in the card, you can use this field to choose a shorter name that will be only used in card generation. This is limited to 12 characters.
- `Catch names`: A list of additional names, lowercased and separated by semicolons, that can be used to catch this countryball when spawned. The main name remains usable for catching. It is important to not leave any space between the semicolons or this will break.
- `Translations`: This has the exact same effect as `Catch names`. The reason this exists is to automatically update translations without breaking additional catch names (like abbreviations).
- `Capacity logic`: A JSON field of extra data, currently unused. This is planned to be used for the battle system.

----

Once you have filled everything needed, click the "Save and continue editing" button, this will show you a preview of what the card looks like in the sidebar! Once you're satisfied with the result, go to Discord and send `b.reloadcache` to your bot, and your ball should start spawning.

> [!TIP]
> It is always a good idea to test spawn your ball with `/admin balls spawn` and ensure it works as intended.

## Creating your first special

A "special" is a way to override the attributes of a ball instance to make it special. When a ball is caught, it may gain an active special based on its rarity. By default, you will have one special named "Shiny" with a chance of 1/2048 to happen. If you do not want shinies on your bot, it is safe to delete it from this panel.

Specials can have a start and end date to indicate that it will be limited in time, but you can also omit those to have a special active permanently.

> [!WARNING]
> If you want to end a special from being active, **do not delete it** as all ball instances will lose the special attribute. Instead, configure the end date or set its rarity to 0.

### Base fields

- `Name`: The name of this special
- `Catch phrase`: A sentence that will appear when a caught ball gets this special, for example "It's a shiny countryball"
- `Rarity`: Defines the odds of getting that special. **This must be between 0 and 1 included.**
- `Emoji`: The emoji to place next to the ball instance to identify it. This must be a single unicode emoji, Discord emojis cannot be used for technical reasons.
- `Background`: The new background to apply, this must be **precisely** 1428x2000 pixels. If the dimensions are off, the card generation will break.
- `Start date` and `End date`: Optional date range to keep this event active. Both values are optional. Not setting a start date will make an event active immediately upon reload.

### Advanced

- `Tradeable`: Similar to the Ball setting, unticking this renders all balls with this special untradeable.
- `Hidden`: If ticked, this special won't appear in user-facing commands (such as slash command autocompletion)

# How rarity works

Rarity works differently for ball spawning and specials, but in general a higher number means more likely to happen, and 0 means disabled. Negative numbers are undefined behavior.

## Countryball spawning rarity

The ball rarity is independent from the spawn algorithm's logic, meaning that a ball will spawn when it has to, even if you only have balls with a rarity of 0.00001. In reality, the rarity depends on the other balls you have in your bot. To better illustrate how this work, look at the different situations:

### With one countryball

When you have a single countryball with a rarity higher than 0, then no matter what that rarity is, it will always spawn.\
![image](https://github.com/user-attachments/assets/6087e643-2383-4b9d-8762-3248247c3644)

### With two countryballs

Now let's add Germany with a rarity of 0.4:\
![image](https://github.com/user-attachments/assets/dad3a42a-127b-479b-8508-c4e16c361fc8)

Germany has 2/3 chances of spawning, and France has 1/3 chance of spawning. What's interesting is that you will have the exact same result if you change the numbers proportionally:\
![image](https://github.com/user-attachments/assets/5a30ed5a-0f59-4e30-8404-adb73fcf88e6)

I doubled the rarity of both countries, yet they still exactly have the same odds of spawning. At this point you're starting to get how this works. The general probability for a countryball is this:\
$$P = \dfrac{\text{ball rarity}}{\sum\text{rarities}}$$

### With more countryballs

Finally, let's add Italy with a rarity of 0.2:\
![image](https://github.com/user-attachments/assets/65116811-684d-4ffa-8b25-a0403005936b)

Italy now can spawn, but in reality, it decreased Germany and France's probability of spawning to 4/7 and 3/7 respectively, Italy taking that final 1/7.

## Special rarity

Specials are a bit similar to the system above, but while taking into account the existence of the "common" state, aka when no special should be assigned.

> [!WARNING]
> Unlike countryballs that allow any rarity above 0, it is important that specials have a rarity between 0 and 1. Going outside this range will most likely result in errors.

### With one special

When you decide the rarity of your special event, you are deciding the percentage of chances it has to appear against the common state.

- If your rarity is **0**, the special has **0%** chances of appearing, all balls will be common
- If your rarity is **1**, the special has **100%** chances of appearing, completely disabling commons
- If your rarity is **0.4**, the special has **40%** chances of appearing, the other 60% will be common

### With two or more specials

Things get more interesting if you have multiple active specials at once. The logic above is applied, but then they are "blended" together, with the common state accumulating odds from other specials.

Let's imagine we have one special "Birthday" with a rarity of 0.4:\
![image](https://github.com/user-attachments/assets/da141a52-9c3a-4d16-84ca-a1d39279e05d)

Now we want to add another special "Winter" with a rarity of 0.6:\
![image](https://github.com/user-attachments/assets/259e2786-af26-4184-8192-1027acb2f304)

Now there is 50% chances of spawning a common, and 50% chances of spawning a special. If it's a special, 40% chances of being "Birthday" and 60% chances of being "Winter".

Let's add a third event "Chinese New Year" with a rarity of 0.2:\
![image](https://github.com/user-attachments/assets/eec19583-dcd7-4cac-aae5-7a806d8634b8)

This time, it reduced the odd of getting any kind of special at all, with balls now having 60% chances of being "common" and 40% chances of being special.

The way you can see this is this:
- We get the opposite odd (having a common) of every special and make the average of that: $\dfrac{\frac{3}{5}+\frac{2}{5}+\frac{4}{5}}{3}=\dfrac{3}{5}$
- The opposite of that ($\frac{2}{5}$) is then shared to the specials, which follow the same rule as ball spawning
