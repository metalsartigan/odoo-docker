# Odoo version bumps

This repo is a fork of [odoo/docker](https://github.com/odoo/docker). Before bumping or updating
the Odoo version or release in any Dockerfile:

1. Fetch upstream master: `git fetch https://github.com/odoo/docker.git master`.
2. Show the user what it brings: `git diff master...FETCH_HEAD`.
3. Propose merging it, and wait for approval before merging.
4. Only then bump on top, if a newer nightly than upstream's is wanted.
