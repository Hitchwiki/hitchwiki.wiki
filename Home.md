# Hitchwiki
_The Hitchhiker's Guide to Hitchhiking the World_

[Hitchwiki](http://hitchwiki.org/) is a collaborative website for gathering information about [hitchhiking](http://hitchwiki.org/en/Hitchhiking) and other ways of extremely cheap ways of transport. It is maintained by many active hitchhikers all around the world. We have information about how to hitch out of big cities, how to cover long distances, maps and many more tips.

# Development howto
- See [INSTALL.md](https://github.com/Hitchwiki/hitchwiki/blob/ansible/INSTALL.md) and [this ticket](https://github.com/Hitchwiki/hitchwiki/issues/172) to set up the [backend](https://github.com/Hitchwiki/hitchwiki/issues?q=is%3Aissue+is%3Aopen+label%3Abackend) with [Ansible](https://github.com/Hitchwiki/hitchwiki/tree/master/scripts/ansible).
- To tweak the [frontend](https://github.com/Hitchwiki/hitchwiki/issues?q=is%3Aissue+is%3Aopen+label%3Afrontend), try https://beta.hitchwiki.org and use the browser specific development tools.

## Configs
* Everything is under `./configs`

## Import/export SemanticWiki pages
* Pages are listed at `./scripts/pages/_pagelist.txt`.
* Run `sh ./scripts/import.sh` to _import_ pages (currently does this only for dev Vagrant).
* Run `sh ./scripts/export.sh` to _export_ pages (currently does this only for dev Vagrant).
* By default import/export script will process all the pages listed at _pagelist.txt, but if you need just one page, call script with pagename, for example: `sh ./scripts/import.sh "Form:Spot"`.

## Adding new language
* Add it to `./configs/languages.ini`
* Run `sh scripts/language.sh code` where `code` is two letter language code, eg. `de` for Germany