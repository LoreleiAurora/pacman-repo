# pacman-repo

Arch Linux packages for Lorelei Aurora applications. The repo is served
from GitHub Pages at [pacman.l5i.me](https://pacman.l5i.me/), where
`index.html` lists every package; add it to `/etc/pacman.conf` and
install with pacman.

## Setup

```
[lorelei]
SigLevel = Optional
Server = https://pacman.l5i.me/
```

The repo holds both package flavours side by side: release builds and
`-git` builds from each project's `main`. Superseded `-git` builds are
pruned automatically; old release versions stay published and are linked
on the index (installable with `pacman -U`). The signing key is
published as `lorelei.gpg` next to the repo; users who want strict
signing can import it into their pacman keyring and pin the published
fingerprint.

Then run `sudo pacman -Syu`.

## Packages

List and install:

```
pacman -Sl lorelei
sudo pacman -S lorelei/prism-steam-sync           # release build
sudo pacman -S lorelei/prism-steam-sync-git       # dev build from main
sudo pacman -S lorelei/steam-game-watcher         # release build
sudo pacman -S lorelei/steam-game-watcher-git     # dev build from main
```

## Publishing

Packages are built and uploaded by the project repos themselves (see
each repo's `pacman.yml`). The `Publish` workflow in this repo does the
rest: it prunes superseded `-git` builds, signs every package with the
current subkey, rebuilds `lorelei.db` and `lorelei.files` from the
package files in this repo, signs both databases, and regenerates
`index.html`. The db is a pure function of the package files here, so a
publishing race can never leave it out of sync.

## Signing key rotation

The primary key (`45E32C82DE329163B0E47AE3AB52F3230E890BA3`) is a 10-year
key and is never rotated; it lives in 1Password. Signing subkeys expire
after 6 months and rotate with the playbook in
[LoreleiAurora/pacman-repo-key-rotation](https://github.com/LoreleiAurora/pacman-repo-key-rotation):

```
ansible-playbook rotate.yml
```

It generates a fresh subkey, updates the 1Password items, writes the new
secret and fingerprint into this repo's `release` environment,
republishes `lorelei.gpg`, and triggers this repo's `Publish` workflow so
every package and the db get re-signed. A weekly `Expiry check` workflow
opens a reminder issue when the subkey is within 30 days of expiry and
closes it once rotation lands. Fine-grained PATs cannot be created by
API; the playbook checks expiry and prints the renewal link when one is
under 30 days out.
