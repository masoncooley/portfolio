+++
date = '2026-12-05T23:15:43Z'
draft = false
title = 'Building and Self-Hosting My Portfolio with Hugo'
summary = 'How I built and self-hosted my portfolio with Hugo, Caddy, and Docker on a Vultr VPS, including the 525 and 404 errors I debugged and a GitHub Actions pipeline that deploys every push.'
+++

I wanted my portfolio to be more than a page of links, so I built it the way I'd build any other piece of infrastructure: self-hosted, documented, and automated. This post covers how I set it up, what broke along the way, and how I fixed it.

**The stack:**

- **Hugo**, an open-source static site generator
- **Caddy** (running in Docker) to serve the site
- **Vultr VPS** (1 vCPU, 2 GiB RAM) as the host
- **Cloudflare** for DNS and security rules
- **Git/GitHub** for version control, with **GitHub Actions** building the site

---

## Installing Hugo

> I originally installed Hugo on my Ubuntu VPS, but I later migrated it to my local machine (covered later)

The Ubuntu package manager is the easiest way to install Hugo, but it ships an older version:

```bash
sudo apt install hugo git
hugo version
```

```
hugo v0.154.5+extended linux/amd64 BuildDate=2026-01-13T19:59:22Z VendorInfo=ubuntu:0.154.5-1
```

