# Idea
Merge LingQ with Anki spaced repetition and Duolingo guessing games into one local server app, driven by Python and Angular.

I experienced that each of these apps lack something crucial.

- Duolingo's game approach lack Anki's spaced repetition algorithm
- Anki can be boring and you need a very good card deck with audio and images
- LingQ is perfect for massive input, but it does not help you to learn the few words which repeats frequently in a focused way (this would improve the entire experience a lot)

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

# Structure
- Course has many texts, linked together like a tree, a main trunk and different branches (substories). The Course represent a main theme, therefore study a course helps to remain inside a bigger context.
- A text has many sentences. Each text follows a smaller context.
- Each sentence has words and a comment on its meaning and a translation. A sentence can have a picture, which displays the action or situation.
- Each word has multiple translations, a picture, links, commentary.

Consequently importing a text allows you to learn it inside the context of a course, following the flow of a story and substories. Completing a text stores a date and time, so you can if you want repeat the text after some time and see how easier it now to understand.

Reading a sentence gives you the opportunity to mark single words as (1) COMPLETELY NEW, (2) RECOGNIZED, (3) GOOD, (4) LEARNED.

Marking words has consequences. They receive points with time markers, so algorithms are able to identify difficult words.

IMAGES Url(s) can be linked to a word and phrase, in order to give you visual context.

IF a **difficult word** is a **very frequent word**, according to Zipf's law, then the app helps you to learn it more frequently - In this case note, that **Zipf's law** means the frequency throughout the entire language course of the student, not of the entire language itself (which is too difficult to analyze).

HELPING to learn a word faster is done by embedding the word into branches of the story, into guess games more frequently, into typing and other modes for learning. PHRASES with this word will be used to repeat as spaced repetition cards, embedding it into context. The student will remember the context.

It will also show you the foreign word and all similar words according to the same word translated in your language.

The user can mark words himself as extremely difficult, if they are repeatedly forgotten and ask to force them to be repeated.

Each word has characters, these allow us to give the student the possibility to write it or click the parts of the word, character by character, in order to learn it like a game.

According to this structure the tables will be created.

# Statistics
- Study time today, this week, this month, last 3 months, last 6 months, 1 year, 2 years
- ... many many details
- Known Words and how many of them are inside the 2000 and 5000 and 10000 most common words of the language you learn
- 

# Export
- as JSON, with Media Files in one Zip

# Import
- from URL, example from Github Repo, or Website
- spezialized importer for specific websites like Wikipedia and JW.ORG (personal use only)