# Incipit / EZID

Wiki sur le projet Incipit dérivant de EZID du CDL.

Le wiki sert à essayer de comprendre et mettre "sur papier" les infos sur le repo.

## Architecture

```.../SITE_ROOT/
    PROJECT_ROOT/
        (this software distribution:)
        LOCALIZATION
        NOTES
        README
        apache/
        code/
        doc/
        etc/
        ezidapp/
        profiles/
        settings/
            ezid.conf.shadow (not included in distribution)
        static/
        templates/
            info/ (separate distribution)
        tools/
        ui_tags/
        xsd/
    db/ (if using SQLite)
        search.sqlite3
        store.sqlite3
    download/
        public/
    logs/
        transaction_log```
