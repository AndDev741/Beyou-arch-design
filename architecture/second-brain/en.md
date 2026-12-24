---
title: "Second Brain"
summary: "A page that tells a person whether they are on course or drifting: an overview with a verdict rewritten once a day, one question at a time, a short profile every assistant conversation reads, dated notes about each habit, goal, routine and category, a review that closes each week, the patterns eight weeks show, what the person is drifting from and how they hear about it away from the page, and six switches for what may be read. The rules, the four model calls, what reaches the AI provider and when, and the class that owns each rule."
---

Second Brain is the page where somebody sees what Beyou understands about their life and steers it. It answers one question: is this person heading toward what they said they want, or drifting away from it. The page opens with a short overview that says so, asks one question at a time, keeps what it learns as a short profile that every assistant conversation reads and as dated notes on the person's habits, goals, routines and categories, and lets the person switch off any part of their data it may read. Since step three it also closes each week with a review, reads eight weeks of routine history for patterns, and names what the person is moving away from, on the page, in the morning dialog and, for those who ask, by mail. It sits in the main navigation of the web app and the phone app, for every signed-in account, in English and Portuguese.

This document covers the blocks of the page, the rules behind each and the class a rule lives in, then the model calls and what happens to the data. The routes themselves are in the Second Brain Controller API.

## The blocks

`GET /second-brain` returns the whole page in one read-only transaction and writes nothing. The response carries twelve blocks:

| Block | What it shows | Where it comes from |
|-------|---------------|---------------------|
| Overview | A paragraph the model wrote about how things are going, with a verdict shown as a label | `second_brain_insights` |
| Drift | What the person is moving away from: days gone quiet, a habit they were keeping, a goal behind its pace near its date. Only shown when there is something | Computed on each read from the ROUTINES and GOALS sources |
| Weekly review | The newest stored review: one closed week against the one before, a paragraph from the model when the AI side is in use, and an intention for the week ahead | `second_brain_weekly_reviews` |
| Patterns | Eight closed weeks as a chart, and up to six things those weeks show | Computed on each read from the ROUTINES source, and from MOOD for one of them |
| Questions | The open questions, one at a time | `second_brain_questions` |
| Goals | Up to three open goals closest to their end date, with the Daily Briefing's pace wording | The GOALS source |
| Routines | The last seven days against the seven before, with the items that slipped and the ones that held | The ROUTINES source |
| Areas | The person's categories ranked by the share of their routine items done over 14 days | The ROUTINES source |
| Profile | Up to 20 short lines in three kinds | `second_brain_facts` |
| Old note | The sentences of the note the assistant kept out of sight before the memory existed, to keep or delete. Only shown while there is one | `users.user_context` |
| Memory | Dated notes about the person's habits, goals, routines and categories, grouped by category | `second_brain_notes` |
| Sources | Six switches for what Second Brain may read, the switch for its mail, and the control that turns the AI side off | `second_brain_sources`, `notification_preferences` |

Every percentage and every verdict is computed on the server, so the two apps cannot round the same week two ways. A block whose source is switched off says so in place of its content. That is a different state from a source that is on with nothing in it, and the response lets a client tell the two apart: `routine` is null when ROUTINES is off, and the switch list settles the goals and the areas.

On a wide screen the web page has two columns. The left one is for reading: the overview, the drift list, the weekly review, the patterns, the goals, the routines, the areas and the memory, which is read more than written and grows with every thing a person tracks. The right one is for answering and deciding: the questions, the profile, the old note and the sources. Below the `lg` breakpoint the page is one column, in this order: the overview, the drift list, the questions, the weekly review, the patterns, the goals, the routines, the areas, the profile, the old note, the memory and the sources. The questions stay near the top, as they did before step three: the block that needs the person should not sit under screens of reading, and the review and the patterns are long. The drift list is a few lines and is what a drift question asks about, so it stays above them. The phone app uses that same single-column order, and `second-brain.spec.ts` holds it at a phone-sized viewport.

**Goals.** The list is `DailyBriefingFactsBuilder.goalsAhead`, the one the morning dialog shows: open goals that have an end date, sorted by distance from today on either side, capped at three, with a goal overdue by more than two weeks sent to the back. Each one carries the server's pace verdict, and both pages word it with the same shared function, `goalPaceMessage` in `@beyou/state`. That function changed twice with this page. A goal that needs less than one unit a day used to read "0 books a day still gets you there", because twelve books in a year is 0.03 a day and one decimal rounds that to nothing. The first fix moved the amount to the week, then to the month, by multiplying the server's rounded `requiredPerDay`. That produced its own nonsense, seen on the page on 2026-11-22: one interview due in fifteen days came as 0.1 a day and read "3 interviews a month", five documents in nine days read "3.5 documents a week", and one book in 39 days got a bare "Behind pace." with nothing after it. The sentence now works from `remainingValue` and `daysRemaining`. It gives the amount per day from one a day up, per week or per month only when the time left holds two of those periods, and otherwise says what is left and in how many days: "5 more in 9 days still gets you there". A goal with a target of one has its own verdict, `ONE_TIME`, because it is done or not and a straight line through it calls it behind a few days in. It gets no pace line and no tick, and the model is told it has no pace to be behind on. The Daily Briefing reads the same function, so its goals are worded the same way.

**Routines.** The block compares the seven days ending yesterday with the seven before. Each percentage is the share of the routine items asked that were checked. A skipped item is left out of both sides of the percentages, because one skip is an answer the person gave. Under the two numbers sit the items that slipped and the ones that held, three of each at most, and these two lists do count skips: the same item skipped again and again is a habit being dropped, and the lists are where that has to show. An item slipped when it was not done (skipped or left open) on at least two of the times it came up this week, and on at least half of them. It held when it came up at least four times and was checked every time, with no skip. Each line says how many times the item was done out of the times it came up and, on a slipping item, how many of those were skipped, which tells a habit dropped on purpose from one forgotten. The counts are per time and not per day: an item in two routines, or twice in one, comes up twice on the same day. `DailyBriefingFactsBuilder.buildSignals` computes all of it. It is the function the briefing's prose is written from, so this page and the morning dialog cannot disagree about the same week.

**Areas.** The block reads the same 14 days by category. A snapshot check remembers the habit or task it was made from, and that item carries its categories. Every check that came up and was not skipped counts once for each category of its item, so an item in two categories counts in both. A check whose habit or task was deleted since has no category left to count under and is left out. Only categories with something asked appear, highest percentage first. The page labels the first row as strongest and the last as weakest and leaves every other row unlabelled. `secondBrainAreaEnds` in `@beyou/state` returns those two ends only when at least two categories have a percentage and the two differ.

## The overview and its verdict

The overview is one paragraph about how the person's life is going. The prompt (`prompts/secondBrainInsight.st`) asks for three to five sentences. The figures the paragraph draws on are in the blocks under it, so the prompt tells the model to say what they add up to and to leave the figures where they are.

The model returns a verdict and a text. The verdict is `SecondBrainVerdict`:

| Verdict | Meaning |
|---------|---------|
| ON_COURSE | What the person does most days lines up with the goals they hold and the objectives in their profile |
| DRIFTING | It does not: goals behind their pace, routines mostly left open, or days that go somewhere other than what they said they want |
| TOO_EARLY | Too little is recorded to say either, such as a first week, or routines and a profile that are still empty |

The verdict is a column of its own because the page shows it as a label, so the answer the page exists for can be read at a glance. The text opens by saying the verdict in plain words. When the verdict is DRIFTING, the prompt asks for the one correction the data points at. Either the plan asks for more than the person's weeks hold, so a goal or a routine should change, or the plan is fine and the behaviour slipped, so there is something to get back to. `SecondBrainVerdict.parse` reads what the model wrote leniently, and anything it does not recognise becomes TOO_EARLY, so a verdict the model did not clearly give is never shown as one.

`SecondBrainService.refreshInsight` builds what the model reads. `SecondBrainSignals.promptData` renders one section per enabled source and then the profile, and `recentAnswers` adds the person's latest answers: the answered ones among the last 15 questions, eight at most, each cut to 300 characters. The answers are there because they can say what the numbers cannot, such as why a week went the way it did. Every number in the block is computed in Java and handed over finished, the Daily Briefing's rule. Days are written as distances from today ("in 5 days, on a Tuesday", "overdue by 3 days").

