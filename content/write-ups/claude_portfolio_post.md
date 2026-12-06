+++
date = '2026-12-05T23:15:43Z'
draft = true
title = 'New Portfolio!'
+++


To build my portfolio website, I'll be using __Hugo__, a popular open-source static site generator.


## Hugo Installation and Initial Setup 

Taken from the [Official Hugo Website](https://gohugo.io/getting-started/quick-start/)

- Install Hugo and Git (recommended) using the package manager:

  ```bash
  sudo apt install hugo
  sudo apt install git
  ```

- Verify installed version:

  ```
  root@bert:~# hugo version

  hugo v0.154.5+extended linux/amd64 BuildDate=2026-01-13T19:59:22Z VendorInfo=ubuntu:0.154.5-1
  ```

- Reinstall Hugo using the official GitHub release (this is addressed in the next section):

  ```bash
  wget https://github.com/gohugoio/hugo/releases/download/v0.171.0/hugo_extended_0.171.0_linux-amd64.deb
  dpkg -i hugo_extended_0.171.0_linux-amd64.deb
  hash -r
  ```

  (`hash -r` clears the shell's cached location of the old `hugo` binary)

- Recheck the installed version:

  ```
  root@bert:~# hugo version
  hugo v0.171.0-e665d9eef946c8e6cd67356efff6013a3bb750b7 linux/amd64 BuildDate=2026-11-30T14:21:35Z VendorInfo=gohugoio
  ```

## Creating My Hugo Project

Create a project skeleton in the ***portfolio*** directory on my server:

```bash
hugo new project portfolio
```

> The command above resulted in this error:
> `ERROR no existing content directory configured for this project`
>
> I seem to have missed the line on the Quick-Start page that says "Verify that you have installed Hugo v0.158.0 or later." ***OOPS...***
>
> I proceeded to install Hugo using the official GitHub release (shown in the installation section above)

- Correct output from `new project` command:

INSERT IMAGE HERE 

- Move into the project directory:

  ```bash
  cd portfolio
  ```

- Initializes an empty Git repo in the current directory:

  ```bash
  git init
  ```

- Adds the Ananke theme as a submodule in the `themes` directory:

  ```bash
  git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
  ```

- Append a line to `hugo.toml` to set the current project theme:

  ```bash
  echo "theme = 'ananke'" >> hugo.toml
  ```

- Start Hugo’s development server:

  ```bash
  hugo server
  ```

    - Since the dev server only listens on `localhost` and the port isn't open on my server, I can't yet access the development page in my browser

- Add a test page to my project:

  ```bash
  hugo new content content/posts/my-first-post.md
  ```

    - Everything below the `+++` block was added by me 

INSERT IMAGE HERE

## Configure Caddyfile and `hugo.toml`

Here is my original Caddyfile block (I change the `root` path later in this post):

```Caddyfile
...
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
		Content-Security-Policy "default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:"
		-Server
	}

	handle_errors {
		rewrite * /404.html
		file_server
	}
}
```

`root * /var/www/portfolio` sets the folder files are served from. 
Hugo's `public/` output should go into `/var/www/portfolio`.


```toml
baseURL = 'https://masoncooley.com/'
locale = 'en-us'
title = 'Mason Cooley IT Portfolio'
theme = 'ananke'
```

## Configure DNS & View Dev Webpage

In my Cloudflare DNS settings, create a CNAME for `masoncooley.com` that points to Caddy:

INSERT DNS IMAGE HERE

Run this command to start the Hugo dev web page **(`-D` will include post drafts in the build)**:

```bash
hugo server -D
```

Check that the server is listening on port 1313:

```bash
ss -tuln
```

Output:
```
Netid   State    Recv-Q   Send-Q                                Local Address:Port        Peer Address:Port
tcp     LISTEN   0        4096                                     127.0.0.54:53               0.0.0.0:*
tcp     LISTEN   0        4096                                        0.0.0.0:443              0.0.0.0:*
tcp     LISTEN   0        128                                         0.0.0.0:22               0.0.0.0:*
tcp     LISTEN   0        4096                                        0.0.0.0:80               0.0.0.0:*
tcp     LISTEN   0        4096                                      127.0.0.1:1313             0.0.0.0:*
```

Run this SSH command (on local PC) to route traffic destined for `localhost:1313` to my webserver:

```bash
ssh -L 1313:localhost:1313 -i ~/.ssh/bert root@SERVER_IP
```

After navigating to [http://localhost:1313](http://localhost:1313) on my local PC, I can see `my-first-post.md`:

INSERT IMAGE OF DEV PAGE (first post)

Hugo even *rebuilds the pages* when new changes are detected:

INSERT HUGO CHANGE DETECTED IMAGE


## Configure Hugo Build and Troubleshoot Public Webpage Access

- In order to make sure webpages are publicly accessible after building (aka the web server can read them), I am placing Hugo-built webpages in the `/var/www/portfolio` directory. 
    - This directory is meant to hold world-readable files so they can be served from the web 
    - I execute `echo "publishDir = '/var/www/portfolio'" >> ~/portfolio/hugo.toml` to append a line specifying where I want my published directory to reside
    
- At this point, I assumed I could just run `hugo build` and magically see my webpage on [masoncooley.com](https://masoncooley.com)
    - This was unfortunately not the case :(
- When trying to access the page after building, I got a Cloudflare 525 (SSL Handshake Failed) error 

INSERT ERROR 525 PIC 

- I proceeded to check the Caddy logs to see if there was any indication of an error
    - `docker compose logs caddy | rg "masoncooley.com"` *(`rg` is an improved implementation of grep)*
    - There wasn't a single occurrence of my domain anywhere in the logs... *interesting*
    - This led me to believe that the changes to the Caddyfile from earlier weren't being loaded
- To reload the Caddy config, I ran `docker compose exec -w /etc/caddy caddy caddy reload` (`-w` sets the working dir inside the container)
- After a page reload, the 525 error disappeared but now the Caddy server was returning *404 Not Found*
- The Caddy logs showed `fileserver.(*FileServer).notFound` errors 
    - This indicates that the Hugo-generated files were not accessible by Caddy, either caused by permission issues or an empty directory
    - Since I set `/var/www/portfolio` as the root dir in the Caddyfile, I ran `docker compose exec -w /var caddy ls -a` to check whether that path even existed inside the container
        - This showed that there was no `/var/www` directory at all inside the Caddy container
    - From here, I checked the Caddy `compose.yaml` file to see what path it expects site files to be located at
        - The 2nd volume entry didn't line up with either side: the host path (`/site`) wasn't where Hugo was writing files, and the Caddyfile's `root` didn't match the container path (`/srv`):

          ```yaml
          volumes:
              - ./conf:/etc/caddy
              - /site:/srv
          ```
    - I set it as `/var/www:/srv` since Hugo is placing files at `/var/www/portfolio` on the host 
    - I also changed the root file path in the Caddyfile to `/srv/portfolio`
        - Don't forget to recreate the container (`docker compose up -d`), since a reload doesn't pick up volume changes
        - Then run `docker compose exec -w /etc/caddy caddy caddy reload`

- Now at [masoncooley.com](https://masoncooley.com), I am greeted by my bland, generic home page with the *"My First Post"* entry as expected :)

INSERT IMAGE OF HOME PAGE
