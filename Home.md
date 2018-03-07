Welcome to the colournaming wiki!

# Procedure for updating the translations

You will need to setup a virtualenv with pybabel installed before performing this.  `[column]` should be replaced with the spreadsheet column of the language you are updating e.g. D for Russian. `[lang]` should be replaced with eg 'ru'

```
cd /path/to/colournaming
source venv/bin/activate
git fetch
git checkout develop
git pull
python make_translation.py /path/to/Translation_sheet_all_languages.xlsx [column] messages.pot colournaming/translations/[lang]/LC_MESSAGES/messages.po
pybabel update -i messages.pot -d colournaming/translations
git add colournaming/translations
git commit -m "Updated translations"
git push
```

Check the translation on https://dev.colornaming.net.  If the dev site is correct then merge the develop branch into the master branch.

## Gotchas
* There must be no line-breaks in the translated text
* The translation must include any HTML found in the English version
* Translators should use HTML entities where necessary

# SSL

The SSL certificates are provided by Let's Encrypt.  The certificates need to be refreshed every 3 months.  A cronjob is configured on the server to restart the router container once a month which should update the certificates if necessary.

# CI

Testing and deployment is automated on CircleCI.  Changes pushed to the develop branch will update https://dev.colornaming.net, changes to the master branch will update the main site.