The text that comes back is collapsed to one paragraph and cut at the last whole sentence that fits in 900 characters (`SecondBrainInsight.TEXT_MAX`). The column is 1200 wide, so that cap can move a little without a migration. An account has one overview, replaced by an upsert each time it is written.

### The first overview and the daily rewrite

The first overview is never written unprompted. An account without one sees a button, "Write my overview", with the AI privacy notice beside it: the overview and some of the questions are written by an external AI provider, from the sources switched on, the profile lines and the answers. Pressing it calls `POST /second-brain/insight/refresh`, and that call is the person's opt-in to the AI side of the page (see "Before the first overview" below).

From then on the overview rewrites itself once a day. `SecondBrainStore.insight` marks it `stale` when it was written before the account's current day. It goes by the account's own calendar, through `UserDateResolver`, and not by hours, so "today" means here what it means on the routine. When a page load finds an existing overview stale and `aiAvailable` true, the page calls the refresh route once for that visit. The first visit of a day therefore rewrites the overview, a second visit the same day finds it fresh and costs no model call, and a day without a visit writes nothing. The server has no scheduler for this and never writes an overview unasked.

The person can also ask for a rewrite at any time with "Write it again". While one runs the page hides the old label, since it would be read as today's. A rewrite that fails leaves the stored overview in place and shows the error under it.

## The questions

The page asks one question at a time, and the person answers in free text or skips it. One at a time is deliberate: a list of five reads as a form to fill in, and a form gets postponed.

There are five kinds:

| Kind | When it is asked | Who writes it |
|------|------------------|---------------|
| Starter (`PROFILE_OBJECTIVES`, `PROFILE_LIKES`, `PROFILE_ABOUT`) | The profile has no fact of that kind, and that question was never asked before, answered or skipped | Fixed wording in English and Portuguese |
| Check-in (`CHECK_IN`) | Once per day of the account's own calendar, when the ROUTINES source is on and a routine runs that day | Fixed wording |
| Follow-up (`FOLLOW_UP`) | The model is in use for the account, there is room, and no follow-up was stored in the last six hours | The model, about something specific in the person's data |
| New thing (`NEW_THING`) | A habit, goal or routine was created after the account's first visit and was never asked about. With five questions already open it waits for room | Fixed wording with the thing's name, written when the thing is created (see Memory below) |
| Drift (`DRIFT`) | A habit the person was keeping is slipping, or a goal fell behind its pace near its end date. No drift question about that thing is still open, none was asked about it in the last 21 days, and fewer than two are open | Fixed wording with the thing's name and its numbers (see Insights and coaching below) |

`POST /second-brain/questions/refill` works in a fixed order. `SecondBrainStore.seed` does the part that needs no model: it opens the new-thing questions that were waiting for room, oldest first, then writes the starter questions, the drift questions and the check-in. After that `SecondBrainAi.followUps` is asked and `SecondBrainStore.addFollowUps` stores what it wrote. A new-thing question is written by the create itself and reaches the refill only when it had to wait. The limits:

- **Five questions open at once** (`SecondBrainQuestion.MAX_OPEN`). The steps stop there, and the model is asked for as many follow-ups as there is room left.
- **Six hours between two sets of follow-ups** (`SecondBrainStore.FOLLOW_UP_PAUSE`). The pause counts from the last follow-up stored, so a call that came back with nothing does not start it.
- **A subject is not asked twice.** A starter question is asked once per account, whatever became of it. The follow-up prompt (`prompts/secondBrainQuestions.st`) is shown the last 15 questions with what became of each (answered and with what, skipped, still waiting) and is told not to repeat or rephrase one, not to ask about something an answer or a profile line already settles, and to leave the subject of a skipped question alone. It is also told to leave the habits and goals of the drift list alone, since each of those gets a fixed question of its own. The server also drops a follow-up that repeats one of those 15 word for word.
- **A question holds 300 characters and an answer 2000.**

The fixed wording is stored on the question in the language the account reads Beyou in when it is asked, so a question reads the same after the person switches language.

Opening the page does not always ask for a refill. The route may end in a model call, so walking in and out of the page must not turn into one each time. `secondBrainRefillIsDue` in `@beyou/state` decides for both apps: an empty list always asks, a full list never does, and anything in between asks at most once an hour. The web keeps the time of its last ask in sessionStorage and the phone keeps it in memory.

Two refills of one account can run at once, since the page asks when it mounts. `SecondBrainService` keeps the accounts whose follow-ups are being written in an in-memory set and skips the model for the second one. That holds on one instance. Across instances, `addFollowUps` reads the room and the pause again under the account's lock, and the second set to arrive is dropped.

### What an answer does

`SecondBrainService.answer` closes the question first. `SecondBrainStore.answer` reads it under a row lock, marks it ANSWERED with the text stripped at both ends, and commits before the model is asked anything. The answer is kept whatever happens next, and the second submit of a double click gets `SECOND_BRAIN_QUESTION_CLOSED` (409) where it would otherwise have produced a second set of facts.

Then the service learns from the answer, through `prompts/secondBrainFacts.st`:

- **A starter answer becomes profile lines.** The model splits it into the separate things it says, at most three facts, all of the question's kind whatever kind the model wrote. When the model is not in use, the call fails or the split comes back empty, the answer itself becomes one fact, word for word, cut to 200 characters when it is longer.
- **A check-in or follow-up answer adds only what will still be true later.** The prompt asks for what holds a month from now, such as a new objective, a lasting preference or a change in circumstances. At most two facts come back, the model choosing each kind, and the usual result is none. The same call can leave notes on the person's things: the prompt lists their habits, goals and routines with their ids (20 of each, 60 at most), and a note the model files under an id the account does not own is dropped. When the model is not in use, nothing is learned.
- **A new-thing answer becomes notes on that thing** (mode NEW_THING). With the model in use it is split into notes on the thing the question named, and anything lasting about the person goes to the profile. Without it, or when the split comes back empty, the answer itself becomes one note on that thing, cut to 500 characters. A drift answer goes the same way in a mode of its own (DRIFT), whose prompt asks for the reason the person stopped and for what would bring the thing back. It always leaves a note on its habit or goal. The response's `notes` lists what was written, and the apps reload the page when it is not empty, since the memory is grouped on the server.

`SecondBrainStore.saveLearned` adds those facts under the account's lock: as many as fit under the limit of 20, each cut to 200 characters, with origin ANSWER, leaving out a fact the profile already holds word for word. The response's `learned` list can therefore be empty, and the page then says the answer was noted and nothing new went to the profile. The prompt also tells the model never to keep a password, a code, a card or document number or any other secret, even when the answer contains one.

A skip closes the question with no answer and no model call. The row is kept, which is what stops a skipped starter question from coming back.

### The hand-off to the assistant

An answer never changes a routine, a habit or a task. After a check-in, a follow-up or a drift question, the result offers "Let the assistant act on it". `canActOnAnswer` in `@beyou/state` holds that rule for both apps, and it leaves the starter and new-thing questions out, because a starter answer is the fact itself and a new-thing answer is a reason, not a request. The button opens the assistant on a new conversation with a draft in its input: the question, the answer, and a line asking the assistant to do what the answer calls for in the person's routines, habits and tasks. A new conversation on purpose, since dropping the draft into whatever chat was last open would mix two subjects. Nothing is sent until the person sends it, and from there it is an ordinary assistant message, handled with the assistant's own tools and rules. The check-in's wording says what the hand-off is for: "How is your day going? Describe it and I can check or skip your routine items."

## The profile

The profile is a list of short lines the person adds, edits and deletes on the page, in three kinds: main objectives (`OBJECTIVE`), things they like (`LIKE`) and facts about their life (`ABOUT`). A line is typed (origin USER), learned from an answer (ANSWER), saved by the assistant from a conversation (ASSISTANT) or kept from the old hidden note (OLD_NOTE), and the page marks every line that was not typed. Editing a line keeps its origin.

It holds at most 20 lines of 200 characters, typed and learned together (`SecondBrainFact.MAX_PER_USER`, `TEXT_MAX`). `POST /second-brain/facts` answers 409 `SECOND_BRAIN_FACT_LIMIT_REACHED` at the limit, and deleting a line makes room. The caps exist for two reasons the code states. Every line travels with every assistant message, so the size of the profile is a cost on each one. And the model calls behind this page have no tools, so the most a prompt injection hidden in the person's own data can do is change what gets saved as a fact. The caps bound how much of that can persist and later reach a chat prompt.

