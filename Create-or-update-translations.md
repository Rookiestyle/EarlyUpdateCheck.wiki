# Create translation
* Download *EarlyUpdateCheck.template.language.xml*
* Save as EarlyUpdateCheck.\<language identifier\>.language.xml - example: EarlyUpdateCheck.de.language.xml
* Translate relevant texts (optional: Remove texts that don't require translation)
* Change value of *TranslationVersion* to 1: `<TranslationVersion>1</TranslationVersion>`
* Add a line to *version.info* `EarlyUpdateCheck!<language identifier>:1` - example: `EarlyUpdateCheck!de:1`
* Create a pull request

# Update translation
* Download existing translation file
* Update relevant texts
* Increase value of *TranslationVersion* by 1 - example: `<TranslationVersion>1</TranslationVersion>` -> `<TranslationVersion>2</TranslationVersion>`
* Update *version.info* by increasing the translation file's version - example: `EarlyUpdateCheck!de:1` -> `EarlyUpdateCheck!de:2`
* Create a pull request

Other users of this plugin will benefit from updating the version.info file as they will then be notified of a new/updated translation.