## How to add new translations

1. Go to `/frontend` run `npm run gettext-extract`.
This command will create or update translations.pot in `frontend/src/resources`.
2. Open this file in a translation editor (e.g. https://poedit.net/) and create a .po file with your translations in `frontend/src/resources`.
3. To compile the .po file into our translations.json run `npm run gettext-compile`.
4. You need to commit the updated translations.json and the .po file.

## How to update translations
1. Go to `/frontend` run `npm run gettext-extract`to get the newest strings.
2. Open the .po file from `frontend/src/resources` in a translation editor (e.g. https://poedit.net/) and click Catalogue > Update from POT file. Select the translations.pot file you just updated.
3. Translate the new text and save the updated .po file.
4. Run `npm run gettext-compile`.
5. Commit the updated .po and the updated translations.json file.
