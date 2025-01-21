> [!WARNING]
> This wiki page is for the old admin panel that was ditched in version 2.23.0.\
> Please check out the new wiki [here](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/wiki/Using-the-new-admin-panel).
>
> The page will be preserved for those running old bots, but you will not be getting any support.

# Accessing the admin panel

Once you have installed and turned on your bot, a website should be running locally. Go to http://localhost:8000 to see it live! This is what you should see:

![image](https://user-images.githubusercontent.com/23153234/227785483-f55dd93e-4249-48c4-94e5-fc99d7db82d5.png)

## Creating your first user

Go to http://localhost:8000/admin/init to create your first user, then login using the same credentials.

> You will be disconnected after some time for security reasons. When this happens, you'll be seeing 401 errors. To fix it, click the empty profile picture at the top right corner, then click logout.

# Creating balls

To create your first countryballs, go to the "Ball" tab, then click the "Create" button. You'll be greeted with this:

![image](https://user-images.githubusercontent.com/23153234/227785662-b6692b9a-2a34-44e6-8a5f-6f4a428b899c.png)

Let's go fill the values

- `Country` is the name of your countryball
- `Short name` can be used when the base name is too long for displaying in the card, providing a shorter alternative
- `Catch names` is for providing alternative catch names for your countryball, may it be for translation or other purposes. You can input your different names separated by semicolons (`;`). **Don't put spaces between semicolons**

  > Your catch names will all be lowercased after saving, this is normal.

- `Regime` defines the image background
- `Economy` defines the logo at the top right corner
- `Health` is the base health stat. This stat will vary from -20% to +20% when caught, defined randomly
- `Attack` is the base attack stat. This stat will vary from -20% to +20% when caught, defined randomly
- `Rarity` defines how rare is this countryball in the spawn algorithm. A value closer to 0 means more rare. A rarity equal to 0 means it cannot spawn.

  > While not required, it's a good practice to only set rarities between 0 and 1, 1 being the most common and 0 the most rare.

- `Enabled` is a toggle for enabling or disabling this countryball to the public. Disabled countryballs do not appear in `/balls completion` and cannot spawn, but they can be spawned or given manually with `/admin`.
- `Emoji ID` is for the custom emoji placed next to the ball when displayed. Obtaining an emoji ID is tricky:

  1. Type an emoji in the chat bar

     ![image](https://user-images.githubusercontent.com/23153234/227786023-14f31ea4-6df4-461d-9700-9b5f91131ad2.png)

  2. Add an antislash `\` character before your emoji. The image should disappear and show the text name of the emoji instead.

     ![image](https://user-images.githubusercontent.com/23153234/229498857-3f31c505-d0cf-4fc9-92d5-7f1f670ae00d.png)

  3. Send the message. The ID is a number between 17 and 19 characters as highlighted.

     ![image](https://user-images.githubusercontent.com/23153234/227786108-00660e8e-8aea-4a0a-a8b9-ec8fd0cde41b.png)

  4. Copy and paste that number in the form

     ![image](https://user-images.githubusercontent.com/23153234/227786144-e443100a-d1f5-423c-87c1-cdc4df815647.png)

- `Wild card` is the image used when a countryball spawns in the wild
- `Collection card` is the image used inside the cards (`/balls list` or `/balls info`)
- `Image credits` is a little sentence added for crediting the author of the artwords in the corner of the card
- `Capacity name` is the title in the middle of the card
- `Capacity description` is the smaller text beneath the title

Now click `save`, you just added your first countryball!

**When editing the balls from the admin panel, the owner of the bot must type `b.reloadcache` to apply the effects onto the bot!**

You can preview its card by going in the list of balls, then clicking Actions > Generate card

![image](https://user-images.githubusercontent.com/23153234/227786301-faa6d741-dd8d-432c-b5d1-5952258612ba.png)

# Blacklisting users

You should be using the `/admin blacklist` command to add or remove blacklists.

You can also use the admin panel to add, remove, and view blacklist. This is, as of writing this, the only way to view blacklist reasons.

**When editing the blacklist from the admin panel, the owner of the bot must type `b.reloadcache` to apply the effects onto the bot!**

# Special events

There is a way to add ephemeral backgrounds to the cards. Think about spooky countryballs or boss events on Ballsdex.

## How to create ephemeral events (spooky or winter countryballs from Ballsdex)

1. Go to the special events tab
2. Click to create an event
3. Choose a name
4. Choose a catch phrase, aka a phrase added when someone caught a countryball with that event applied
5. Choose the starting and ending dates of the event
6. Define how rare it will be to get this special background. 0 means no one will get it, and 1 completely overrides the vanilla theme. 0.5 will be 50/50 between vanilla and your custom background.
7. Add your custom background for each regime. If you're lazy, just use the same one for all fields.
8. **Run `b.reloadcache` to make the bot refresh its internal list!** This should be done each time you edit events.

## How to trick the system for unique backgrounds

We also have boss backgrounds, and a special reichtangle background for Ballsdex. These are just special events tricked so that they never happen.

1. Create an event like described above
2. Set a rarity of 0
3. Optional but why not: Define absurd dates that will never be reached, like Jan 1st 1970. *This can actually increase performance.*
4. Give the countryball using `/admin give`

# How to share access to the dashboard

If you're hosting this on your personal computer : **don't**.

Opening your local traffic to the internet is incredibly risky, opening you to all kinds of security breaches. Not just you, but your entire family. If you don't have a domain name, you'll also be forced to openly share your IP address. And if you don't configure secure networking, that's opening your PC to even more potential viruses and security breaches.

You get me, just don't do it *unless* you're hosting Ballsdex on a server, or you really know what you're doing.

I will not be providing instructions, as I consider this way too risky for the average user. Once the admin panel is running on port 8000, the rest is out of scope of the bot, and you should be able to learn about networking and see how to share that outside.

If you somehow got that running securely, then go to the admin tab to add your friends with their own login.