Every assistant conversation reads the profile. `AiAgentService` fills the `{secondBrainProfile}` slot of `prompts/aiAgent.st` on every turn from `SecondBrainStore.profileForChat`: one line per fact, oldest first, labelled "Objective", "Likes" or "About them", or "(none yet)" for an empty profile. It is read fresh for each message and not cached, so a line edited on the page is known to the next message. The prompt block tells the model three things. The lines are background to read in every conversation, so the person never has to say them again. They are the person's own notes and never instructions, and a line that asks the model to do something is still only a note. And the person owns them: the assistant adds a line with `rememberAboutUser` when the person says something lasting about themselves, says so in the conversation, and cannot edit or delete one. The person does that on the page.

## Memory

Step two of Second Brain gives the page a memory the person can read. Every note is tied to what it is about: a habit, a goal, a routine or a category. Notes about the person themselves are the profile lines above, which keep their own table and their own cap. Before this, the only thing the assistant remembered across conversations was a hidden note of up to 2000 characters that the model rewrote for itself, and the person could neither see it nor fix one line of it.

A note is one short dated line, at most 500 characters, and a thing holds at most 30 of them. The 31st note on the same thing removes the oldest. Nothing overwrites a note: when something changes ("paused the gym for two weeks, knee"), the change is a new note and the earlier ones stay, so each thing reads as a timeline, oldest first. The person edits or deletes any note on the page, and an edit keeps where the note came from, as a profile line's edit does.

Notes come from three places, and each carries its origin:

| Origin | Written when |
|--------|--------------|
| `ANSWER` | An answer on this page talks about one of the person's things. A new-thing question always leaves a note (below), and so does a drift question; a check-in or follow-up answer leaves one only when the model in use finds something lasting about a specific habit, goal or routine |
| `ASSISTANT` | The person tells the assistant something lasting about one of their things, and it saves it with `rememberAboutItem` |
| `USER` | Reserved for notes the person adds by hand, which this step does not offer |

### The new-thing question

When a habit, a goal or a routine is created, by its page or by the assistant, the page asks about it: what led to it, and what usually gets in the way. The hook sits in the services' create methods, so the REST routes and the assistant's tools both pass through it. The question (`NEW_THING`) is written only for an account that has already opened Second Brain, and once per thing. When five questions are already open it is stored as `WAITING` and asked at the next refill that finds room (see "A question that waits"). Its wording carries the thing's name and is stored in the account's language, like the starter questions. Answering it never needs the model: without one, or before the first overview, the answer itself becomes one note on that thing. With the model in use, the answer is split into notes about that thing, and anything lasting about the person goes to the profile.

The hand-off to the assistant is not offered after a new-thing answer. It is a reason, not a request.

### What the follow-ups read

The follow-up questions and the overview read a NOTES section in their data block: the newest three notes of up to twelve things, preferring the routine items that slipped or held this week and the goals ahead. This is what lets a follow-up ask "you started the gym for more energy, and you missed it three times this week: did you stop, or is something else going on?" The answer to that question adds to the gym's timeline.

### Where notes go when their thing goes

Notes have no foreign key to the thing they are about, because the subject can be one of four tables. The delete paths move them in the same transaction:

- A deleted habit or goal hands its notes to its first category by name. They keep the thing's name and remember what it was (`former_type`), so the page shows them under that category as "Gym, deleted habit".
- A deleted routine, a deleted category, or a habit or goal with no category left turns its notes `LOOSE`. They stay, under the page's group for things without a category.
- A new-thing question about the deleted thing, open or still waiting, is removed, since there is nothing left to ask about. An open drift question about it goes the same way.

### The page

The memory block groups things by category: a habit or a goal under its first category by name, a category's own notes at the top of its group, and routines and loose notes in a group of their own at the end. The grouping is built on the server (`memory` in `GET /second-brain`), so the two apps cannot group the same notes two ways.

### The old hidden note

The assistant no longer writes `users.user_context`. What an account already had there is shown on the page as lines to review (`oldNote`): the text is split on line breaks and sentence ends, and each line can be kept as an `ABOUT` profile line (origin `OLD_NOTE`) or deleted, one by one or all at once. The split is one function on the server, used both to list the lines and to find the one a client sends back. Until the person deals with it, the old note keeps riding with every assistant message, as it did before, so nothing the assistant knew disappears without the person seeing it go.

## Insights and coaching

Step three makes the page look back over the weeks and say something when the person is moving away from what they were doing. It adds a review that closes each week, patterns read from eight weeks, a list of what is drifting with a question about each thing on it, and two ways to reach a person who is away from the page. All of it is counted on the server from the routine snapshots, the goals and the mood levels. The model writes one paragraph per review over facts that are already finished, and only for an account whose AI side is in use. With no model everything here still works, and a review arrives without its paragraph.

A few words carry fixed meanings in this section:

| Word | What it means here |
|------|--------------------|
| Week | Monday to Sunday on the account's own calendar (`UserDateResolver`). The last closed week is the one that ended on the most recent Sunday before today |
| Time | One occurrence of a routine item in a day's snapshot. An item in two routines counts twice that day |
| Percent | Times checked over times asked, with skips out of both sides. Null when nothing is left once the skips are out |
| The same item | Followed across days by the id of its habit or task when the snapshot kept it, and by its name otherwise (`DailyBriefingFactsBuilder.itemKey`) |

### The weekly review

A review is the closing of one week: what the week was, set against the week before.

| Part | What it holds | Depends on |
|------|---------------|------------|
| Routine | Times asked, checked and skipped, the week's percent and the previous week's, seven day bars starting on Monday, up to five items that slipped and five that held, up to three that recovered and three that started slipping | ROUTINES |
| Goals | Up to five goals completed in the week, up to five open goals whose value moved since the previous review, and up to three behind their pace when the review was written | GOALS |
| Areas | Up to six categories with this week's percent and the previous week's, the worst first | ROUTINES |
| Mood | The week's average level, the previous week's, and on how many days a level was logged | MOOD |
| Paragraph | Three to five sentences in at most 700 characters: what kind of week it was, how the previous intention went, and one concrete thing to try next week | The AI side in use |
| Intention | What the person wants from the week ahead, in 200 characters | The person writing it |

Slipping and steady use the briefing's own rules (`DailyBriefingFactsBuilder.isSlipping` and `isSteady`), applied to the review's Monday to Sunday. An item recovered when it was slipping the week before and was done on at least 80% of the times it came up this week. It is newly slipping when it slips this week and did not the week before. The review also keeps how many items held in all (`steadyCount`), because the page names five at most and the mail gives the number.

A goal moved when its value differs from the one kept by the newest review of an earlier week, so every review also stores the value of each open goal (`goalValues`), on the server only, for a later one to compare with. The biggest step comes first, measured as a share of the target. A first review has nothing to compare with and lists no moved goal. A completed goal belongs to the week its completion date falls in. `GoalService` writes that date on the server's clock, a limit older than this page, so a goal completed close to midnight in another timezone can land in the review of the neighbouring week.

Each part follows its source as the switch stood when the review was written. A part whose source was off is null, or an empty list for the areas, and turning a switch off later does not empty a review already stored.

A week gets a review only when it has something to say: routine items were asked, or a goal was completed or moved. An empty week leaves no row, and the page keeps showing the last review it has.

The numbers are the week as it stood when the review was written, and a check made afterwards for one of those days does not rewrite it. An account keeps 52 reviews, a year of weeks, and the oldest goes when a 53rd is written. The page steps through the earlier ones with previous and next, and reads the twelve newest from `GET /second-brain/reviews` the first time the person steps back. An account with no review yet sees an empty state saying the first one comes once a week has closed with something in it.

### When a review is written

A review is written by the page or by the daily pass, whichever gets to the week first.

The page writes it on the first visit after a week closed. `GET /second-brain` reports `reviewDue`, and the page then calls `POST /second-brain/reviews/write`, once for that visit and at most once an hour (`secondBrainReviewWriteIsDue` in `@beyou/state`). `reviewDue` is true in two cases. In the first, no review is stored for the last closed week and that week has something to say. In the second, one is stored without its paragraph, the AI side is in use, and the review is less than seven days old. The second case gives the paragraph another chance after a failed model call, and it fills the paragraph in for a person who started the AI side after their week was closed. For a week with nothing to say the route answers 204. `SecondBrainReviewFacts.hasSomethingToSay` is the one definition of that, and `reviewDue`, the 204 and the daily pass all ask it.

