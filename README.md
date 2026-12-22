[Download the deck here](https://github.com/fafner8/Manabi/releases)

Note: the deck is not affiliated with any other project or resource called Manabi.

**Note for Kaishi 1.5K users**: the latest update includes a special tag `Kaishi_word` which allows to suspend in bulk all the words that are also included in Kaishi (for more details go to [how to use the deck]( https://github.com/fafner8/Manabi#how-to-use-this-deck))

**Note on updating from versions of the deck older than v1.5**: due to a mistake I made, updating versions of the deck older than v1.5 from the .apkg file results in card duplication (and I sincerely apologize for this). You can either ignore the newest updates because they mostly change very small mistakes (the only major update was v1.3 that fixed some audio that didn’t work on iOS, and v1.7 added pitch accent graphs), or you can update the deck by manually importing the CSV file from the main branch.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/V8B125XP5W)

# Manabi 2.7k highlights

Manabi is a new Japanese i+1 core Anki deck, which aims to expand and improve upon other existing core decks for beginner learners of Japanese. Manabi is not a simple repackage of the old core 2k/6k decks but rather it makes use of a much wider variety of example sentences, all with audio and furigana, newly re-ordered, that use natural and colloquial language, not available in other core decks. 

<b> Introduces vocabulary following i+1 </b> – All example sentences introduce only one new word per card, with very few exceptions.*

<b> Gradually introduces kanji, one at a time </b> – Starts with simple kanji and gradually introduces words with more complicated kanji, following i+1 for new kanjis (as much as possible).

<b> Rich selection of vocabulary </b> – words drawn from multiple types of content: Netflix subtitles, easy Japanese YouTube channels, slice-of-life anime, and more, covering both colloquial spoken language and more formal and advanced kinds of vocabulary. 

<b> Exhaustive coverage of the most commonly used words, sorted according to frequency</b> – includes over 2,700 words and 1,300 kanji, covering 80%–90% of all the words and kanji most commonly used in everyday life and popular media.

<b> Natural example sentences </b> – all with full audio and furigana, including a lot of common idiomatic expressions and non-textbook grammar.

<b> Beginner-friendly grammar </b> – most of the sentences use only N5–N4 grammar, with added explanatory grammar notes.

<b> The deck is also available with word furigana + audio on the front (with optional romaji field) </b> [You can download the two versions of the deck on the releases page.](https://github.com/fafner8/Manabi/releases/)

Additional features: pitch-accent svg graphs, normalized audio loudness, specifically marked common する verbs and な adjectives, and all new vocabulary highlighted inside the sentences like in Kaishi.

*The example sentences sometimes make use of easily recognizable English-derived katakana words without introducing them in dedicated cards (but some harder katakana words get their own cards).

Card front & back format:

<img width="983" height="540" alt="manabi cards" src="https://github.com/user-attachments/assets/b6b298d7-8e48-4e30-8823-74a53eb4f285" />

Card front of the kana deck:

<img width="490" height="309" alt="manabi kana front" src="https://github.com/user-attachments/assets/1bab8369-602d-4cfc-a886-73edff009675" />

## How to use this deck

For people who finished Kaishi 1.5k there is a special tag `Kaishi_word` that allows to select all the words that are in Kaishi and suspend them in bulk. Go to **Browse** -> open ‘tags’ -> select `Kaishi_word` -> select all the filtered cards and click **Toggle Suspend** or ctrl+j.

The deck presupposes the ability to read hiragana & katakana, and it’s also highly recommended to learn about particles and basic conjugations before doing the deck (or at least study the relevant grammar points as you go). The vast majority of the sentences in the deck only use N5-N4 grammar, and I specifically tried to keep the sentences as short and grammatically simple as possible, with occasional brief notes added to explain grammar points which might confuse beginners.

The most essential parts of grammar, without which it would be very difficult to understand any of the example sentences are as follows:

**Particles**: の, を, に, で, と, も, か, は, が, だ, です

**Verb conjugations**: た-form, て-form (and ている), ない-form, たい form (desire), volitional form (e.g. 行こう/行きましょう), the corresponding conjugations of the ます from, adjective conjugations.

Other conjugations are less essential (you can study them as you go), and lots of other grammar points, that are often taught as such in textbooks, are treated as vocabulary items and you can learn them through the deck.

The deck is also not a substitute to immersion, and you should start immersing as early as possible (or at least after finishing the first 1k cards or so), as immersion helps to reinforce the vocabulary learned through SRS. I believe the advantage of a core deck is that it removes the pressure from needing to mine unknown words in the beginner stages, which can be very overwhelming, making immersion easier and more enjoyable. (but you can also use a separate mining deck alongside Manabi, if you find that effective.)

The deck comes in two versions: the first is kanji oriented (it has only the word in kanji on the front) and the second version focuses on vocabulary and adds furigana and word audio on the front (so you only need to recall the English definition). You can choose either, depending on your learning style and priorities. Both decks include the example sentence on card front like Kaishi does, but the sentences can easily be removed by editing the card's front template (see below).

I would personally recommend to not read the example sentence before attempting to recall the word’s meaning, in order to avoid memorizing the sentence instead of the word. It goes without saying that you are much more likely to be able to recall the word’s meaning and reading "in the wild" if you can recall it without having to see the example sentence. But this doesn’t mean the example sentences are useless, because they can help you understand how the word is used in context and its grammatical role. Additionally, the sentence can serve as a mnemonic if you are able to associate the sentence with the word and recall the sentence (from memory) when you see the word, serving as a reminder for the word’s meaning.

### Customizing the Deck
To remove the front sentence go to **Tools** -> **Manage Note Type** - > select **Manabi** from the list -> **Cards** -> and in **Front Template** delete the old code and copy-paste the following code:
```CSS
{{furigana:Word}}
```
In addition, you can convert the deck into an audio deck to train your listening ability, or reverse the cards to practice recalling the Japanese word from the English definition (Anki also supports typing input to test your answer).
To make the cards audio-only on the front, delete the old code and copy-paste the following into the **Front Template**:
```CSS
{{Word Audio}}
```
If you want to have the sentence audio instead just change the field into `{{Sentence Audio}}`, or put both: `{{Word Audio}}{{Sentence Audio}}`.

Practicing active recall of the target-language vocabulary (in this case Japanese) is known to be a more effective method for remembering the words, particularly to be able to recall them during output. The downside is that it’s harder and more challenging than passive recognition, and it doesn’t train kanji recognition.
If you wish to practice active recall and display only the English definition on the front, delete the old code and copy-paste the following into the **Front Template**:
```CSS
{{Word Meaning}}
```

### Pitch Accent

If you downloaded the deck before and don’t see the pitch accent graphs after updating, when importing the updated deck click on `updates` and make sure that `Merge note types` is checked, and select `Always` for `Update notes`.

Some words have two or more possible pitch accents, either because of grammar or variations between speakers (that exist even within the standard Tokyo dialect). The graphs in the deck always represent the pitch accent heard in the audio to avoid confusion, but it should be kept in mind that words don’t always have the same pitch accent when they pronounced in isolation and within a sentence.

There’s an optional field `{Pitch Number}` (that has to be added manually) where alternate pitch pronunciations are included for words where such exist, indicated by the NHK pitch dictionary number notation.

### Parts of Speech

All words include POS labels (including verb transitivity) that have to be enabled manually to appear on the cards. Add `{Part of Speech}` field to the front or/and back of the card template. 

The POS labels have been imported from [LingoDew core decks](https://www.lingodew.com/anki/) but with many corrections and modifications.

Many Japanese words can have different grammatical uses and therefore fall under multiple POS classifications. I tried to indicate only the most common uses and leave out the more obscure or archaic ones which are often listed in dictionaries.

### Kanji Radicals

The field is disabled by default and needs to be added manually. To enable the field, add `{Kanji Radicals}` to the back template of the card, for example: (adjust font size if needed)

`<div style='font-size: 20px; padding-bottom:10px'>{{Kanji Radicals}}</div>`

You can put the field anywhere in the card, for example under the notes or the kanji word itself.

In version 2.0 of the deck an entirely new radical/component system has been added (KANJIDIC2 was used before), largely based on Wanikani, but with modified component labels to better reflect the traditional names of the radicals.

## Why this deck was created, and how it differs from other core decks

[Kaishi 1.5k](https://github.com/donkuri/kaishi) is currently the most popular beginner deck (and deservedly so), but although it’s very well-put together, it still falls short in several respects which I believe justified making yet another core deck (see below). For this reason, the deck is not just a fork or expansion of Kaishi but was built from scratch, with everything being newly reordered, and a lot of added new sentences and audio from sources that weren’t used by Kaishi (including in the first 1.5k words). There’s still naturally a lot of overlap with Kaishi because the deck, just like Kaishi, draws from the same pool of sentences from the core 6k & Tango decks (which ultimately come from the iKnow website) since they have high quality audio recordings by professional voice actors.

The deck attempts to solve two main problems which I found with Kaishi:

The first issue is the fact that the example sentences used by Kaishi often introduce unknown words (or worse, unknown kanji), that is, words that haven’t been taught in previous cards (the so-called i+1 or n+1 principle), something that seriously undermines the usefulness of the example sentences. With very small exceptions, Manabi strictly follows i+1, and goes even further by trying to do the same with regard to kanji. For example, one of the earliest words that Kaishi teaches is 勉強 (card 10), but not only is the word not in the top 10 most used words, there are other words you could introduce first (like 強い), before introducing the two kanjis all at once. Whenever possible, I tried to avoid introducing 2 new kanjis per card, and as a result, only 70 cards in the whole deck introduce 2 new kanjis at once, and no single card introducing more than 2 new kanjis.

The other major thing I tried to improve upon is word selection and ordering. Kaishi already has pretty good vocabulary selection, but it’s still too small for a true ‘core’ deck, lacking in some important high frequency words, while introducing some lower-frequency words too early (for example, some very important words don’t appear in the deck at all like 喋る, 泳ぐ, 安い, 天気, ばれる and there are no separate cards for 暑い, 医者, 靴, 値段 etc.). To give you an idea, over a third of Manabi’s first 1,500 words were not included in Kaishi, and many of the words in Kaishi were moved to a lower rank in Manabi (while some words from Kaishi didn’t even make it into the deck, despite its size, because they were too low-frequency.) 

To my knowledge, the creators of Kaishi relied on a single frequency list (JPDB) which is too heavily  skewed towards anime (and also had some strange rankings even compared to other frequency lists based on anime), and to achieve a better word selection and ranking, my approach was to rely on several frequency lists drawn from different kinds of sources: Netflix subs, captions from easy Japanese YouTube channels, SOL anime, and unscripted conversations, in order to achieve a balanced and exhaustive selection of words found both in fictional media and naturally spoken language. This is important because when you examine different frequency lists, there’s a group of around 2,000 words that consistently comes on top, and which account for between 80% and 90% coverage of all the vocabulary most frequently used in everyday life and popular media. This is the reason I made the deck larger than Kaishi. The first 2k words will cover pretty exhaustively the vocab most commonly found in casually spoken language and relatively easy-level anime (e.g. slice-of-life). The last 700 words aim to expand the coverage for more advanced types of content. The deck will also teach you 1,300 kanjis which will give you similar percentage of coverage for the written language (between 80% and 90%).

Another relatively small issue in Kaishi is poor audio quality for some words and sentences. I tried to find better audio recordings whenever possible, and particularly word audio was carefully selected from the best available sources, improving upon the audio in Kaishi for a large number of words.

## How this deck was made

The majority of the sentences and audio used in the deck come from the old core 2k6k decks (which originate from the iKnow website). Additional sentences came from multiple other decks taken found in ankiweb (credited below), and occasionally anime and video games. The basic vocabulary selection and English translations were taken from the core 6k and [Kaishi 1.5k](https://github.com/donkuri/kaishi) decks. This however was only the starting point and the selection of vocabulary was greatly expanded using other sources like frequency lists. The English translation were in many cases improved when needed, primarily by consulting Jisho. The final ordering of the cards is a result of complicated balancing between frequency ranking and constrains from available example sentences for a given vocab.

Some of the frequency lists I used to order the cards are: [Netflix](https://docs.google.com/document/d/1IUWkvBxhoazBSTyRbdyRVk7hfKE51yorE86DCRNQVuw/edit?tab=t.0](https://docs.google.com/document/d/1IUWkvBxhoazBSTyRbdyRVk7hfKE51yorE86DCRNQVuw/edit?tab=t.0)), [anime](https://docs.google.com/spreadsheets/d/1xeG-b85EHwo-yUDgwDLuWyYdwtnDgJAzr3VTmteMOaA/edit?gid=1886769620#gid=1886769620), [Jo-Mako's Japanese Guide](https://docs.google.com/spreadsheets/d/1z3Wc85VuDhjgjy1s_zgbGx2daaOoqm0s/edit?gid=893750221#gid=893750221). Other lists I generated myself using YouTube captions from easy Japanese channels and SOL anime.

I addition, Kaishi’s notetypes and formatting were reused, with some modifications.

Nothing in this deck is AI generated, except when I relied on AI to help me build various python scripts for ordering the cards, generating furigana and proofing. The furigana was generated using Mecab + UniDic + JMdict (and then checked and proofed). 

The pitch accent graphs were generated using data imported from the NHK pitch dictionary. Kaishi pitch data was used for proofing. When choosing the correct pitch accent to match the audio for words that have more than one possible pitch accent, I used spectrograms to visually verify the pitch in the audio.

The kanji radical lists were generated using JMdict.

I’m the only person who’s been involved in making this deck (aside from small consultations), so if you wish to volunteer to help me further proof the deck you can contact me at fafner1988@gmail.com 

If you found this deck helpful, please consider making a donation. Your support will greatly help me keep maintaining and improving the deck.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/V8B125XP5W)

# Credits

The example sentences and audio recordings were taken from the following decks: Core2k6k, Core10k, Tango, [Kaishi 1.5k](https://github.com/donkuri/kaishi), 4,217 Japanese Sentences, glossika, A Frequency Dictionary of Japanese, JLPT N5 Kanji JPod101, jpdb, and a few anime, video game and TV shows soundtracks.
