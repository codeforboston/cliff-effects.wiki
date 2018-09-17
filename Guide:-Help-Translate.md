# Translating for Non-native-English Readers

## New Instructions

**The instructions below are old.** Use google folder now. Instructions are in every doc at the top. Let us know if they need to be made more clear: https://drive.google.com/drive/folders/1QDCwxmTWZ8-9nLUg_b0M47UYaHXFR3n0

-----------------
## Old Instructions

Thanks for helping with our localization project. Follow these instructions to contribute a new translation.

0. If you haven't yet, make sure to fork the project on GitHub and get it set up locally on your computer (see: [Getting Started with Github and Forks](https://github.com/codeforboston/cliff-effects/wiki/Guide:-Getting-Started-with-Github-and-Forks)).
1. Find the two-letter code for the language you want to translate into on this page: [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
2. In `src/localization/`, make a copy of `en.js` called `[your language code].js` (for example, if you're translating into German, it would be `de.js`).
3. At the top of your new file, change 'English' to the name of your language (_in that language_, for example 'Deutsch', not 'German'). Also change 'en' to the two-letter code for your language.
4. Update the `all.js` file:

    - Under the block of lines starting with `import EN from './en';`, add a line for your language, replacing the language code in both places. For instance, for German, you would add the line `import DE from './de';`. 

    - Similarly, add a line for your language in the block of lines starting with `en: EN,`; for example, for German, you would add the line `de: DE,`, before the ending curly bracket (`};`).

5. Back in your newly copied file: after `'langCode:'`, the rest of the file contains a series of short text "keys", nested Javascript "objects" (sections enclosed in curly brackets `{}`), and longer text "values". You should translate only the text values into your language. The values are all followed by commas, as opposed to the keys, which are followed by colons. For example, in the following snippet, the **bold** parts need to be translated:

<pre>
export default {
  'langName':    'German',
  'langCode':    'de',
  'currentBenefits': {
    'hasSection8': {
      'label': <strong>'Do you have Section 8 Housing?'</strong>,
      'hint':  <strong>'Section 8 provides rental housing assistance.'</strong>,
    },
    [...]
  },
  [...]
  'about': {
    'header': <strong>'About the Cliff Effects Tool'</strong>,
    'section1Header': <strong>'What is this tool for?'</strong>,
    [...]
  }
  [...]
};
</pre>

### If you need more help, feel free to ask someone on our Slack channel. Thanks for your help to make Cliff Effects universally accessible!