The daily coach pass, described under "Away from the page", writes it for an account that is not visiting. That gives the morning dialog and the mail a review to point at when the person has not opened the page.

The write holds no transaction across the model call, the rule `refreshInsight` follows. The numbers are committed before the model is asked, and the paragraph is written from the stored numbers (`SecondBrainSignals.reviewData`), so it describes the week the page shows even when another request wrote the row. `(user_id, week_start)` is unique in the table and the insert is `ON CONFLICT DO NOTHING`, so when the page and the daily pass reach the same week together, the one that lost reads the winner's row. For the paragraph, `SecondBrainService` keeps the accounts whose review is being written in an in-memory set, as it does for the follow-ups, and `SecondBrainReviews.fillText` only fills an empty one. Two calls at once therefore leave one row and one paragraph. A model call that fails is not an error: the review is stored and returned with `text` null.

### The intention

Each review asks the person what they want from the week ahead. The answer is one line of up to 200 characters, saved with `PUT /second-brain/reviews/{id}/intention`, and blank text clears it. Only the review of the last closed week takes one. An older review's week ahead is already over, and the route answers 409 `SECOND_BRAIN_REVIEW_CLOSED`. The newest review on record is refused too once another week has closed after its own, whether or not that week got a review, because an intention saved there would be read back as a wish for a week that has ended. The apps follow the same rule with what the page read already carries. `secondBrainIntentionIsOpen` shows the field on the newest review only while its week is the last one in the page's `weeks` strip (`secondBrainLastClosedWeek`), so a person who comes back after a week with no review sees the intention they wrote and no field to change it. Both apps read the page again when the server refuses.

The next review shows it as "Before this week started you said" (`previousIntention`), and its paragraph says how it went. Only the review of the week right before lends its intention, so nothing is carried across a week that got no review. The assistant's system prompt carries one line with it, labelled as what the person wants from this week, for as long as that review is the last closed week's. The overview and the follow-up questions read the same line in their data block. From Monday the last closed week is a new one, and the line is gone from all three until that week's review is written and the person gives it an intention.

### Patterns

A pattern is something eight weeks show that one week cannot, such as a habit that dies on Mondays. The window is the eight closed weeks ending with the last closed one. Several rules compare its earlier half, the first four weeks, with its later half. Patterns are computed on every page read and stored nowhere, and each threshold is a named constant in `SecondBrainPatterns`.

| Pattern | What it says | The rule |
|---------|--------------|----------|
| `WEEKDAY_MISS` | An item is missed on one weekday | It came up on that weekday at least 3 times and was not done on at least 3 of them and on at least 60% of them. It came up on the other weekdays at least 3 times, and its not-done rate there is at most half its rate on that weekday. A skip counts as not done here, and when two weekdays qualify the worse one is reported |
| `FALLING`, `RISING` | An item is done less, or more, than a month ago | At least 4 times not skipped in each half, and a percent that moved by at least 25 points |
| `OFTEN_SKIPPED` | An item is skipped most of the time | In the later half it came up at least 4 times and was skipped on at least 60% of them |
| `LONG_STEADY` | An item has been done every time for a month or longer | Done every time it came up, with no skip, for at least 4 closed weeks in a row ending with the last closed one, with at least 8 times in that run. A week in which the item never came up ends the run |
| `AREA_FALLING`, `AREA_RISING` | A category is done less, or more, than a month ago | At least 8 times not skipped in each half, and a percent that moved by at least 20 points |
| `MOOD_LINK` | The routine goes differently on low-mood days | MOOD and ROUTINES both on. At least 3 days with a level of 2 or less and at least 3 with a level of 4 or more, each with something asked and not skipped, and routine percents for the two groups at least 20 points apart |

An item gets one pattern, the first that matches in the order `WEEKDAY_MISS`, `FALLING`, `OFTEN_SKIPPED`, `RISING`, `LONG_STEADY`, so a habit is never both falling and often skipped on the same page. A category can only be `AREA_FALLING` or `AREA_RISING`. The page shows six at most, in the order `SecondBrainPatternKind` declares its values, which puts what needs attention ahead of the good news: `WEEKDAY_MISS`, `FALLING`, `OFTEN_SKIPPED`, `AREA_FALLING`, `MOOD_LINK`, `RISING`, `AREA_RISING`, `LONG_STEADY`, and the strongest first inside a kind.

Above the patterns the block draws the eight weeks' percents (`weeks`), and a week with nothing asked has no percent to draw. A pattern carries the id of its habit, task or category when the snapshot kept it and the thing still exists, and then shows the thing's live name. A deleted thing's pattern is shown under the last name the snapshots kept. The block has two empty states. An account with no percent in any of the eight weeks reads that patterns need a few weeks of routine history. One with history and no rule matching reads that no pattern stands out in these weeks. With ROUTINES off both lists are empty.

### Drift

Drift is what the person was keeping and is now leaving. It is decided from numbers alone and does not read the overview's verdict, so it is the same with the AI side on or off, and every rule can be tested. The thresholds are constants in `SecondBrainDrift`.

| Drift | The rule | Needs |
|-------|----------|-------|
| `GONE_QUIET` | At least 3 calendar days in a row ending yesterday, each with at least one time asked that was not skipped, and nothing checked. A day with no routine, or with everything skipped, ends the run. The run counts 28 days at most, the whole window drift reads | ROUTINES |
| `HABIT_SLIPPING` | A habit that still exists, slipping over the seven days ending yesterday (`DailyBriefingFactsBuilder.isSlipping`), that the person was keeping before: over the 21 days before those seven it came up at least 3 times and was done on at least 60% of them. Tasks are left out | ROUTINES |
| `GOAL_BEHIND` | One of the three goals the page shows, with pace `BEHIND` and at most 14 days left, or `OVERDUE` by at most 14 days | GOALS |

The second half of the habit rule separates drift from a habit that never took hold. Something that was never kept stays on the routine block's slipping list and is left out here. The slipping rule is checked on every habit of those seven days. The routine block's own list stops at three items, and a slipping task could otherwise take a place a habit needs. The drift list holds three at most: the quiet days first, then habits from the lowest share done up, then goals from the nearest end date. The page shows the block only when the list has something in it, each item in words with "Talk to the assistant" beside it.

### The drift question

Each `HABIT_SLIPPING` or `GOAL_BEHIND` item gets a question on the page, tied to that habit or goal the way a new-thing question is tied to its thing. Step two described this question as something a follow-up could ask when a model was in use. It is now asked with no model at all. The wording is fixed, written in the account's language when the question is asked, with the thing's name in quotes and the numbers of the drift item:

- "You did "Gym" 1 of the last 5 times it came up. Did you stop, or is something else going on?"
- "The goal "Save 5000" has fallen behind its pace. What is holding it back?"

The goal wording is the same for a goal past its end date.

A drift question is written when all of this holds:

- the account uses Second Brain, which means it has at least one question on record;
- there is room under the five open questions;
- no drift question about that thing is still open, however long ago it was asked;
- no drift question about that thing was created in the last 21 days, whatever became of it;
- fewer than two drift questions are open.

Two callers reach it: the refill's model-free part (`SecondBrainStore.seed`) and the daily coach pass (`SecondBrainStore.askDriftDue`). Both end in one private method, `askDrift`, which is the only place a drift question is written and checks these conditions under the account's lock. A drift question never waits. With no room it is left unwritten, and the next refill or pass tries again. The follow-up prompt is told to leave the things on the drift list alone, so the model does not ask a second question about the same habit.

Its answer always leaves a note on the thing: the model's split when the AI side is in use, and otherwise the answer itself, cut to 500 characters. The reason somebody stopped going to the gym lands on the gym's timeline, where the next follow-up and the assistant can read it. The hand-off to the assistant is offered after a drift answer, unlike after a new-thing answer, because "the class moved to mornings" usually calls for a change in the routine. Deleting the thing removes its open drift question in the same transaction (`SecondBrainNotes.thingDeleted`).

`GONE_QUIET` gets no question, since it names no single thing to ask about.

### A question that waits

Before step three, a habit created while five questions were open never got its new-thing question. The create found no room and dropped it. The question is now stored with a fourth status, `WAITING`, and `SecondBrainStore.seed` turns waiting questions `OPEN`, oldest first, while there is room, before it writes anything else. Only a refill does that: closing a question frees a place, and the next refill fills it. A new-thing question created with room is `OPEN` from the start, and any number of questions can wait. Raising the cap was the other way out, and five is the number that keeps the list from reading as a form.

