> [!CAUTION]
> **The new admin panel is not released yet!** It is currently in active development, unstable and **super unsecure**.
>
> This page exists so that the shift to this new panel can be prepared. If you are curious to try this new panel, you can look at [this pull request](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/pull/502) and rebase your install on this. This operation is meant for power users, no support will be given on how to run development version of the bot (unless you intend to contribute).

If you want to leverage your experience and be able to access your admin panel from anywhere and share it with your staff, you can host it on a server and expose it to the internet! It's not an easy process but I will try to guide you there.

# 1. Requirements

Before doing this, you must have the following:

### Ballsdex hosted on an online Linux server

It is **extremely** important that you do not host Ballsdex or the website on your own personal network. This would require you to open your firewall and expose your entire family to tons of dangers. **DO NOT DO THIS** and look for a provider, there are even free options.

I recommend checking [this page](https://docs.discord.red/en/stable/host-list.html) for VPS and server recommendations.

The reason Linux is a requirement in this tutorial is simply because I don't know how this works on Windows or macOS, I cannot teach that. Besides, it would be weird to pay an additional sum for a paid OS when Linux is the recommended OS.

### Your own domain name

You must have a domain name to hide your IP. This is pretty cheap honestly, I recommend you to use [Namecheap](https://www.namecheap.com/) for cheap domain names, it's what I use myself.

Once you got this, you should also use [Cloudflare](https://www.cloudflare.com/) as a DNS and proxy provider, it's free, faster than the default DNS, and comes with many good features. Your server's IP will be hidden thanks to that.

----

> [!CAUTION]
> It is very important that you follow these requirements, **they have security implications**.\
> Failing to follow these will result in being exposed to a lot of risks and vulnerabilities if you don't exactly know what you're doing and how it works.

## Routing your domain name

On Cloudflare, create a new configuration for your domain `example.com`. It will ask you to replace nameservers with its own on Namecheap's side. Do this and wait for the changes to take effect (can take a while).

Once Cloudflare is ready, go to the DNS page, create an `A` record and redirect it to your server's IP. If you don't know your server's IP, you can run `curl http://ipinfo.io/ip`. Be sure to tick "Proxy" on.

## Program requirements

We are going to use the `nginx` program to handle the routing part, as well as `certbot` for getting HTTPS working. On Debian/Ubuntu, run this:
```bash
sudo apt update
sudo apt install nginx certbot python3-certbot-nginx
```

# 2. Setting up a firewall

Before opening yourself to the internet, ensure that your OS is configured to only allow what we need.

Distributions have different firewall programs, but the most common one is `ufw` (preinstalled on Ubuntu). Let's configure it together.

1. Disallow all incoming connections: `sudo ufw default deny incoming`
2. Allow all outgoing connections: `sudo ufw default allow outgoing`
3. Allow SSH connections: `sudo ufw allow OpenSSH`
4. Allow HTTPS connections: `sudo ufw allow 'Nginx Full'`
5. Disallow HTTP connections: `sudo ufw delete allow 'Nginx HTTP'`
6. Enable ufw: `sudo ufw enable`

If you do not have `ufw` on your system, look up what program is recommended for your distribution and allow ports 22 and 443.

# 3. Configure nginx

Let's create a configuration file for Ballsdex. Assuming your domain name is `example.com`, run:
```
sudo nano /etc/nginx/sites-available/example.com
```

Assuming your Ballsdex instance is located at `/home/user/Ballsdex-DiscordBot`, write the following contents into the file:

```nginx
server {
        listen 80;
        listen [::]:80;
        client_max_body_size 100m;

        server_name example.com;  # Change this

        location / {
                proxy_set_header Host $http_host;
                proxy_pass http://localhost:8000;  # if you have a different port number, change here
        }

        # django doesn't serve static files with DEBUG=False
        location /static/ {
                root /home/user/Ballsdex-DiscordBot/admin_panel;  # change the path here
        }
}
```

# 4. Obtaining the HTTPS certificates

Let's run the following command to generate us certificates

```
sudo certbot --nginx -d example.com
```

Certbot will ask if you want to redirect HTTP to HTTPS, which I recommend to enable (2).

# 5. Configuring the Ballsdex admin panel

We're slowly getting there! Now we just need to configure the last few bits on Ballsdex's side.