# MageBox — Command & Config Reference

## Project lifecycle
```bash
magebox status            # what's running for this project
magebox check             # health & dependency check
magebox start             # start services (native PHP/Nginx + Docker services)
magebox stop
magebox restart
magebox start --all       # / stop --all : every MageBox project
```

## Custom commands (from .magebox.yaml)
```yaml
commands:
  cache: "php bin/magento cache:flush"          # simple string
  reindex:
    description: "Reindex all indexes"           # described form
    run: "php bin/magento indexer:reindex"
  deploy:
    description: "Full deployment"
    run: |                                       # multi-line
      php bin/magento setup:upgrade
      php bin/magento setup:di:compile
      php bin/magento setup:static-content:deploy -f
```
Run any of them: `magebox run <name>` (e.g. `magebox run deploy`).

## Shell, logs, database
```bash
magebox shell                       # project shell (correct PHP/env)
magebox logs nginx | php | mysql
magebox db shell
magebox db import dump.sql
magebox db export                   # -> backup.sql
magebox db snapshot create
magebox db snapshot restore <name>
```

## Onboarding
```bash
magebox clone <project>             # clone repo + composer install
magebox clone <project> --fetch     # also pull DB + media
magebox fetch                       # pull & import DB (from project dir)
magebox fetch --media               # also media
magebox sync                        # update DB + media
magebox sync --db | --media
magebox init                        # init MageBox in current dir
magebox new <name> -q --hyva        # new store (quick, Hyvä)
magebox bootstrap                   # one-time host setup
```

## PHP control
```bash
magebox php 8.3                     # switch version (writes .magebox.local.yaml); restart after
magebox php isolate                 # isolated PHP-FPM master for this project
magebox php ini                     # per-project php.ini settings
magebox php opcache                 # OPcache settings
magebox php system                  # PHP_INI_SYSTEM-level settings
magebox xdebug on | off | status    # off = faster
magebox dev | prod                  # development / production mode
php bin/magento ; composer install  # wrappers auto-detect project PHP version
```

## Config merge (.magebox.yaml + .magebox.local.yaml)
`.magebox.local.yaml` is personal/gitignored and overrides the committed file:
```
.magebox.yaml (committed)     .magebox.local.yaml (personal)     merged result
php: "8.2"                    php: "8.3"                          php: "8.3"
services: { mysql, redis }    services: { redis: false }          mysql on, redis off
env: { MAGE_MODE: developer } env: { XDEBUG_MODE: debug }          both keys present
```
Apply personal tweaks (PHP version, Xdebug, disabling a service) **only** in
`.magebox.local.yaml` — never by editing `.magebox.yaml`.

## Scope note
This reference deliberately omits `magebox test …` and team-server administration internals
(`magebox server`, CA management). Testing/quality lives in the `qoliber-magento-quality` plugin.