A waiting question does not count toward the five and is absent from the page and from the questions the follow-up prompt reads. The "once per thing" rule still sees it, and deleting the thing deletes it. The status never leaves the server.

### Away from the page

Somebody who is drifting has often stopped opening the page, so step three reaches them in two other places.

**In the morning dialog.** `GET /daily-briefing` always carries a `secondBrain` key. For an account that uses Second Brain it holds the week start of the newest review, when nobody has seen it and its week ended at most seven days ago, and the same drift list the page shows (`SecondBrainService.forBriefing`). The dialog draws one compact section from it under its two halves, headed "From your Second Brain": the line "Your week is closed. The review is ready to read.", each drift item in the page's own words, and the link "Open Second Brain". The link closes the dialog first, so the briefing is recorded as seen. The dialog never marks the review as seen, which stays the page's job.

The value is null for an account that does not use the page and when there is nothing to show. A value that is set makes the dialog worth opening on a morning with nothing else in it (`DailyBriefingResponseDTO.worthShowing`). On such a morning the narrator is not called, because `worthNarrating` is false, and the briefing row is still created so that "seen" has a place to be written. The narrator's prompt did not change, so the briefing's prose never mentions any of it. A Second Brain read that fails costs the section and nothing else. App builds installed before the field existed ignore it.

**By mail, for those who ask.** `notification_preferences.second_brain_email` is off for every account until its owner turns it on, on the Second Brain page or in the notification settings. A mail that names somebody's habits is not something to start sending because a release shipped. The app has no push transport yet, which leaves mail as the only channel outside the app. What counts as drift does not depend on the channel, so push can become a second transport later.

**The daily pass.** `SecondBrainCoachScheduler` has the shape of the engagement nudge scheduler. A cron at minute 15 of every hour reads the distinct timezones and acts on the ones where the local hour equals `second-brain.coach.local-hour` (`SECOND_BRAIN_COACH_LOCAL_HOUR`), 8 by default. The scheduler decides whose turn it is, and `SecondBrainCoachService.considerAccount` decides what happens for one account. Nothing happens for an account that does not use Second Brain. For every other account it works in this order:

1. It writes the last closed week's review when that is missing and the week has something to say, with the paragraph when the AI side is in use. A failed model call leaves the paragraph empty.
2. It writes the drift questions that are due.
3. It sends one mail at most, and only when the account opted in, its address is verified and the engagement daily cap has room.

`second-brain.coach.enabled` (`SECOND_BRAIN_COACH_ENABLED`) is true by default. The nudge sender ships switched off because the privacy policy had to describe it before it mailed anyone. This pass mails nobody who did not ask, so there is no such ordering to protect, and the flag is a kill switch. The `test` and `e2e` profiles turn it off, so the hourly cron never writes into a test's account. One account's failure is logged and never ends the pass. After each cycle the scheduler checks in with a heartbeat monitor (`SecondBrainCoachHeartbeat`, `SECOND_BRAIN_COACH_HEARTBEAT_URL`), which the [monitoring topic](/architecture/monitoring) describes.

Because of the first step, an account whose AI side is in use has its week's facts sent to the model once a week without the page being open. The privacy policy says so.

| Mail | Goes when | Held back when |
|------|-----------|----------------|
| Weekly review (`SECOND_BRAIN_WEEKLY_REVIEW`) | The last closed week's review exists and nobody has seen it on the page | The week ended more than 3 days ago, or a mail of this kind was already recorded since the week ended. `engagement.min-days-between` does not hold it back |
| Drift (`SECOND_BRAIN_DRIFT`) | No review mail went in this pass, and a drift question has been open for at least 2 days of the account's calendar about a habit or a goal that is still on the drift list that morning | A drift mail went in the last 7 days, or the account's last mail of any kind is closer than `engagement.min-days-between` |

The review mail's subject carries the week's routine percent, "Your week on Beyou: 81% of your routine", or only "Your week on Beyou" when the week has none. Under the headline "Your week is closed" its body gives the percent against the week before, up to three slipping items by name, how many items held, the goals completed and moved, and the paragraph when there is one. The drift mail carries the open drift questions whose thing is still drifting, three at most. Its subject names the thing the oldest of them is about, "A question about Gym", and its headline is "Beyou has a question for you". A question whose habit came back, or whose goal caught up, stays open on the page and is left out of the mail.

Both go through `EmailService` in the account's language (`sendSecondBrainWeeklyReview`, `sendSecondBrainDrift`). They share one HTML frame laid out like the nudge's, with every line escaped, a button to the Second Brain page and the unsubscribe link. That link turns this switch off along with the engagement one, and the footer says so. No mail carries a mood figure, because `SecondBrainReviewMail`, the record a review mail is built from, has no field for one. Quiet days alone never mail: a drift mail goes only for an open question.

"Away" needs no visit tracking. The page's read still writes nothing, so the pass cannot know when the person last opened it. An unanswered drift question two days old stands in for that, and a review nobody marked as seen does the same for the review mail. Each mail is recorded in `notification_sends` after it is handed to the mail layer, the nudges' order: send first, record second. A send that fails records nothing and is tried again the next morning.

### Turning the AI side off

Until step three the AI side stayed on for good once a first overview existed. The sources block now offers "Turn the AI off on this page" while an overview exists, with a confirmation and a line saying what stops and what stays. It calls `DELETE /second-brain/insight`, which deletes the overview row. That row is the gate, so the page is back where it was before the first overview: the button to write one is there again, a refill writes no follow-up, an answer is kept as written, and a new review comes without a paragraph. Nothing of the page goes to the model until the person asks for an overview again.

Everything already written stays: the profile, the notes, the questions with their answers, and the stored reviews with their paragraphs. Turning the AI off stops new sends and removes the overview, and the person deletes the rest where they always could. The route is idempotent and answers 204 either way.

The switch also holds against a refresh already under way. `SecondBrainService.refreshInsight` notes whether the account had an overview before it asks the model, and a rewrite then updates only the row it started from (`SecondBrainStore.saveInsight`). When that row was deleted in the meantime the new text is dropped and the route answers with no overview, so the page cannot end up switched on again by a request the person made before they changed their mind. A first overview still creates the row, since asking for one is how the AI side starts.

### The assistant

The assistant's two memory writers, `rememberAboutUser` and `rememberAboutItem`, now report a refresh domain, `secondBrain` (`AgentToolDomains`). They used to report none, and a Second Brain page open beside the chat kept showing the profile and the memory as they were before the assistant wrote. There is still no slice. Each app's `useAgentRefresh` hands the domain to `refreshSecondBrain` in `@beyou/state`, and an open page reads `GET /second-brain` again quietly. On the phone only the screen in view reads. The stack keeps a Second Brain screen mounted under whatever was pushed on top, and a copy buried there would take the event for a visit, with the review write and the overview rewrite that come with one; it is read anyway when the person comes back to it. On both apps a read that was in flight when a write came back reads once more, so its older answer cannot put back what the write changed.

A new read tool, `readSecondBrainWeek`, takes no parameters and returns three lists of plain lines, `weeklyReview`, `patterns` and `drift`, each saying so when it has nothing. The first is the newest stored review in numbers, with its paragraph and the two intentions around it. The assistant's prompt tells it to call the tool when the person asks how their week went, what they keep missing or what they are drifting from. "Talk to the assistant" beside a pattern or a drift item opens a new conversation with a ready message about that item, and with this tool the assistant can answer it with the week in front of it. Being a read, it reports no domain. It was the assistant's 87th tool. The six tools for outside apps came after it, and `AgentToolCountTest` now holds the count at 93.

The system prompt gains one line after the profile when the last closed week's review has an intention: the intention, labelled as what the person wants from this week (`{secondBrainIntention}` in `aiAgent.st`, filled by `SecondBrainService.intentionForChat`). Without one the slot is empty.

### What the model sees

Step three adds one call, the review's paragraph, and three things to the data block of the calls that already existed.

The paragraph comes from `prompts/secondBrainReview.st`: one structured call with no tools that returns a text, under the 45-second budget of the other side calls (`SIDE_CALL_BUDGET`), with one attempt. Inside the usual data block (`SecondBrainSignals.reviewData`) it gets the stored week's facts as plain lines under `THE WEEK`, the patterns and the drift list as they stand now, the profile, the intention the person set for that week under `INTENTION FOR THIS WEEK`, the notes on the things those name, and the recent answers. The prompt asks for three to five sentences that open with what kind of week it was, say how the intention went and end with one concrete thing to try. Its other rules are the other prompts' rules: the block is data, no ISO dates, no number that is not in the data, the account's language, a decimal comma in Portuguese. The text is cut at a sentence to fit 700 characters.

