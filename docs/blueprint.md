# Death Note Quiz Bot — Bot specification

**Archetype:** content

**Voice:** engaging and informative — write every user-facing message, button label, error, and empty state in this voice.

Conversational multiple-choice quiz bot for Russian-speaking fans of Death Note (Тетрадь смерти). Users can start a quiz, answer 10 questions with inline buttons, receive immediate feedback with explanations, view final scores, and replay. Session history tracks up to 100 attempts per user with scores and answers.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- Russian-speaking Death Note anime/manga fans
- Casual quiz participants
- Hardcore collectors of trivia

## Success criteria

- Users complete full quiz sessions with 100% question tracking accuracy
- Session expiration enforced after 24h inactivity
- Score summaries and explanations displayed correctly

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open main menu with quiz start, rules, and results
- **Начать викторину** (button, actor: user, callback: quiz:start) — Initialize new quiz session
- **Правила** (button, actor: user, callback: rules:show) — Display quiz rules and scoring
- **Мои результаты** (button, actor: user, callback: results:view) — Show user's past quiz attempts

## Flows

### quiz_start
_Trigger:_ quiz:start

1. Display question 1 with A-D buttons
2. Store session state

_Data touched:_ Quiz session

### answer_submission
_Trigger:_ button:answer

1. Validate selection
2. Show correct/incorrect status
3. Display explanation
4. Update score
5. Show next question button

_Data touched:_ Quiz session, User

### quiz_completion
_Trigger:_ quiz:end

1. Calculate final score
2. Show summary of all answers
3. Offer replay and sharing options

_Data touched:_ Quiz session, User

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram user profile
  - fields: telegram_id, display_name, quiz_attempts
- **Quiz session** _(retention: session)_ — Active quiz state
  - fields: current_question_index, score, answered_questions
- **Question** _(retention: persistent)_ — Quiz question with options
  - fields: text, options, correct_index, explanation

## Integrations

- **Telegram** (required) — Bot API messaging and inline buttons
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Manage question bank content
- Configure quiz length (default 10) and timeout (24h)

## Permissions & privacy

- Store user quiz attempts securely
- Session data auto-deletes after 24h inactivity
- User history retains last 100 attempts only

## Edge cases

- User selects multiple answers for same question
- Quiz session expires mid-quiz
- Question bank has fewer than 10 questions (though brief specifies 20)

## Required tests

- Verify quiz restart after timeout
- Validate score calculation across 10 questions
- Confirm button disabling after answer selection

## Assumptions

- Quiz length remains fixed at 10 questions
- Question bank contains 20+ unique questions
- Russian language is sole supported locale
