# Flow for updating translations
1. Run `composer run-script collect-translations`
1. Open the `src/SuplaBundle/Resources/translations/messages.XX.yml`, where `XX` is the language you want to update.
1. Collect all of the strings below the `Translations below are missing.` comment (at the end of the file).
1. Send them for translating.
1. When you receive the translations, delete all missing strings from `yml` (i.e. strings below `Translations below are missing.` comment).
1. Paste the new translations.
1. Run `composer run-script collect-translations` again.
1. Ensure that the `missing` section of the file is now empty.

# Marking translations in sources

TODO