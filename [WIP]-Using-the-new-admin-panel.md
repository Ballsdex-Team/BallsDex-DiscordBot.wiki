> [!CAUTION]
> **The new admin panel is not released yet!** It is currently in active development, unstable and **super unsecure**.
>
> This page exists so that the shift to this new panel can be prepared. If you are curious to try this new panel, you can look at [this pull request](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/pull/502) and rebase your install on this. This operation is meant for power users, no support will be given on how to run development version of the bot (unless you intend to contribute).
> Do not run this in production, it is unstable and subject to multiple breaking changes that will break installations.

Ballsdex now uses Django to power its admin panel. It is a much more powerful, stable and efficient system than the old fastapi admin panel. Some of the new features:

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