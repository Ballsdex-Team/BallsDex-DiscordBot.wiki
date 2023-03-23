# 1. Install requirements

You need to install [Docker](https://www.docker.com/products/docker-desktop/) and [git](https://git-scm.com/downloads) on your computer.

When installing git, be sure to choose the option that says "Git from the command line and also for 3rd-party software". Leave the other options to their default values.

> If you cannot install Docker, keep reading, you can run the bot without it but it's not recommended.

# 2. Create a Discord bot account

You must first setup a Discord bot account. You can follow [discord.py's tutorial](https://discordpy.readthedocs.io/en/latest/discord.html) to create and invite your bot.

For now, don't copy your token, but keep the page open.

Once this is configured, you also **need to enable message content intent**. Go to the "Bot" tab of your application, scroll down to "Privileged intents" and tick "Message content".

> *Tip: You can fill the description of your application, it will appear under the "About me" section.*

# 3. Download the bot

## Windows

1. Right-click in the place where you want to install the bot, for instance your desktop, and select "Git bash here".

2. Paste the following command:
   ```
   git clone https://github.com/laggron42/BallsDex-DiscordBot.git
   ```

A folder named `BallsDex-DiscordBot` should have appeared. If not, right-click and hit "Refresh".

## macOS/Linux

1. Open the terminal app and navigate to the folder where you want to install the bot using the `cd` command. For instance, if you want to install the bot in your desktop, type `cd Desktop`.

2. Paste the following command:
   ```
   git clone https://github.com/laggron42/BallsDex-DiscordBot.git
   ```

A folder named `BallsDex-DiscordBot` should have appeared.

# 4. Configure the bot

For this step, you will need to put various configuration options in a file named `.env`.

## Creating the `.env` file

### Windows

1. Inside the file explorer, you must enable the options to show hidden files and extensions.
   ![image](https://user-images.githubusercontent.com/23153234/215273814-d72c2aee-b7aa-48e3-9cf5-51940eeec740.png)
2. Right click and choose "New > Text document". Name it `.env`
3. It will be renamed `.env.txt` automatically. Rename it and remove the `.txt` in the name.
4. Open this file with Notepad
5. Paste the following content:
   ```
   BALLSDEXBOT_TOKEN=
   POSTGRES_PASSWORD=
   BALLSDEXBOT_ADMIN_GUILDS=
   BALLSDEXBOT_ROOT_ROLES=
   BALLSDEXBOT_ADMIN_ROLES=
   ```

Don't close the file yet, we are going to change some things.

### macOS

1. Open the Notepad app
2. Paste the following content:
   ```
   BALLSDEXBOT_TOKEN=
   POSTGRES_PASSWORD=
   BALLSDEXBOT_ADMIN_GUILDS=
   BALLSDEXBOT_ROOT_ROLES=
   BALLSDEXBOT_ADMIN_ROLES=
   ```
3. Save the file inside the `BallsDex-DiscordBot` folder created previously
   - You must name it `.env` and erase the `.txt` at the end.
   - Choose the option to save as type `All files (*)`. **Do not choose `Text documents (*.txt)`**
   - You will see a warning about system files. **Confirm and click "Use ".""**.

Don't close the file yet, we are going to change some things.

### Linux

First of all I admire you.

I guess you know what you're doing. Basically, create a file named `.env` using the editor of your choice, like vim if you're a chad, or Kate if you're a sane person.

It must be placed at the root of the `BallsDex-DiscordBot` folder.

Make sure the file is not automatically renamed to `.env.txt`.

Paste the following content, then follow the next instructions.

```
BALLSDEXBOT_TOKEN=
POSTGRES_PASSWORD=
BALLSDEXBOT_ADMIN_GUILDS=
BALLSDEXBOT_ROOT_ROLES=
BALLSDEXBOT_ADMIN_ROLES=
```

## Filling the values

1. First, go back to the Discord developer portal and click "Reset Token" to obtain a new one. Copy and paste it right after `BALLSDEXBOT_TOKEN=`

   > **Warning: Do not share your token!** It is the password of your bot, and allows anyone full access to its account if shared. Be sure to keep it secure, and immediately reset if you think it leaked.

2. For the second value, it's the database password, you need to write something random. Literally roll your head on the keyboard, write anything as long as it doesn't contain spaces and stays on a single line.

3. `BALLSDEXBOT_ADMIN_GUILDS` is for the servers where you want to enable the `/admin` command. Copy the IDs of the servers you want, and paste them. If you have multiple servers, separate IDs by commas.

4. `BALLSDEXBOT_ROOT_ROLES` is for the roles IDs which will get **full** access to the `/admin` command, granting the ability to spawn or give balls and control blacklist. If you have multiple roles, separate IDs by commas.

5. `BALLSDEXBOT_ADMIN_ROLES` is for the role IDs which will get **partial** access to the `/admin` command. Their access will be limited to blacklist control and seeing shared servers. If you have multiple roles, separate IDs by commas.

> **General notice about IDs**
>
> To obtain an ID, [enable developer mode](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) and right click a server or a role, then select "Copy ID".
>
> If you have just one ID, paste it right after the equal character:
> ```
> BALLSDEXBOT_ADMIN_GUILDS=1067120173812818020
> ```
>
> If you have multiple IDs, they should be formatted like this:
> ```
> BALLSDEXBOT_ADMIN_GUILDS=631149667085844520,1018541369087766539
> ```

Now we should be ready for the next part.

# 5. Installing the bot

## With Docker (recommended)

1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Make sure the bot is running by entering the `docker ps` command. If there is an error such as "Cannot connect to the Docker daemon", start Docker.
3. Run `docker compose build`. This will download a lot of components and may take some time, wait until it is done.

## Without Docker

1. Install [PostgreSQL](https://www.postgresql.org/download/) and turn the server on.
2. Install [Redis server](https://redis.io/docs/getting-started/installation/) and turn it on.
3. Install [poetry](https://python-poetry.org/)
4. Install [Python 3.10](https://www.python.org/downloads/) at least
5. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
6. Run `poetry install`

# 6. Run the bot

## With Docker

1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Run `docker compose up`. This will start all services and show the logs live in the console. If you close the console, the bot will be shut down.
   - If you run `docker compose up -d`, you will be running in detached mode. You can close the window safely, and the bot will continue running. You can use `docker compose logs -f` to view the logs.

### Shutdown or restart the bot

1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Type `docker compose down` and wait for all services to go down.
3. If you're restarting, simply type `docker compose up` again. **Do not use `docker compose restart` as it does not reload some elements.**

## Without Docker

1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Run `poetry shell`
3. Export the `BALLSDEXBOT_DB_URL` environment var so that it points to your PostgreSQL server (for instance `postgres://ballsdex:password@localhost:5432/ballsdex`)
4. Export the `BALLSDEXBOT_REDIS_URL` environment var so that it points to your Redis server (for instance `redis://127.0.0.1`)
5. Export the environment vars defined in the `.env` file. Do it manually or check [this post](https://stackoverflow.com/q/19331497).
6. Start the bot with `python3 -m ballsdex`.
   - You can look for additional starting options by running `python3 -m ballsdex -h`, there's a full CLI available!
7. Start the admin panel with `python3 -m uvicorn ballsdex.core.admin:_app`

### Shutdown or restart the bot

Just hit `Ctrl+C`.

# 7. Updating the bot

Note: this only works for git installs. If you installed using a downloaded zip file, [migrate to a git install now](https://github.com/laggron42/BallsDex-DiscordBot/wiki/Migrating-to-a-git-install).

1. Open a command prompt and navigate to the bot's folder
   - **Windows:** Open the folder, then in the explorer's navigation bar, write "powershell"
   - **macOS/Linux:** Open the terminal and use `cd <folder>` to navigate (for instance `cd Desktop/BallsDex-DiscordBot`)
2. Run `git pull` and wait for the changes to be pulled.
   - If you encounter an error, which may happen when you're editing the source files, run `git reset --hard HEAD` to reset all changes done, then run `git pull again`

Next, build the bot and restart it following your case:

## With Docker

1. Build the code with `docker compose build`
2. Reboot with `docker compose down` then `docker compose up`

## Without Docker

1. Check for new requirements by running `poetry install`
2. Shut down the bot with Ctrl+C, and restart the same way as usual