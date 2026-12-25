> 種別: **stock** — 現在の処理の流れとテーブル構成の図。実装を変えたら図も上書きする

# 処理の流れ / How it works

アプリ全体の画面の流れ(フローチャート)は [README](../README.md#アプリの流れ--app-flow) にある。
ここにはその内側を置く。

The app-level flowchart is in the [README](../README.md#アプリの流れ--app-flow).
This page covers what happens inside it.

## シーケンス図 / Sequence diagram

新出漢字がある回を学び、翌日以降に復習するまで。

Learning a conversation that introduces a new kanji, then reviewing it on a later day.

```mermaid
sequenceDiagram
  actor U as 学習者 / Learner
  participant A as 画面 / Screens<br/>src/app
  participant F as 機能 / Features<br/>src/features
  participant D as SQLite<br/>src/db

  Note over U,D: 学習する日 / Lesson day
  U->>A: 会話文を開く / Open a conversation
  A->>D: getSentence, listKanji
  D-->>A: 会話文と漢字 / Conversation and kanji
  U->>A: 漢字の学習を完了 / Finish the kanji
  A->>F: completeLesson
  F->>D: INSERT lesson_events
  A->>F: pickQuizItem
  F-->>A: 出題する語、または無し / A word, or none
  opt 出題できる語がある / A word is available
    A->>F: recordQuizShown
    F->>D: INSERT quiz_attempts (shown)
    U->>A: 意味を選ぶ / Pick a meaning
    A->>F: recordQuizAnswer
    F->>D: UPDATE quiz_attempts (correct / incorrect)
  end

  Note over U,D: 翌日以降 / A later day
  U->>A: 復習を開く / Open the review
  A->>D: listLessonEvents, listReviewEvents
  D-->>A: 学習と復習の履歴 / Lesson and review history
  A->>F: planTodaysReviews
  F-->>A: 今日復習する漢字 / Kanji due today
  loop 正解するまで1問ずつ / Until every kanji is answered correctly
    U->>A: 意味を選ぶ / Pick a meaning
    opt その漢字への最初の回答 / First answer for that kanji
      A->>F: recordReview
      F->>D: INSERT review_events
    end
  end
```

## 状態遷移図 / State diagrams

### 漢字の復習ステージ / Kanji review stage

各ステージの日数は、次に出題するまでの間隔。ステージはどこにも保存せず、`lesson_events` と
`review_events` から毎回計算する(`src/features/srs/scheduler.ts`)。ステージ1で不正解のときは、ステージ1のまま翌日にまた出る。

The days in each stage are the wait until the next review. The stage is never stored; it is
derived from `lesson_events` and `review_events` every time. An incorrect answer in stage 1 keeps the kanji in stage 1.

```mermaid
stateDiagram-v2
  state "ステージ1 / Stage 1<br/>1日 / 1 day" as s1
  state "ステージ2 / Stage 2<br/>2日 / 2 days" as s2
  state "ステージ3 / Stage 3<br/>4日 / 4 days" as s3
  state "ステージ4 / Stage 4<br/>7日 / 7 days" as s4
  state "ステージ5 / Stage 5<br/>14日 / 14 days" as s5
  state "ステージ6 / Stage 6<br/>30日 / 30 days" as s6
  state "卒業 / Burned<br/>もう出題しない / No more reviews" as burned

  [*] --> s1 : 学習を完了 / Lesson finished
  s1 --> s2 : 正解 / Correct
  s2 --> s3 : 正解 / Correct
  s3 --> s4 : 正解 / Correct
  s4 --> s5 : 正解 / Correct
  s5 --> s6 : 正解 / Correct
  s6 --> burned : 正解 / Correct
  s2 --> s1 : 不正解 / Incorrect
  s3 --> s2 : 不正解 / Incorrect
  s4 --> s3 : 不正解 / Incorrect
  s5 --> s4 : 不正解 / Incorrect
  s6 --> s5 : 不正解 / Incorrect
  burned --> [*]
```

### 推測クイズの記録 / Guess quiz attempt

`quiz_attempts.result` の値。復習のステージには影響しない。

The value of `quiz_attempts.result`. It never affects the review stage.

```mermaid
stateDiagram-v2
  state "shown<br/>表示した / Shown" as shown
  state "correct<br/>正解 / Correct" as correct
  state "incorrect<br/>不正解 / Incorrect" as incorrect

  [*] --> shown : 語を表示 / Word displayed
  shown --> correct : 正しい意味を選ぶ / Right meaning picked
  shown --> incorrect : 違う意味を選ぶ / Wrong meaning picked
  shown --> [*] : 答えずに抜ける / Left unanswered
  correct --> [*]
  incorrect --> [*]
```

## ER図 / ER diagram

- 点線は ID による論理的な参照。**外部キー制約は張っていない**(理由は [data-model.md](data-model.md))。
  図の `FK` も「他の表の ID を持つ列」という意味
- 全テーブルにある `created_at` / `updated_at` は省略した
- 列の正は `src/db/schema.ts`

Dashed lines are logical references by ID. **No foreign key constraints are declared**, so `FK`
only marks a column that holds another table's ID. `created_at` and `updated_at`, present on
every table, are omitted. The source of truth is `src/db/schema.ts`.

| 区分 / Group | テーブル / Tables |
|---|---|
| コンテンツ(同梱・読み取り専用) / Content (bundled, read-only) | `kanji`, `words`, `sentences`, `sentence_lines`, `content_meta` |
| ユーザー状態(端末で生成) / User state (created on device) | `lesson_events`, `review_events`, `quiz_attempts`, `reveal_shown`, `user_settings` |

```mermaid
erDiagram
  kanji ||..o{ words : "含む語 / appears in"
  kanji |o..o{ sentences : "新出漢字 / introduced by"
  sentences ||..o{ sentence_lines : "行 / has lines"
  sentences |o..o{ words : "出会う回 / encountered in"
  sentences ||..o{ lesson_events : "学習完了 / completed as"
  kanji |o..o{ lesson_events : "学んだ漢字 / learned in"
  kanji ||..o{ review_events : "復習 / reviewed in"
  kanji ||..o| reveal_shown : "読み変化の演出 / reveal shown"
  words }|..o{ quiz_attempts : "表記で対応 / matched by surface"

  kanji {
    text id PK
    text character UK "漢字1字 / one kanji"
    text meaning "英語の意味 / English meaning"
    integer order_index "学習順 / learning order"
    integer chapter
    text illustration_key
    text readings "JSON"
    text reading_introduction "kun-first, on-only"
  }
  words {
    text id PK
    text kanji_id FK
    text surface "表記 / written form"
    text kana
    text meaning
    text reading_type "kun, on"
    text encountered_in_sentence_id FK "NULL可 / nullable"
  }
  sentences {
    text id PK
    integer chapter
    integer order_index
    text scene "場面 / scene"
    text new_kanji_id FK "NULL可 / nullable"
    text reencounters "JSON"
    integer is_free "真偽値 / boolean"
  }
  sentence_lines {
    text id PK
    text sentence_id FK
    integer line_index
    text speaker "mia, grandma, sora"
    text japanese
    text segments "JSON"
    text romaji
    text english
  }
  content_meta {
    text id PK
    text fingerprint "コンテンツの指紋 / content hash"
    integer seeded_at
  }
  lesson_events {
    text id PK
    text sentence_id FK
    text kanji_id FK "NULL可 / nullable"
    integer completed_at
  }
  review_events {
    text id PK
    text kanji_id FK
    text result "correct, incorrect"
    integer reviewed_at
  }
  quiz_attempts {
    text id PK
    text item_key "word:表記 / word:surface"
    text result "shown, correct, incorrect"
    integer attempted_at
  }
  reveal_shown {
    text id PK
    text kanji_id FK, UK
    integer shown_at
  }
  user_settings {
    text id PK
    integer romaji_enabled "真偽値 / boolean"
    text theme_id
    integer onboarding_completed "真偽値 / boolean"
  }
```
