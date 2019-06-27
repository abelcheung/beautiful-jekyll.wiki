One would notice `Gemfile` and friends are removed from this repository,
and even `Dockerfile` is gone. I'm using `docker-compose` for local
development, and all these files are no more necessary. Upstream
projects already supply a suitable environment for theme development.

# docker-compose on Docker Desktop

Using `docker-compose` is one of the easiest way for local testing of Jekyll
themes, especially on Windows where Jekyll isn't officially supported.
(Note that Mac and Linux has relatively better Ruby support, so users have
more choice) With existing jekyll docker image it is a breeze to get the
theme running, all the while keeping your system free from Ruby installation
(which involves quite some work to get Jekyll usable on Windows).
Here is an example `docker-compose.yml`:

```yml
version: '3'
services:
  mysite:
    image: jekyll/jekyll:pages
    environment:
      - JEKYLL_ENV=production
    command: jekyll serve --config _config.yml,_config-dev.yml
    ports:
      - 4000:4000
    volumes:
      - .:/srv/jekyll
```

**BEWARE of a few points below:**

1. Here I used an extra `_config-dev.yml` to override `_config.yml` in
   local testing. One is free to choose whatever method suitable for taste,
   like using any other file name, or even modify `_config.yml` manually.

2. This config assumes all of `docker-compose.yml`, `_config.yml`
   and `_config-dev.yml` are placed on root of git repository folder.
   Moving `docker-compose.yml` out of repo is possible, but the `volumes`
   setting has to be changed accordingly, replacing current folder (`.`)
   with correct repo folder location.

3. `JEKYLL_ENV` environment variable defaults to 'development', and
   `site.url` would be forcefully set to `http://0.0.0.0:4000/` as result.
   (This is a Docker imposed change, not Jekyll) If you want to use
   specific hostname or IP address in `site.url`, setting `JEKYLL_ENV`
   to any other value suffices, not necessarily 'production'. This setting
   is particularly important for link pointing to website home; pointing
   to `http://0.0.0.0/` isn't going anywhere.

With Docker properly set up to make use of native system (Linux, or WSL
&ndash; Windows Subsystem for Linux), it is a matter of

```
$ cd (your-project-folder)
$ docker-compose up
Creating github_mysite_1 ... done
Attaching to github_mysite_1
mysite_1  | ruby 2.6.3p62 (2019-04-16 revision 67580) [x86_64-linux-musl]
mysite_1  | ......

# Test your site on http://localhost:4000/
```
<kbd>Ctrl</kbd><kbd>C</kbd> (when the dust settles...)
```
$ docker-compose down
```

# Docker-toolbox on older Windows and Mac

It's a bit involved for Docker-toolbox, which uses Virtualbox for its backend.
One of the major obstacle is, it's very probable for docker container to fail
accessing host folder, since shared folder inside Virtualbox image is not
properly configured. To alleviate the problem, one can follow
[the guide written by Charles Stover][1], which is briefly:

[1]: https://medium.com/@Charles_Stover/fixing-volumes-in-docker-toolbox-4ad5ace0e572

1. Use Virtualbox UI, turn off virtual machine (alternatively, run
   `docker-machine stop`, but next step needs Virtualbox anyway)
2. Configure custom shared folder, making your git repository available to
   the VM (say, `/mysite` mount point inside VM)
3. Modify `docker-compose.yml` to use bind mount instead of accessing
   host folder. Exmaple config using bind mount would look like:

```yml
version: '3.2'
services:
  mysite:
    image: jekyll/jekyll:pages
    environment:
      - JEKYLL_ENV=production
    command: jekyll serve --config _config.yml,_config-dev.yml --force_polling
    ports:
      - 4000:4000
    volumes:
      - type: bind
        source: /mysite
        target: /srv/jekyll
```

**BEWARE:**

1. Jekyll `--watch` behavior (default since 2.4) won't work by itself on Virtualbox
   shared folder, [`--force_polling` is also needed][2].
2. Notice the version bump; 3.0 and 3.1 don't support bind mount.   

[2]: https://stackoverflow.com/a/23084706
