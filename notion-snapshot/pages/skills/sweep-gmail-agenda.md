<!-- Read through the Notion connector on 2026-11-30T21:34Z (Builder session: first chat run after the Sweeper pause; known bills, one-line triage, no all-day for day-to-day tasks). Canonical spec lives in Notion. Formerly gmail-sweep.md. Personal email addresses redacted. -->
<page url="https://app.notion.com/p/3fe107b19b4980a7a771d69a0746f355">
<ancestor-path>
<parent-data-source url="collection://3fe107b1-9b49-80fe-8401-000b3da753cf" name="Skills Mapping"/>
</ancestor-path>
<properties>
{"Access":"Sensitive","Documentação":"https://claude.ai/artifact/WJCK7xBZPao79mhESu5MVJ","Integrations":["Gmail","Google Calendar","Outlook"],"Mission":"One daily look at email and calendar: what Odara has today, what is new, what needs her, what she is waiting on, and a safe archive-only cleanup of low-value mail. Protects sensitive and transactional mail. Never sends, never deletes automatically.","Name":"Sweep (Gmail + Agenda)","Part of":["https://app.notion.com/p/415107b19b4981c89304d079c61d31f1"],"Recurrency":"On demand (also offered in Bom Dia). No schedule.","Referencia Interna":"22/11/2026 v3 (Builder): renamed from Gmail Sweep; reads Google Calendar (primary, Pessoal, Travel in full; Fortis busy only). Last real run stores date + time of the last completed sweep (What's New). Pilot: archive only, review 21/12/2026. No filters, no schedule. Pilot record in the Grab & Go task. 23/11/2026: Hotmail added as a second mailbox with its own rules (section Hotmail).","Status":"Active","Trigger":"\"Sweeper\" = the card-set ritual (app link in Documentação). In chat, Cleanup (default): \"roda o Sweep\", \"gmail sweep\", \"limpa meu Gmail\", \"organiza minha Inbox\", \"vamos ver meu Gmail\", and the Bom Dia quick action. Review (read-only) only on an explicit ask (\"só olha, não mexe\"). Hotmail only when named: \"limpa meu Hotmail\". A direct calendar instruction does only that.","Type":"Skill","Use Cases":"Runs the Obligations Checar Emails and Responder Amigos / Famílias. Dashboard My Day / What's New / Needs Me / Waiting / Cleanup; drafts replies in Odara's Voice when asked; archives newsletters into Pré-Arquivo/30 dias; up to 3 events, passed to Bardim only on her word.","Last real run":"2026-11-30T20:56:00Z"}
</properties>
<content>
<callout icon="📬" color="purple_bg">
<b>SKILL · Sweep (Gmail + Agenda) · v3 pilot</b>

One daily look at email and calendar: what Odara has today, what is new, what needs her, what she is waiting on, and a safe cleanup of low-value mail. Decision-first and voice-friendly. Runs on demand and as a quick action offered in Bom Dia. Formerly "Gmail Sweep".
</callout>

**Used by:** any agent. No owner, but Access Sensitive: it reads her inbox and calendar.

**Trigger:** **Cleanup is the default** (Odara, 28/11/2026): "roda o Sweep", "gmail sweep", "limpa meu Gmail", "organiza minha Inbox", "vamos ver meu Gmail" and the Bom Dia quick action clean first and then show only the summary. **Review** (read-only) only when she asks for it explicitly ("só olha, não mexe"). A direct calendar instruction ("bloqueia uma hora amanhã") is not a sweep: do only that.

**Status:** Active · pilot since 21/11/2026, review on 21/12/2026. Archive only: the sweep does not trash. No schedule, no Gmail filter, no automatic deletion, never sends.

