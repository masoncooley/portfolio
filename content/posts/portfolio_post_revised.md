+++
date = '2026-12-05T23:15:43Z'
draft = true
title = 'Building and Self-Hosting My Portfolio with Hugo'
+++

I wanted my portfolio to be more than a page of links, so I built it the way I'd build any other piece of infrastructure: self-hosted, documented, and automated. This post covers how I set it up, what broke along the way, and how I fixed it.

**The stack:**

- **Hugo**, an open-source static site generator
- **Caddy** (running in Docker) to serve the site
- **Vultr VPS** (1 vCPU, 2 GiB RAM) as the host
- **Cloudflare** for DNS and security rules
- **Git/GitHub** for version control and deployment

## Installing Hugo

The Ubuntu package manager is the easiest way to install Hugo, but it ships an older version:

```bash
sudo apt install hugo git
hugo version
```

```
hugo v0.154.5+extended linux/amd64 BuildDate=2026-01-13T19:59:22Z VendorInfo=ubuntu:0.154.5-1
```

This turned out to matter. The [Hugo quick start](https://gohugo.io/getting-started/quick-start/) requires v0.158.0 or later, and I missed that line. Creating a project with the apt version failed with:

```
ERROR no existing content directory configured for this project
```

The fix was to install the official release from GitHub instead:

```bash
wget https://github.com/gohugoio/hugo/releases/download/v0.171.0/hugo_extended_0.171.0_linux-amd64.deb
dpkg -i hugo_extended_0.171.0_linux-amd64.deb
hash -r
hugo version
```

`hash -r` clears the shell's cached path to the old `hugo` binary. Without it, the shell can keep running the apt version even after the new one is installed.

```
hugo v0.171.0-e665d9eef946c8e6cd67356efff6013a3bb750b7 linux/amd64 BuildDate=2026-11-30T14:21:35Z VendorInfo=gohugoio
```

## Creating the Project

```bash
hugo new project portfolio
cd portfolio
git init
```

INSERT IMAGE OF SUCCESSFUL `new project` OUTPUT

I started with the Ananke theme from the quick start guide, mostly to confirm the whole pipeline worked before spending time on design. Themes are added as Git submodules:

```bash
git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
echo "theme = 'ananke'" >> hugo.toml
```

Once everything was working end to end, I switched to **hugo-profile**, which is much better suited to a portfolio.

> TODO: Why you picked hugo-profile (1-2 sentences), how you installed it (submodule?), and a few notes on configuring `hugo.toml` (name, about, experience, projects sections).

INSERT IMAGE OF FINAL THEME

## Previewing Locally Over SSH

`hugo server -D` starts a development server on port 1313 (`-D` includes drafts). It only listens on `localhost` and I'm not exposing that port on the VPS, so I reach it through an SSH tunnel from my PC:

```bash
ssh -L 1313:localhost:1313 -i ~/.ssh/bert root@SERVER_IP
```

With the tunnel open, `http://localhost:1313` on my PC shows the dev site, and Hugo rebuilds it automatically whenever I save a change.

## Serving the Site with Caddy

Caddy was already running on the VPS in Docker, so I added a site block for the domain. Hugo builds straight into `/var/www/portfolio` on the host, set in `hugo.toml`:

```toml
baseURL = 'https://masoncooley.com/'
locale = 'en-us'
title = 'Mason Cooley IT Portfolio'
publishDir = '/var/www/portfolio'
```

The Caddyfile block, with `root` pointing at the container's mount path:

```Caddyfile
masoncooley.com {
	root * /srv/portfolio
	encode zstd gzip
	file_server

	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "DENY"
		Referrer-Policy "strict-origin-when-cross-origin"
		Permissions-Policy "geolocation=(), microphone=(), camera=()"
		Content-Security-Policy "default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:"
		-Server
	}

	handle_errors {
		rewrite * /404.html
		file_server
	}
}
```

And the volume mapping in Caddy's `compose.yaml`:

```yaml
volumes:
  - ./conf:/etc/caddy
  - /var/www:/srv
```

In Cloudflare, I created a CNAME record for `masoncooley.com` pointing at the server.

INSERT DNS IMAGE

## Troubleshooting: 525 and 404 Errors

I assumed I could run `hugo build` and see the site right away. I couldn't. This is where most of the troubleshooting happened.

**Problem 1: Cloudflare 525 (SSL handshake failed)**

INSERT ERROR 525 IMAGE

I searched the Caddy logs for my domain:

```bash
docker compose logs caddy | rg "masoncooley.com"
```

(`rg` is ripgrep, a faster alternative to grep.) There wasn't a single mention of the domain, which suggested Caddy had never loaded my Caddyfile changes. Reloading the config fixed it:

```bash
docker compose exec -w /etc/caddy caddy caddy reload
```

**Problem 2: 404 Not Found**

The 525 went away, but Caddy now returned a 404, and the logs showed `fileserver.(*FileServer).notFound` errors. That pointed to either a permissions problem or a path that didn't exist, so I checked inside the container:

```bash
docker compose exec -w /var caddy ls -a
```

There was no `/var/www` directory in the container at all. My original Caddyfile root pointed at a path the container couldn't see. Looking back at `compose.yaml`, the volume mapping was wrong on both ends: the host path (`/site`) wasn't where Hugo was writing files, and the container path (`/srv`) didn't match the Caddyfile's `root`.

The fix had three parts:

1. Map the host's `/var/www` to `/srv` in `compose.yaml`
2. Change the Caddyfile root to `/srv/portfolio`
3. Recreate the container with `docker compose up -d`, since a reload doesn't pick up volume changes, then reload Caddy again

After that, the site loaded.

INSERT IMAGE OF HOME PAGE

## Version Control and Automated Deployment

> TODO: This section covers the new work. Fill in what you actually set up. A suggested outline:
>
> - **Repo setup:** creating the GitHub repo, pushing the project, and how you handled the theme submodule
> - **Deploy workflow:** what the GitHub Action does on push (build with Hugo, then deliver to the VPS) and how it connects to the server (SSH key, deploy user, secrets)
> - **Security:** how you limited the deploy credentials
> - **Result:** pushing a commit now updates the live site, with no manual SSH or `hugo build` needed

INSERT IMAGE OF WORKFLOW RUN

## What I Learned

- Read the version requirements before following a quick start guide, especially when installing from a distro package manager.
- A Caddy reload re-reads the config but won't apply Docker volume changes. Those need the container recreated.
- When a service is misbehaving, check the logs first. The complete absence of my domain in the Caddy logs told me more than any error message did.
- Most of my 404 troubleshooting came down to one thing: verifying that the paths on the host, in the container, and in the config all agree.

## What's Next

> TODO: Add 1-3 planned improvements (more project write-ups, resume page, etc.)
