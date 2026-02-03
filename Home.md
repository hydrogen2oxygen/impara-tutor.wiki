# Idea
Merge LingQ with Anki spaced repetition and Duolingo guessing games into one local server app, driven by Python and Angular.

So you get ...

- massive input through reading
- learning words inside phrases context
- flexing your learning with little games

It will use some AI features, but not necessarily a must, just an option.

# Features
- [OpenAI](https://platform.openai.com/docs/api-reference/introduction) connection if KEY is available, which can be used to write short stories for the unknown words, to simplify complex text to certain levels (B1 to A2, A2 to A1 and so on). But the user can use any AI to do this manually.
- [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) local connection, for instant translation of words, yet every word once translated will be locally stored in the SQLlite DB
- [Wiktionary](https://www.wiktionary.org) open both translations in special view
- **IMPORT** text from other sources, copy / paste, or hyperlink.
- **TREE STORY NODES**, each node has multiple texts, each node makes part of a nonlinear story tree
- **READ** and mark unknown words. Levels (competely unknown, already seen once, familiar, know) can be marked by the user.
- **WRITE**, repeat words and phrases, type in missing words, type complete phrases and percentage of wrong typed characters displays the success rate
- **Google Translate** Open new Window with URL, example https://translate.google.com/?sl=ru&tl=de&text=беднякам&op=translate