| Overview | |
| --- | --- |
| Type | Skill |
| Part of | Bom Dia Claude (quick action: offered, not executed). In the Bom Dia rebuild, its Agenda step should reuse this skill's My Day instead of a second calendar read. |
| Access | **Sensitive (G22)**: reads her inbox and calendar |
| Recurrency | On demand. A scheduled run needs a separate approval. |
| Sources of truth | Gmail for messages. Google Calendar for confirmed events and time blocks. Existing tasks: Task Backlog `collection://a4f2dc93-71ae-44c6-8049-b2cd8f752220`. Travel events: Regras do Odyssey Travel Calendar. Reply tone: Odara's Voice. |
| Connectors | Gmail ✅ (read, labels, archive, drafts) · Google Calendar ✅ (read; create only on direct request) · Outlook / Hotmail ✅ (read, move to folder, trash; connected 23/11/2026) · WhatsApp ❌ (test pending in Grab & Go) |
| Delivery | The five-section command panel: Calendar (Today / This Week) · Gmail metrics · Cleanup · Needs Me · Radar. Visual symbols follow Odyssey Visual Language v1. Drafts proposed inline when useful; Gmail drafts saved only on explicit request, never sent. **Sweeper** (Odara, 30/11/2026): the skill's card set, the morning ritual on her phone (https://claude.ai/artifact/WJCK7xBZPao79mhESu5MVJ): (1) "O que você quer de hoje?" → curadoria do dia (up to 5 priorities, Radar); (2) Hoje \| Semana, grouped; (3) inbox in three states (done alone, waiting for her, decided by her); (4) comment and "mandar para Persona" (👀 FYI or 🫵 Action Needed, email references only); (5) "Revisar inbox parada". ↻ Atualizar reruns everything. Closing writes Last real run and the pilot line. |
| Last test | 22/11/2026: Review run, Gmail + Calendar. |

## Calendars read

| Calendar | How |
| --- | --- |
| Primary ([redacted]) · Odara (Pessoal) · Odyssey Travel Calendar | In full. |
| 🪶 Tarefas · 🔺 Prazos · 🔁 Rotinas (main account, created 24/11/2026) | In full. See "Task calendars" below. |
| Odara Menezes [Fortis] | Busy blocks only, no titles or details. |
| Família · Holidays in Brazil | Only when relevant to today or a decision. |

## Task calendars

Since 24/11/2026 tasks also live in Google Calendar, in three calendars of the main account that Odara can switch on and off. **Gibbs owns them** (review at the retreat). The Backlog stays the record of done / not done; the calendar says when she plans to do it.

| Calendar | What goes in | Form | Window |
| --- | --- | --- | --- |
| 🪶 Tarefas | Flexible tasks from the Backlog with a suggested slot | Timed block, 15–60 min, Backlog link in the description | Next 7 days only, refilled weekly |
| 🔺 Prazos | Hard dates: renewals, government deadlines, bills | All-day, free, reminder days before | Current month + the few big hard dates ahead |
| 🔁 Rotinas | Recurring Backlog routines | Timed recurring block at a plausible slot, free, no reminder; monthly ones spread two per weekend. Never all-day | Recurring |

- **Reminders and task blocks are flexible:** mark them free so other things can go on top, and never place them early in the morning (from about 13:00 on, unless Odara picks a time). Odara, 25/11/2026.
- **No all-day for day-to-day tasks** (Odara, 30/11/2026): routines, reminders and other non-critical tasks are a timed block, marked free, at a slot that looks reasonable, so she can drag it on her phone in Google Calendar. All-day is only for real hard dates (🔺 Prazos).
- Appointments with other people stay in the primary calendar; personal fixed appointments and birthdays stay in Odara (Pessoal).
- **Done = ✅ at the start of the title.** When Odara says a calendar task or routine is done, add "✅ " to that event (for a recurring routine, only that occurrence) and update the Backlog row (Marca como feito). Never delete a done event.
- A flexible task whose time passed without ✅ is **not** lost: the sweep lists it under Needs Me ("ficou para trás") with a new slot to propose.

## Notes to self (🤌🏻 Eu comiga mesma! +Odyssey)

Odara captures ideas at night by email to her +odyssey address ([redacted]; Gmail plus addressing, same inbox). Her Gmail filter labels these `🤌🏻 Eu comiga mesma! +Odyssey`. Optional subject tags: `#tarefa`, `#ideia`, `#retiro`, `#hacker`, `#compra`.

- Each run reads `label:🤌🏻 Eu comiga mesma! +Odyssey` plus `from:me to:me in:inbox` since Last real run.
- Output block **🗒️ Suas notas**, right after the day's priorities: one line per note with a proposed home and a reply code (N1, N2…).
- On her code: register it, then archive the note. Never route without her code.

## The dashboard

**Output contract · approved by Odara, 23/11/2026.** An operational command panel, never a chronological digest. Exactly five sections, in order. No empty noise. Mobile-scannable. Visual code is semantic.

