# Hitchwiki
_The Hitchhiker's Guide to Hitchhiking the World_

[Hitchwiki](http://hitchwiki.org/) is a collaborative website for gathering information about [hitchhiking](http://hitchwiki.org/en/Hitchhiking) and other ways of extremely cheap ways of transport. It is maintained by many active hitchhikers all around the world. We have information about how to hitch out of big cities, how to cover long distances, maps and many more tips.

# Development howto

## Configs
* Everything is under `configs/(dev|prod)/`

## Adding new language
* Add it to `configs/(dev|prod)/languages.ini`
* Run `sh scripts/language.sh code` where `code` is two letter language code, eg. `de` for Germany