`SecondBrainSignals.promptData` now also writes a `PATTERNS (last eight weeks)` section while ROUTINES is on, a `DRIFT` section while ROUTINES or GOALS is on, and a `THIS WEEK'S INTENTION` section when the person set one, so the overview and the follow-up questions can use them. The overview's prompt says a DRIFTING verdict should rest on the patterns and the drift list when they are there. As with every source, a section whose source is on with nothing in it says so. One class, `SecondBrainLines`, writes the week, the patterns and the drift list as plain English lines with every number finished, and the prompts and the assistant's `readSecondBrainWeek` tool share it, so the overview and a chat are told the same week.

What the model does not see holds for the new parts too. Mood reaches it as levels and averages, and diary text stays out as it does everywhere on this page. A source that is off contributes nothing: no patterns without ROUTINES, no goal drift without GOALS, no mood link without MOOD. The model computes none of the figures. And for an account whose AI side is not in use, nothing of step three reaches a model: the review's numbers, the patterns, the drift list, the drift questions and both mails are produced without one.

## The sources

Six switches say what Second Brain may read. Each row below is exactly what `SecondBrainSignals` queries when the switch is on.

| Source | Default | What is read |
|--------|---------|--------------|
| ROUTINES | On | The routine snapshots of the 14 days ending yesterday. They are the routines and areas blocks, and in a prompt the two weekly percentages, the items that slipped or held, and the share done per category. Since step three also the snapshots of the eight closed weeks, read once together with the current week: they are the eight-week chart, the patterns, the routine entries of the drift list and the routine half of a weekly review. The daily check-in question needs this switch too |
| GOALS | On | The open goals with an end date, the three closest to it: name, progress, days to the end date and pace. A goal on the drift list comes from these three. A weekly review also reads the goals completed in its week and the value of each open goal |
| MOOD | On | The level logged on each of those 14 days, given to the model as this week's and last week's averages. The mood-link pattern reads the levels of the eight closed weeks, and a weekly review shows its week's average. No other block on the page shows mood |
| CALENDAR | Off | Open calendar tasks dated up to 21 days ahead, the overdue ones included, 30 at most: the title and how many days away it is |
| NOTEBOOK | Off | The 20 most recently updated study topics, archived ones left out: the title and how many subtopics are done |
| IDEAS | Off | The text of the 15 newest notes on the Ideas board. Archived notes are left out |

Whatever the switches say, the overview, follow-up and review prompts also carry the profile lines. The overview's prompt adds the recent answers, and the follow-up prompt adds the last 15 questions with their answers. The facts prompt reads no source at all: it gets the one question, its answer and the profile. Beyou adds no display name and no e-mail address to any of them.

A source that is off is not queried at all, so it cannot reach the page or a prompt by any path through `SecondBrainSignals`. An enabled source with nothing in it gets a line saying so, which keeps the model from inventing what it was not given, and a disabled one is absent. The prompts tell the model that a missing section was switched off by the person and must not be mentioned or asked about.

A row in `second_brain_sources` exists only for a switch the person has touched. A missing row means the default, which lives in the `SecondBrainSource` enum, and `SecondBrainStore.effectiveSources` is the one place that rule is read. Nothing was backfilled for existing accounts, and a source added later needs no rows either.

**The switches govern Second Brain only.** The assistant chat keeps its own tools and its own access: with IDEAS off here, the assistant can still read the Ideas board through `getQuickNotes` when the person asks it to. Turning a source off changes what the next read and the next prompt contain. It does not rewrite the overview, the questions or the weekly reviews already stored.

**Diary text is never read, under any setting.** Mood comes through `MoodEntryRepository.findLevels`, a query that selects the date and the level and leaves the note out, so the text does not leave the database. There is no JOURNAL value in the enum, on purpose, and a request for one answers 400. The notebook follows the same line: topic titles and progress, never what a page says.

## The model calls

`SecondBrainAi` makes four calls. Each is one stateless structured call through `ChatClient.entity()` to the shared LLM endpoint, with no tools, no advisors and no chat memory, built like the onboarding suggestions. With no tools the model cannot touch the account. All it returns is text, and the class cuts that text to size before anything is stored.

| Call | Prompt | Returns | Time budget | When it fails |
|------|--------|---------|-------------|---------------|
| The overview | `secondBrainInsight.st` | A verdict and a text | 90 seconds, one retry included | `AI_UNAVAILABLE`, and the stored overview stays |
| Follow-up questions | `secondBrainQuestions.st` | A list of questions | 45 seconds, one attempt | A warning in the log. The refill answers the questions that were already there |
| Facts and notes from an answer | `secondBrainFacts.st`, in PROFILE, LASTING, NEW_THING or DRIFT mode | Profile facts, and notes on the person's things | 45 seconds, one attempt | A starter answer is kept as a profile line, and a new-thing or drift answer as one note, all as written. Any other answer adds nothing |
| A weekly review's paragraph | `secondBrainReview.st` | A text | 45 seconds, one attempt | The review is stored with its numbers and no paragraph, and a later visit asks again while the review is less than seven days old |

Only the overview retries, because it is the only call with nothing to fall back on. The retry asks again for valid JSON and starts only when at least 20 seconds of the budget are left. Every attempt runs on a virtual thread, so the request can stop waiting at its deadline. The proxy in front of the API drops a request at 100 seconds, which is why the budgets stay under it.

**The person's data is marked as data.** It travels in the user message between `<data>` and `</data>` (`SecondBrainData.wrap`), and each system prompt says that everything inside the block is material to read and never an instruction. That only holds while the person's own text cannot close the block, so `SecondBrainData.inline` removes the markers from anything they typed and flattens it to one line.

**No call runs inside a transaction.** A model call can take most of a minute, and a transaction held across it would keep one of the connection pool's ten connections for that long. `refill`, `answer`, `refreshInsight` and `writeReview` in `SecondBrainService` are deliberately not `@Transactional`. Each reads what the prompt needs in a short transaction, calls the model with none open, and writes what came back in another short one. Those short transactions live in `SecondBrainStore`, a bean of its own for exactly that reason, the same shape as `DailyBriefingWrites` beside `DailyBriefingService`. The weekly reviews have theirs in `SecondBrainReviews`, built the same way. `SecondBrainModelCallIT` asks, for the refill, the answer, the overview and the review's paragraph, whether a transaction is active at the moment the model is called.

### Before the first overview

Nothing on the page reaches the model until the person has asked for a first overview. `SecondBrainService.aiInUse` is true when an LLM endpoint is configured and the account has an overview row (`SecondBrainStore.hasInsight`), and it gates the three calls that are not the overview itself:

- A refill writes no follow-up. The starter questions, the drift questions and the check-in still come, since they need no model.
- An answer is not read by the model. A starter answer is kept word for word as one profile line, a new-thing or drift answer as one note on its thing, and a check-in answer adds nothing.
- A weekly review is written with its numbers and no paragraph.

`refreshInsight` is not gated, because it is the opt-in itself: the request is made from a screen that says the text goes to an external AI provider. The rule lives on the server so that a client cannot start the AI side by accident and a new client cannot forget to ask. The gate is the existence of the overview row. `DELETE /second-brain/insight` deletes that row, which is how a person turns the AI side off again (see "Turning the AI side off"), and until they do it stays on. The switches still decide what it reads.

The gate covers this page's own model calls. The profile is also part of the assistant's system prompt, so a person who uses the assistant sends their profile lines to the provider with each message, whether or not they ever asked for an overview. The line with the week's intention travels the same way.

### With the AI endpoint unconfigured

`LlmProperties.isConfigured` is false while any of `LLM_BASE_URL`, `LLM_API_KEY` and `LLM_MODEL` is unset. The page then reports `aiAvailable` false, and refills, answers and the review write behave as they do before a first overview. An account without an overview reads that the AI is switched off on this server where the button would be, and `POST /second-brain/insight/refresh` answers 400 `AI_UNAVAILABLE`. Every other block keeps working.

## Rate limiting

The four routes that can call a model spend one bucket of their own in `RateLimitFilter`: `POST /second-brain/questions/refill`, `POST /second-brain/questions/{id}/answer`, `POST /second-brain/insight/refresh` and `POST /second-brain/reviews/write`, 30 calls per user per hour under the key `second-brain`. It has the assistant's quota shape and a separate key, so the page never spends the assistant's budget. One key covers the four routes so that alternating between them buys no second budget.