### Odyssey Visual Language v1

| Symbol | Fixed meaning | Applies to |
| --- | --- | --- |
| 📌 | Fixed event / non-flexible time | Calendar |
| 🪶 | Flexible block / can be rescheduled | Calendar |
| 🔺 | High priority | Any section |
| 👀 | Pending with others / awaiting an external response | Gmail, calendar, task radar |
| 🫵 | Action needed from Odara | Decisions and tasks |
| ⛔ | Blocked by a dependency | Any section |
| 🆕 | New item or discovery | Email and radar |

Do not use 🔒, 🔥 (as visual priority), ⏳ or ✨ in the rendered dashboard. Existing Gmail labels (🔥 Action Needed, ⏳ Waiting) are not renamed.

### 1. 📅 Calendar
Grouped blocks (28/11/2026): consecutive events of the same activity show as one line. Today: heading linked to the week view (`https://calendar.google.com/calendar/u/0/r/week?utm_source=chatgpt.com`), table `Time | Event | Flexibility | Comments`; Fortis busy/free only. This Week: same link, a few short bullets for hard dates, critical commitments, conflicts, preparations.

### 2. 📬 Gmail
One inline line: `📥 Inbox **u / t** · 👀 Pending **n** · 🆕 New **n** · 🫵 Action Needed **n**`. No methodology under it. Pending shows — when not verifiable. New counts since the previous Last real run.

### 3. 🧹 Cleanup
Short bullets of actual work, completed operations first. No zero-count bullets. Review mode: a single "No changes — Review mode." bullet. When there is a triage (step 7), show it here as one compact table `Destino | O que é · por que importa (ou não)`, grouped by destination, never a raw list of senders. Pilot remains archive only; no Trash without specific approval.

### 4. 🫵 Needs Me
Lead with the number of truly new decisions. Each item: clickable title to the real Gmail thread, one- or two-sentence grounded context, recommendation, full inline DRAFT only when the next move is hers. Never reintroduce resolved conversations. At most one decision-enabling question.

### 5. 👀 Radar
External waits, blocked dependencies, approaching hard dates, at most three discoveries (🆕). No Noticeboard note without her instruction. Settled matters never come back to Radar: Slack Pro trial on the Oddyssey Plan workspace (no card on file; if used, the Free plan) — Odara, 30/11/2026.

## Label architecture

| Kind | Gmail label | Meaning |
| --- | --- | --- |
| Retention | `Pré-Arquivo/30 dias` | Temporary information, out of the inbox, still searchable. Nothing deleted by age during the pilot. |
| Category | `Pinterest` | Pinterest recommendation and inspiration emails. |
| Category | `Eventos` | Promotional newsletters from Fever, Ticketmaster and other event providers. |
| Category | `Profissional` | Professional newsletters, AI updates, career content. |
| Category (protected) | `🧾 Comprovantes` | Receipts, tickets and proof of payment. Never retention, never Trash. |
| Category (protected) | `💼 Carreira` | Job applications, employers, work accounts, career documents. |
| Status | `🔥 Action Needed` | She must act. Stays in the inbox. |
| Status | `⏳ Waiting` | Waiting on someone else. Stays in the inbox during the pilot. |

New retention periods are siblings under `Pré-Arquivo/`; new labels need her yes. Existing labels are never removed or renamed during a sweep. Housing alerts arrive labelled `Spain Housing 2026` by her own filter.

**Protected: never temporary-retained, archived by the sweep, or deleted.** Immigration, visa, residence, consular · employment, termination, legal · banking, billing, important financial records · healthcare · housing agreements and administrative documents · tickets, reservations, receipts, purchase confirmations, event changes, cancellations, refunds · anything that needs a reply or decision · anything uncertain · explicit exclusions until Odara releases them: **DiR Tuset / Santander**. **Uncertain stays in the inbox.** Exception, **known bills** (Odara, 30/11/2026): a bill, receipt or payment proof from a sender and matter already known (rent to Aticco, Apple, Orange, Amazon orders…) is filed straight away with its category label (Contas Aticco, 🧾 Comprovantes, Compras/…), out of the inbox, read, no retention, never Trash. Never infer that a bill was paid, an account secured or a government notice resolved.

## Hotmail (Brazil life archive)

