Since version 2.0, FUScaBR has multiple language support. Each FUScaBR translation into a language is a JSON file, which is located in `conf/i18n/`.

**To change the current language of your FUScaBR installation, edit the `common.json` file.** Change the `language` entry, entering the [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (2 letters) of the desired language, and change the `languageFile` parameter, entering the path to the JSON file corresponding to the language. Learn more about FUScaBR configuration parameters in [FUScaBR settings](https://github.com/celsou/fuscabr/wiki/FUScaBR-settings).

**In order to have a new translation displayed in your browser, you may need to clear your cache.**

## Adding a new translation

Adding a new translation to FUScaBR is as easy as creating a new JSON file. If you want to translate FUScaBR into your language, see the steps below:

1. Make a copy of an existing translation JSON file (for example, the `conf/i18n/en.json` file), and rename it with the [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for your language (for example, for French, the file name should be `fr.json`).
2. Edit the renamed file, translating the strings to your language:

    - Edit the renamed file, translating the strings to your language. The JSON file of a translation contains several entries with names <ins>corresponding to the FUScaBR modules</ins>. Each of these entries is an object, whose _properties_ <ins>identify an expression</ins> and its _values_ <ins>are the expression translated into a specific language</ins>.

        For example, suppose you have a dummy module called `directions`, this module has the translation keys (properties) `go_left` and `go_right`. In English translation, the JSON file would look something like this:

         ~~~json
         "directions": {
             "go_left": "Go left",
             "go_right": "Go right"
         }
         ~~~
        If you translated this file into Portuguese, for example, it would look like this: 
         ~~~json
         "directions": {
             "go_left": "Ir para a esquerda",
             "go_right": "Ir para a direita"
         }
         ~~~
3. Save the translated file.
4. Change the default language by editing the `language` and `languageFile` entries in `conf/common.json` (optional).


**We would love to receive new translations for FUScaBR.** If you want to send us a new FUScaBR translation, [open an issue](https://github.com/celsou/fuscabr/issues) with the title `Submission of new translation: <subitted language>`. Please note that by submitting new translation files, you agree that we include them in FUScaBR under the terms of the MIT license. Thank you! 