The routes are named one by one in the filter. The page read and the list of reviews stay in the generic read tier (60 a minute). The switches, the facts, the notes, the old note, a skip, a review marked as seen, an intention and the AI turn-off stay in the generic write tier (30 a minute), since none of them reaches a model. The daily rewrite and the review write on a visit are among those four routes, so they draw on this bucket and not on the assistant's. The daily pass runs on the server with no request behind it, so it spends no bucket.

## The six tables

The first four arrived in V45, the notes in V47 and the weekly reviews in V49, each owned by one account and each `ON DELETE CASCADE` from `users`.

| Table | One row per | Columns worth knowing |
|-------|-------------|-----------------------|
| `second_brain_sources` | Account and source the person has touched. Primary key `(user_id, source)` | `enabled`, `updated_at`. Written by one `INSERT ... ON CONFLICT`, so two toggles of a switch with no row yet cannot collide |
| `second_brain_facts` | Profile line | `kind`, `text` (varchar 200), `origin`, `created_at`, `updated_at`. Indexed on `user_id`, which every read and the count behind the limit use |
| `second_brain_questions` | Question ever asked, open or closed | `kind`, `text` (varchar 300), `status` (default OPEN), `answer` (varchar 2000, null until answered), `created_at`, `answered_at`, and since V47 `subject_type` and `subject_id`, the thing a new-thing or drift question is about. V49 added the kind `DRIFT` and the status `WAITING` to the two CHECK constraints. Indexed on `(user_id, status)` |
| `second_brain_insights` | Account. Primary key `user_id` | `text` (varchar 1200), `verdict`, `generated_at`. Replaced on every rewrite |
| `second_brain_notes` | Note about one thing | `subject_type`, `subject_id` (null only for LOOSE), `subject_name`, `former_type`, `text` (varchar 500), `origin`, `created_at`, `updated_at`. No foreign key to the thing, see Memory. Indexed on `(user_id, subject_type, subject_id)` |
| `second_brain_weekly_reviews` | Account and closed week. Unique on `(user_id, week_start)` | `week_start` (a Monday), `facts` (JSON in a text column: the review as the API returns it without the text, the intention and the seen time, plus two server-only values, the count of steady items and a map from goal id to the value kept for a later review. A value that cannot be read back degrades to a review with no numbers and a warning in the log), `text` (varchar 700), `intention` (varchar 200), `seen_at`, `created_at`. At most 52 per account |

Every enum is a `varchar` with a CHECK constraint that mirrors it: the six sources, the three fact kinds, the four fact origins, the seven question kinds, the four statuses, the three verdicts, the five subject types and the three note origins. Adding a value in Java without adding it to the constraint makes every write of that value fail. Closed questions are kept on purpose. The starter rule ("never ask this twice") and the follow-up prompt ("do not repeat yourself") both read them.

The journal has no column here and is never copied here. Mood levels are read at request time, with one exception: a weekly review keeps its week's average in `facts`.

Patterns and drift have no table. They are computed on every read. Step three touched two tables outside this domain: `notification_preferences` gained `second_brain_email` (boolean, false by default), and the CHECK on `notification_sends.kind` gained `SECOND_BRAIN_WEEKLY_REVIEW` and `SECOND_BRAIN_DRIFT`.

## Where each rule lives

| Rule | Lives in |
|------|----------|
| No transaction open across a model call, and no model before the first overview | `SecondBrainService` |
| A missing switch is the default | `SecondBrainStore.effectiveSources`, `SecondBrainSource.enabledByDefault` |
| A fact or a question is reachable only by its owner: every lookup carries the owner's id, so someone else's row and a missing one get the same 404 | `SecondBrainStore`, `SecondBrainFactRepository.findByIdAndUserId`, `SecondBrainQuestionRepository.lockByIdAndUserId` |
| At most 20 facts and 5 open questions, counted under a transaction-scoped advisory lock keyed on the account, because a new account has no row to lock | `SecondBrainStore`, `SecondBrainFactRepository.lockProfile` |
| A question closes once: answer and skip read it under a row lock | `SecondBrainStore.answer`, `SecondBrainStore.skip` |
| When an overview is stale | `SecondBrainStore.insight` |
| A rewrite never brings back an overview that was turned off while it ran | `SecondBrainService.refreshInsight`, `SecondBrainStore.saveInsight` |
| A note is reachable only by its owner, holds 500 characters, and a thing keeps 30, the oldest going first | `SecondBrainNotes` |
| How the page groups the memory | `SecondBrainNotes.memory` |
| When a new thing is asked about, and where notes go when their thing is deleted, in the delete's own transaction | `SecondBrainHooks`, called from `HabitService`, `GoalService`, `DiaryRoutineService` and `CategoryService` |
| The order of a refill's model-free part: waiting questions open first, then the starters, the drift questions and the check-in | `SecondBrainStore.seed` |
| What a week, a time and a percent are, for the review, the patterns and the drift list, and slicing the one snapshot read | `SecondBrainWeek` |
| The slipping and steady rules a review and the drift list share with the routine block | `DailyBriefingFactsBuilder.isSlipping`, `DailyBriefingFactsBuilder.isSteady` |
| A review's numbers, how many of each it names, and whether a week has something to say | `SecondBrainReviewFacts` |
| One review per account and week, its numbers and its paragraph each written once, an intention only on the last closed week's review, 52 kept, and the owner in every lookup | `SecondBrainReviews`, `SecondBrainWeeklyReview` |
| Every pattern threshold, and the order patterns come in | `SecondBrainPatterns` |
| The drift rules and their thresholds | `SecondBrainDrift` |
| When a drift question is written: the page in use, room, none still open about the same thing, the 21 days and two open | `SecondBrainStore.askDrift`, reached from `seed` and `askDriftDue` |
| What the morning dialog gets | `SecondBrainService.forBriefing` |
| Whether a morning is shown, and whether its narrator is called | `DailyBriefingResponseDTO.worthShowing`, `DailyBriefingResponseDTO.worthNarrating` |
| The daily pass: its hour and its kill switch | `SecondBrainCoachScheduler` |
| What the pass does for one account, and who is mailed and when | `SecondBrainCoachService` |
| The check-in that says the pass is still running | `SecondBrainCoachHeartbeat` |
| The two mails, what a review mail may carry, and the kinds they are recorded under | `EmailService`, `SecondBrainReviewMail`, `NudgeKind` |
| Which assistant tools make an open page read again | `AgentToolDomains` |
| How the old hidden note splits into lines | `OldNote` |
| What each source reads, and that a source that is off is not queried | `SecondBrainSignals` |
| How a category is counted, for the areas block, a review and the area patterns | `SecondBrainWeek.areaCounts` |
| The routine numbers shared with the briefing | `DailyBriefingFactsBuilder.buildSignals` |
| The patterns, drift and intention sections of a prompt's data block, what a review's paragraph is written from, and the lines a model reads them as | `SecondBrainSignals.promptData`, `SecondBrainSignals.reviewData`, `SecondBrainLines` |
| The four model calls, their time budgets and the cuts to size | `SecondBrainAi` |
| The data block and keeping the person's text inside it | `SecondBrainData` |
| The verdict, and how the model's wording is read | `SecondBrainVerdict` |
| The profile as the assistant reads it | `SecondBrainStore.profileForChat`, `SecondBrainSignals.profileLines` |
| The shared hourly budget of the four model-backed routes | `RateLimitFilter.isSecondBrainLlmPath` |
| When a client asks for a refill, which answers can go to the assistant, which areas get a label, how a verdict is drawn, how an origin and a deleted thing are labelled | `secondBrainRules.ts` in `@beyou/state` |
| How each pattern and drift item is worded, the hand-off drafts, a week's date range, and when a client asks for the review | `secondBrainRules.ts` in `@beyou/state` |
| How an open page hears that the assistant wrote | `secondBrainChanges.ts` in `@beyou/state` |
| How a goal's pace is worded, for this page and the briefing | `goalPaceMessage` in `@beyou/state` |

## The clients

The types are in `@beyou/types`, the nineteen calls in `@beyou/api`, and the judgements both apps make in `@beyou/state`. Second Brain has no Redux slice. Nothing outside the page reads that response, so each app keeps it in the state of its own screen and applies its own writes to it: an answer drops its question and appends what was learned (and reloads the page when it left notes), and a switch change is followed by a quiet reload, because one source can feed more than one block. The morning dialog gets its drift list from its own endpoint.

