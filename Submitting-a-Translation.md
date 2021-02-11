We are looking for users to help us translation PPJA into the following languages:

- German (de)
- Spanish (es)
- Brazilian Portuguese (pt)
- Russian (ru)
- Japanese (ja)
- Simplified Chinese (zh)
- Italian (it)
- French (fr)
- Korean (ko)
- Turkish (tr)
- Hungarian (hu)
- Thai (th) *Thai is within the games code but is not listed as a supported language.

All translation submissions must follow the translation guide listed below (after 11/26/2019). Any translations that are submitted/uploaded without following this guide will not be included or asked to be taken down. Translations completed prior to SDV 1.4 have been merged into the main PPJA files.

Want to translate an unsupported language? More information can be found at the end.

**If you notice your translations messed up/changed I apologize. For languages that don't use a Latin alphabet Github seems to get confused and not reflect the change.** If I have to manually go in and fix merge conflicts it's hard for me to tell the difference & if it needs corrected.

## Translation Guide

- If you need to learn how to submit a pull request on github, please visit [this](https://help.github.com/en/desktop/contributing-to-projects/creating-a-pull-request) link if you're having trouble.
- [How translations work in Json Assets](https://github.com/spacechase0/JsonAssets/blob/master/README.md#localization)
- If the object already includes a section for translations, fill in the language you are translating in the appropriate line.
- If the object does not already include a section for translations, below are the translation templates. See the [Json Assets Read Me](https://github.com/spacechase0/JsonAssets/blob/master/README.md#localization) for more information on which block corresponds with what.
- **Make sure to remove the `//` before the line for the language you're using.** The `//` tells CP to ignore that line.

### Sapling

```
"SaplingNameLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
    },
"SaplingDescriptionLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
    }
```

### Seed

```
"SeedNameLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
    },
"SeedDescriptionLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
    }
```

### Everything Else

```
"NameLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
     },
 "DescriptionLocalization": { 
    // "es": "",
    // "ko": "",
    // "de": "",
    // "fr": "",
    // "hu": "",
    // "it": "",
    // "ja": "",
    // "pt": "",
    // "ru": "",
    // "tr": "",
    // "zh": "",
    // "th": "",
    }
```

## Translation of an unsupported language

While SDV does a great job at including a wide variety of languages, we understand it may not support your language. We encourage users to still complete these translations and we will upload them on the official PPJA pages as optional files. If we get enough unsupported language submissions these will likely be merged into "Mega Packs" for that language & a new translation hub will be created.

Please reach out to Paradigmnomad with your completed translation.

## Translation FAQ

#### Q: Do I need to translate every pack?
  - A: No! We're thrilled if you only translate one pack. Every little bit helps! 

#### Q: Can I partially translate a pack?
  - A: While we'd prefer if you could translate the entire pack at once, we understand some packs are large and may not be able to be completed by one person. We will happily take anything you have translated. Only officially supported languages will be accepted for partial translations. Unsupported languages must have the pack complete.

#### Q: I noticed an error, can I submit a correction?
  - A: Yes! We have native speakers helping us translate but sometimes we have to use Google Translate to fill in gaps/test. Please submit any corrections!

#### Q: How do I see what needs translated still?
  - A: The easiest way is to look through the [artist credits](https://github.com/paradigmnomad/PPJA/wiki/Artist-Credits#translations) under Translations and see if there is a name next to the pack you're looking to translate. Alternatively if you're looking to help fill in missing translations you can us Regex in a program like [Sublime Text](https://www.sublimetext.com/) to find any translation sections prefixed with `//`. For example: `// "es": "",` is still missing a translation. Sublime Text breaks it down in the search results so you can see exactly how many `// "es": "",` there are and where they're located. See [Sublime Text Search and Replace documentation](https://sublime-text-unofficial-documentation.readthedocs.io/en/latest/search_and_replace/search_and_replace_overview.html).

#### Q: I used Google Translate. Is that alright?
  - A: It depends. If there is one word or two that's alright but we highly encourage users who are both fluent in English and their native tongue to provide us translations. Google Translate gets A LOT of things wrong.

#### Q: I noticed some translations are missing. Is that intentional?
  - A: When new items are added it takes awhile to get translations. Please submit any if you can contribute.

#### Q: What languages do you need the most?
  - A: Italian translators are needed the most out of all the officially supported languages. 

#### Q: Can I submit a translation for Tailor Mouse?
  - A: Yes! These are handled a bit differently since they don't use JA but rather the `language` condition in Content Patcher and i18n for other frameworks. If you're not sure on how to do this please reach out to paradigmnomad with your translation and I'll get it added into the main version.

#### Q: Why did you ask me to remove my uploaded translation from Nexus? Isn't it allowed?
  - A: Translations often become outdated very quickly due to how often PPJA is updated. This can cause errors. By merging translations into the main file we prevent old versions floating around. Sometimes translation uploads slip through the cracks which is why you may see some on Nexus still. These versions are very outdated and it is not recommended to use them.