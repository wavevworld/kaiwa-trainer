# Dialogue guide

Rules for every dialogue in `app/data.js`, whoever writes it — a person or an AI.
The app exists to train conversation, not answers: a dialogue where "me" only
answers questions teaches a questionnaire.

## Format

- One line: `["me"|"he", japanese, romaji, english]`.
- `me` is the user (Vladimir). `he` is anyone else, whatever their gender.
- In the Japanese, wrap the phrase worth memorising in `<b>…</b>` — the reusable
  chunk, not the whole sentence.
- Romaji: lowercase, long vowels with macrons (`ō`, `ū`), names capitalised.
- Translation: natural English, not word-for-word.
- Changing a dialogue's `title` resets its learned mark and orphans local editor
  overrides (the key is `category::title`). Rename only when the content truly changed.

## Conversation rules

1. **Ask back.** When the other person asks about you, "me" returns at least one
   question in the dialogue: `〇〇さんは？`, `先生は、ずっと富山ですか`.
2. **React.** "me" answers news with 相槌, not silence: `へえ`, `なるほど`,
   `そうなんですか`, `いいですね`.
3. **Cushion.** Before an answer that needs thought, a cushion buys time and sounds
   native: `そうですね…`, `実は…`, `えーと…`.
4. **Explain with 〜んです.** Use it where natives would: reasons, background,
   surprise (`仕事で来たんです`).
5. **Stay polite.** です/ます with anyone who is not family or a close friend.
6. **Be modest.** Praise gets a modest answer: `いえいえ、まだまだです`.
   Never a bare `いいえ` — it sounds like an argument.
7. **Ask the way people ask.** `ご出身は？` rather than `どちらの国から来ましたか`;
   short, natural questions over textbook ones.
8. **Have an exit.** Where a misunderstanding is plausible, include a repair phrase:
   `もう一度お願いします`, `どういう意味ですか`, `ゆっくりお願いします`.

## Facts about the user

Only verified facts, never invented ones: age, family, job, years in Japan, food,
reasons for moving. If a dialogue needs a fact that is not known, ask the user.