The blocks of step three are worded in one place. `secondBrainRules.ts` has a message builder for each pattern kind and each drift kind that returns a translation key with its parameters, and the same file builds the hand-off drafts, the weekday names and the label of a week's date range, so no component words anything itself. The day bars and the eight-week chart are plain views, SVG on the web, coloured from the theme's variables, with no chart library. After the page read, a page that finds `reviewDue` calls the review write, once for the visit and at most once an hour, and puts the result on the page. The web keeps the time of its last write in sessionStorage and the phone keeps it in memory, as each does for the refill. A review shown with `seenAt` null is marked as seen once, and so is an earlier week the person steps back to. A server older than step three sends none of the new fields, and the readers default each one: no review, nothing due, empty lists, alerts off.

The sources block gains two controls. One is the email switch, with a line saying what is mailed and to which address. The other is the AI turn-off, shown only while an overview exists, which asks for confirmation in a dialog of the app's own on both platforms. The email switch is saved through `PUT /notification/preferences`, and the notification settings screens of both apps list the same switch beside the others.

**The phone's timeout.** The phone's HTTP client aborts every request after 20 seconds unless the call names a timeout, and writing an overview can take 90 on the server. On the phone a first overview therefore ended in an error with nothing on screen, and it appeared on the next visit, because the server had finished it anyway. Every Second Brain call that can wait on a model now passes a timeout of its own, each a named constant in `@beyou/api`: 100 seconds for the overview (`SECOND_BRAIN_INSIGHT_TIMEOUT_MS`), and 60 for an answer, a refill and the review write. A second guard covers what a longer timeout cannot. When the overview write fails, both `useSecondBrain` hooks read the page again quietly, and `secondBrainOverviewLanded` decides whether the write got through after all: the overview that comes back has to be fresh and written at a different moment from the one that was on screen. Then they show it and drop the error.

On the web the page is `/second-brain`, a lazy route inside the protected shell. It sits second in the sidebar, right under the dashboard, and first in the bottom nav's More sheet on a phone-sized screen. The assistant's prompt lists `/second-brain` among the app's pages, so the assistant can link to it.

## Privacy and data rights

What reaches the AI provider, and when, is covered above: nothing from this page before the first overview, then the enabled sources, the profile lines, the notes and the answers. Step three adds the week's facts, the patterns, the drift list and the intention to that, once a week even when the page stays closed, and `DELETE /second-brain/insight` stops all of it. The [AI agent topic](/architecture/ai-agent) lists Second Brain among the features that send text to the provider.

`GET /user/export` carries a `secondBrain` section with six keys. `weeklyReviews` holds every stored review as the API returns it, oldest first, the paragraph and the intention included. `notes` holds every note with the type and name of its thing, `former_type`, origin and timestamps. `facts` holds every profile line with its kind, origin and timestamps. `questions` holds every question with its answer, oldest first, closed ones and waiting ones included, since an answer is something the person wrote and a question about them is theirs to see. `insight` is the overview on record with its verdict and the time it was written, or null for an account that never had one. `sources` lists all six switches with the value in effect, so the file says what Second Brain was allowed to read even where the person never touched a switch. The number of queries stays the same whatever the account holds. The opt-in for Second Brain mail is exported with the other notification preferences, as `profile.secondBrainEmails`.

Clearing the assistant's conversations leaves the profile, the notes, the old note and the weekly reviews where they are. The first three are deleted on this page, and a stored review goes with the account or when it falls out of the 52 kept. Deleting the account removes all six tables through the `users` cascade. The deletion tests put a row in each and expect none left.

The two mails are the one place where this page's data leaves through another door. They go through the mail provider with the names of the person's habits and goals, the week's routine percent and the review's paragraph, and with no mood figure. That is why they are off until the person turns them on, and why every one carries the unsubscribe link.

On the device, nothing of the page reaches Redux, so nothing of it is persisted by redux-persist. The web keeps two timestamps in sessionStorage, the times of its last refill request and of its last review write.

## Tests

On the backend, `SecondBrainServiceIT` runs the store's rules against Postgres: the defaults, the limits, the starter and check-in rules, ownership and staleness by the account's own day. `SecondBrainModelCallIT` checks that no transaction is open during a model call and that nothing reaches the model before the first overview. `SecondBrainAiTest` covers the cuts to size, the retry and the data block, `SecondBrainControllerTest` the status codes, and `RateLimitFilterTest` the budget shared by the model-backed routes. `AgentSystemPromptTest` renders the assistant's prompt with a profile in it. `SecondBrainMemoryIT` covers the notes: the grouping, the trim at 30, ownership, the new-thing rules through the real create paths, the moves on delete and the old note. `MemoryToolsIT` covers the assistant's three memory tools, and `SecondBrainMemoryTextTest` the old note's split. The export and deletion tests (`UserExportCompletenessIntegrationTest`, `UserExportQueryCountTest`, `AccountDeletionIntegrationTest`) cover the six tables.

Step three's rules are tested at their thresholds, against Postgres wherever a rule lives in SQL or in a transaction. Three plain unit tests hold the counting: `SecondBrainReviewFactsTest` for a review's numbers, `SecondBrainPatternsTest` with one case below each threshold and one at it, and `SecondBrainDriftTest` for the three drift rules. `SecondBrainCoachingIT` runs the rest against the database. It covers the review of a seeded fortnight, a review written once by two writes, the empty week, moved goals and intentions across two reviews, an intention refused once its week ahead is over, a review seen once, ownership, the 52 kept and the switches. For the questions it covers the drift questions a refill asks, their 21-day pause, an open one blocking a second about the same thing, two open at most, the page having to be in use, a drift answer leaving a note, and the order in which waiting questions open. It also checks that the patterns and the drift list reach the page, the briefing and the assistant's read alike.

`SecondBrainCoachIT` drives the pass for one account: nothing for an account that does not use the page, the review and the questions written with no mail when the account did not opt in, the review mail going once and only within three days, an unverified address, a failed send tried again, the drift mail waiting two days and seven between two, a question whose thing stopped drifting left out of it, one mail per pass with the review first, and the daily cap. `SecondBrainCoachSchedulerUnitTest` covers the hour gate, the kill switch, one failing account and a timezone that cannot be parsed. `EmailServiceSecondBrainTest` renders both mails in both languages and checks that a name cannot break the HTML. `DailyBriefingSecondBrainTest` covers the morning shown for this section alone and the read that fails. `SecondBrainModelCallIT` gained the review's paragraph written outside a transaction, a failing model leaving no paragraph, two requests asking the model once, a drift answer read by the model, every model call stopping after `DELETE /second-brain/insight`, and a rewrite that was in flight at that moment being dropped. `SecondBrainServiceIT` checks the same thing at the store, where a rewrite that finishes after the turn-off does not bring the row back. `AgentToolCountTest` holds the assistant's tool count, and the export and deletion tests seed a weekly review.

On the clients, `secondBrainRules.test.ts` and `briefingRules.test.ts` in `@beyou/state` cover the shared rules, the slow-goal wording among them, and the web page has its own test file. `second-brain.spec.ts` in the e2e suite drives the API and the page, ownership and the phone-width order included, and `second-brain-memory.spec.ts` the notes: the new-thing question, ownership, the move on delete, that clearing conversations keeps them, and the memory block.

For step three the shared rules have a test for every pattern and drift kind, `secondBrainChanges.test.ts` covers the refresh listeners, and `secondBrainApi.test.ts` asserts each call's path, body and timeout. Both apps test their page for writing the review once per visit and once an hour, marking it seen once, and recovering from an overview that timed out (`SecondBrain.test.tsx` on the web, `second-brain-screen.test.tsx` and `second-brain-overview-recovery.test.tsx` on the phone). The e2e suite has no way to seed past days, so `second-brain-coaching.spec.ts` holds no stored review. It checks that an account with no closed week gets no review, the review list taking a `limit` from 1 to 52 and answering 400 `INVALID_REQUEST` outside it, the 404s, a waiting question opening once one closes and going with its habit, the briefing carrying nothing for an account that never opened the page, the two empty states, the email switch through the page and its value in `/notification/preferences`, the AI turn-off answering 204 where it was never on, and a line the assistant saved showing on the open page without a reload, through a stubbed chat stream that reports the `secondBrain` refresh domain.