This turned out to make a difference for my use case. The commands outlined in [Hugo quick start](https://gohugo.io/getting-started/quick-start/) require v0.158.0 or later, and I missed that line. Creating a project with the apt version failed with:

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

I started with the Ananke theme from the quick start guide, mostly to confirm the whole pipeline worked before spending time on design. Themes are added as Git submodules:

```bash
git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
echo "theme = 'ananke'" >> hugo.toml
```

Once everything was working end to end, I switched to **hugo-profile**. I found Ananke bland and featureless, while hugo-profile looks great right out of the box and is much better suited to a portfolio.

![Example site page](/images/portfolio-writeup/exampleSite_hugo-profile.png)

First, I removed the Ananke theme:

```bash
git submodule deinit -f themes/ananke
git rm -f themes/ananke
rm -rf .git/modules/themes/ananke
```

Installing hugo-profile:
```bash 
git submodule add https://github.com/gurusabarish/hugo-profile.git themes/hugo-profile
```

To get a home page that looked like the example but was personalized to me, I gave the example site's `hugo.yaml` to Claude and had it rebuild the config as a `hugo.toml` instead of YAML

From there, I just had to tweak certain attributes myself like adding in my Education details and images.

Finally, I changed the theme in `hugo.toml` to `hugo-profile`.


## Serving the Site with Caddy

Caddy was already running on the VPS in Docker, so I added a site block for the domain. Hugo builds straight into `/var/www/portfolio` on the host as set in `hugo.toml`:

```toml
baseURL = 'https://masoncooley.com/'
locale = 'en-us'
title = 'Mason Cooley IT Portfolio'
publishDir = '/var/www/portfolio'
```

My first Caddyfile block, with `root` pointing at the directory Hugo publishes content to (***spoiler: this path is wrong from the container's point of view, which I later fix below***):

```Caddyfile
masoncooley.com {
	root * /var/www/portfolio
	encode zstd gzip
	file_server

	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "DENY"
		Referrer-Policy "strict-origin-when-cross-origin"
		Permissions-Policy "geolocation=(), microphone=(), camera=()"
		Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:"
		-Server
	}

	handle_errors {
		rewrite * /404.html
		file_server
	}
}
```

(The `script-src` directive in the CSP was added later, after I switched to hugo-profile.)

Caddy's [recommended `compose.yaml`](https://caddyserver.com/docs/running#docker-compose) has this volume mapping (***which I also change in a section below***):

```yaml
volumes:
  - ./conf:/etc/caddy
  - /site:/srv
```

In Cloudflare, I created a CNAME record for `masoncooley.com` pointing at Caddy.

![Cloudflare DNS Entry](/images/portfolio-writeup/cloudflare_portfolio_cname_to_caddy.png)

## Troubleshooting: 525 and 404 Errors

I assumed I could run `hugo build` and the site would just work. I was wrong. This is where most of the troubleshooting happened.

**Problem 1: Cloudflare 525 (SSL handshake failed)**

<img src="/images/portfolio-writeup/cloudflare_error525.png" alt="525 Error Page" width="500"/>
<br><br>

I searched the Caddy logs for my domain:

```bash
docker compose logs caddy | rg "masoncooley.com"
```

(`rg` is ripgrep, a faster alternative to grep.) 

There wasn't a single mention of the domain, which suggested Caddy had never loaded my Caddyfile changes. Reloading the config fixed it:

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

The corrected `compose.yaml` volumes:
 
```yaml
volumes:
  - ./conf:/etc/caddy
  - /var/www:/srv
```
 
And the corrected line in the Caddyfile:
 
```Caddyfile
root * /srv/portfolio
```

After that, the site loaded (***Note: this was pre-theme change to hugo-profile***).

![Successful display of portfolio](/images/portfolio-writeup/successful_homepage.png)

## Hugo Migration to Local Machine 

After getting this far setting everything up on the VPS, I realized I could make my entire workflow smoother by running Hugo on my local machine, leaving the VPS to only handle the finished builds and GitHub Action.

**Advantages:**
- No need to create an SSH tunnel (or open port 1313) on the VPS to view the Hugo dev server, I can preview `localhost:1313` directly 
- No need to edit any `.md` files over SSH, everything can stay local
- GitHub SSH credentials can stay on my PC instead of the VPS

First, I installed Hugo on my local machine (after checking that the dnf version is v0.158.0 or newer):
```bash
sudo dnf info hugo
sudo dnf install hugo
```

Copy project files over from the VPS:
```bash 
rsync -av --exclude public --exclude resources user@VPS-SERVER:~/portfolio/ ./
```

Delete `publishDir` from `hugo.toml`, since the build output now comes from GitHub Actions instead of this machine.

Check that everything works:
```bash 
git status
hugo server -D
```

To get the Hugo theme to work, I had to remove the theme from Git cache and re-add it:
(*Note: this was before I switched themes to hugo-profile*)
```bash 
git rm --cached themes/ananke
git submodule add --force https://github.com/gohugo-ananke/ananke themes/ananke
```

## Version Control and Automated Deployment

### GitHub Setup

To start, I set up my local Git config:
```bash
git --version
git config --global user.name "Mason Cooley"
git config --global user.email "mason@masoncooley.com"
git config --global init.defaultBranch main
```

Create a new SSH key to use with GitHub:
```bash
ssh-keygen -t ed25519 -C "mason-desktop"
cat ~/.ssh/id_ed25519.pub
```

Add the `cat` output into GitHub at *Settings → SSH and GPG keys → New SSH key* and test the key:
```bash
ssh -T git@github.com
```

I created a new GitHub repo at `masoncooley/portfolio` with README, .gitignore, and license **unchecked**

Add a .gitignore file in the local Git repo (so Hugo build output stays out of the repo):
```bash
public/
resources/_gen/
```

Publish first commit to GitHub:
```bash
git add -A
git commit -m "Initial Hugo Site"
git remote add origin git@github.com:masoncooley/portfolio.git
git push -u origin master
```

### GitHub Action Workflow 

I created a file in the portfolio dir named `.github/workflows/build.yaml`:
```yaml
name: Build site

on:
  push:
    branches: [master]
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: build
  cancel-in-progress: true

env:
  HUGO_VERSION: "0.165.0"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true

      - name: Install Hugo
        run: |
          wget -q "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
          sudo dpkg -i "hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
          hugo version

      - name: Build
        run: hugo --gc --minify --baseURL "https://masoncooley.com/" --destination public

      - name: Publish to deploy branch
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          cd public
          git init -b deploy
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A
          git commit -m "Build from ${GITHUB_SHA}"
          git push --force "https://x-access-token:${GH_TOKEN}@github.com/${GITHUB_REPOSITORY}.git" deploy
```

What it does:
- Runs a checkout on the repo, including the theme's submodule 
- Downloads Hugo v0.165.0 from the official Hugo GitHub releases, then installs the .deb
- Builds the site into `public/`
- Initializes a `deploy` branch inside of `public/`
- Commits the built files to `deploy` and force-pushes them

### VPS Preparation for Workflow

Install necessary packages for workflow:
```bash
sudo apt install -y git rsync
```

Add a new dedicated `deploy` user with no password or name:
```bash 
sudo adduser --disabled-password --gecos "" deploy
```

Make a new directory for `deploy` branch files to be stored:
```bash 
sudo mkdir -p /opt/portfolio-deploy
```

And give the `deploy` user ownership of the directories it needs to write to:
```bash 
sudo chown deploy:deploy /opt/portfolio-deploy
sudo chown -R deploy:deploy /var/www/portfolio
```

### Git Pull Script & Cronjob

I chose a pull-based deploy on purpose: the VPS fetches the built site from a public repo, so GitHub never holds SSH keys or other credentials for my server, and a compromised GitHub account can't be used to log in to it.

Create a script (`/usr/local/bin/portfolio-pull.sh`) to pull files from the public repo:
```bash 
#!/usr/bin/env bash
set -euo pipefail

REPO="https://github.com/masoncooley/portfolio.git"
SRC="/opt/portfolio-deploy"
WEB="/var/www/portfolio"

if [ ! -d "$SRC/.git" ]; then
  git clone --depth 1 --branch deploy "$REPO" "$SRC"
fi

cd "$SRC"
git fetch --depth 1 origin deploy
git reset --hard origin/deploy

# Safety check: never wipe the live site with a broken build
test -f "$SRC/index.html" || { echo "index.html missing, aborting"; exit 1; }

rsync -a --delete --exclude '.git' --chmod=D755,F644 "$SRC"/ "$WEB"/
```

Change permissions on the script:
```bash 
sudo chmod 755 /usr/local/bin/portfolio-pull.sh
```

Test script manually:
```bash 
sudo -u deploy /usr/local/bin/portfolio-pull.sh
ls /var/www/portfolio
```

My built site files appear after the `ls` and I can even go to my public domain and see them:

![Successful display of public portfolio](/images/portfolio-writeup/new_portfolio_homepage.png)

Create a scheduled cronjob as the `deploy` user to execute the pull script every 2 mins, so changes go live within a couple of minutes of a push:
```bash 
sudo -u deploy crontab -e
```

```
*/2 * * * * flock -n /tmp/portfolio-pull.lock /usr/local/bin/portfolio-pull.sh >> /home/deploy/pull.log 2>&1
```
`flock` prevents overlapping runs and the log output will help while debugging

Here's the entire workflow from edit to published changes:

<video controls preload="metadata" width="100%">
  <source src="/videos/github_action_demo.mp4" type="video/mp4">
  Your browser doesn't support embedded video.
</video>

And you can see the change reflected on the public website:

![Successful GitHub Action Test](/images/portfolio-writeup/successful_gh_action_test.png)

--- 


## Allowing Certain Bot Traffic
*(Updated 12/12/26)*

I kept getting this error when I tried to add my portfolio website as a Featured post on my LinkedIn page:

![LinkedIn Error](/images/portfolio-writeup/linkedin_error.png)

I had a good feeling my Cloudflare rules were blocking LinkedIn from viewing my page, so I looked in **Security > Analytics > Events** 

![Cloudflare log of LinkedIn being blocked](/images/portfolio-writeup/cloudflare_blocking_linkedin.png)

To fix this, I made an edit to the `Block known bots` security rule I have set up for the `masoncooley.com` domain:

![New Cloudflare security rule](/images/portfolio-writeup/NEW_block_known_bots_cf_rule.png)

This covers both the LinkedIn bot (Page Preview category) and search engine bots, allowing my page to appear in search results.

I even discovered a [LinkedIn Post Inspector Tool](https://www.linkedin.com/post-inspector/) that allows me to view site metadata in the same way the LinkedIn bot does: 

![LinkedIn post inspector](/images/portfolio-writeup/linkedin_post_inspector.png)

---

## What I Learned

- Read the version requirements before following a quick start guide, especially when installing from a distro package manager.
- A Caddy reload re-reads the config but won't apply Docker volume changes. Those need the container recreated.
- When a service is misbehaving, check the logs first. The complete absence of my domain in the Caddy logs told me more than any error message did.
- Most of my 404 troubleshooting came down to one thing: verifying that the paths on the host, in the container, and in the config all agree.

## What's Next

- Write-ups for my other projects 
- Pages to highlight parts of my homelab 
- Continue to tweak the appearance of the portfolio