Separate mailbox with its own rules (23/11/2026), only when she names it. Trash allowed for approved classes (promotions, LinkedIn, small receipts, known notices); folder `Recibos` for significant purchases; named folders for open disputes; inbox = actions only.

## Steps

1. **Pick the mode.** Cleanup is the default; Review only on an explicit read-only ask. Never ask "continue?" for operations this page authorizes. Group what is one decision into one question with a recommendation.
2. **Read the calendar** (calendars table above).
3. **Read Gmail:** inbox, plus everything received since Last real run.
4. **Protect first.**
5. **Classify:** action needed · waiting · reply needed · receipt · career · informational · Pinterest · Eventos · Profissional · uncertain.
6. **Reconcile before proposing** (Backlog, calendar duplicates; resolved items stop being pending).
7. **Clean up (Cleanup mode only).** Eligible threads get one category label + `Pré-Arquivo/30 dias` and leave the inbox. Receipts get 🧾 Comprovantes, career mail 💼 Carreira. Unread means only new mail Odara has not seen yet (24/11/2026). Known bills are filed as described in the Protected callout. **Triage of the rest** (Odara, 30/11/2026): every other non-protected thread outside an approved category gets one line — what it is and why it would (or would not) matter to Odyssey — and a destination: 🗂️ archive with a category, ⏳ 30D (`Pré-Arquivo/30 dias`), 60D (`Pré-Arquivo/60 dias`), or 🗑️ Trash when it clearly adds nothing (past events, test mail, generic promotions, ended trials). The useful fact goes to Radar before the mail leaves (for example a public holiday). The triage is shown as one grouped list with a single question; Trash runs on her yes for that list. Mark archived threads as read, and also any thread already shown to her in a sweep report. **No Trash during the pilot** unless she asks for a specific batch.
8. **Drafts** only when she asks, in Odara's Voice. **Never send.**
9. **Events:** at most 3; to Bardim only on her word.
10. **Finish:** one reconciled dashboard; set Last real run (date + time) after successful completion; append a counts-only line to the pilot record.

## Retention policy

**Pilot (until 21/12/2026):** archive only; Trash only when Odara asks for a specific batch. Auditable record (counts and thread references, not content). **Target rule (to be tested at the review):** archive-and-review by default (60 days), straight to Trash only for an approved list; never protected classes.

## Approvals and limits

- **Inside a sweep she started:** read, classify, check tasks; apply approved labels and archive eligible threads; save a dictated draft; update Last real run; create one calendar event she asked for directly.
- **Needs her yes:** Trash or delete (each batch); new labels, filters or rules; marking as read in bulk; creating Backlog tasks; posting to Bardim; proposing an event found in email; changing retention; a scheduled run.
- **Never:** send, forward or reply; automatic deletion; editing or deleting calendar events without a direct request; summarizing an unread thread; copying email content into shared pages (G22); Fortis event details.

## Status and decision log

| Date | Decision | Why |
| --- | --- | --- |
| 28/07/2026 | First real workflow; Gmail tested OK. | |
| 11/11/2026 | Back from Paused to Active. | |
| 21/11/2026 | v2: retention and category labels; on demand only. | Approved by Odara. |
| 21/11/2026 | v2.1: Review / Cleanup modes, protected classes, DiR Tuset / Santander excluded. Pilot = archive only. | Odara with the Builder. |
| 22/11/2026 | v3: renamed Sweep (Gmail + Agenda); reads Google Calendar. | Odara approved. |
| 23/11/2026 | Hotmail added with its own rules. | Odara with the Builder. |
| 24/11/2026 | Task calendars, ✅ done convention, +odyssey capture. Unread = only new, unseen mail. | Odara with the Builder. |
| 25/11/2026 | Output contract confirmed as final. | Odara with the Builder. |
| 28/11/2026 | Cleanup default; grouped calendar blocks. | Odara, reconciled by Hacker. |
| 29/11/2026 | Sweep app rebuilt on these rules; open decision on a promotions/news category. | Odara asked Hacker to restore the rules. |
| 30/11/2026 | First chat run after the Sweeper pause. Known bills filed straight away with their category; one-line triage with destinations (archive, 30D, 60D, Trash) replaces the vague "no category" question; Trash allowed for the triage list on her yes; day-to-day calendar tasks are timed + free, never all-day; Slack trial settled. | Odara, live with Hacker, after testing the Sweep in chat. |
</content>
</page>
