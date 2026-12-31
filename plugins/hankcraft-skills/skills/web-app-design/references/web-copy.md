# Write and review product pages and interface text

Follow the requested market, voice, glossary, length, and file format. Write only the languages requested. Unless the brief specifies a market, use Taiwan conventions for Chinese and plain international English for English.

## 1. Find the decision

Use the brief, product behavior, approved terms, and any research already available. Who just did what? What do they need to know before they act again? Answer that question in one sentence. An imagined concern can guide a headline. Only a documented customer statement can support a testimonial.

Separate what the product does from what the draft claims and what remains unknown. Trace a promise to a rule, demonstration, or other evidence. If sources conflict, use the authoritative rule or flag the conflict. Never supply missing performance figures, customer stories, privacy guarantees, or commercial terms.

With facts alone, draft the purpose, any limit that affects the choice, and the next action. A source paragraph or a new positioning exercise is unnecessary.

## 2. Give each part a job

| Place | What the reader needs |
| --- | --- |
| First screen | Connect a recognizable situation to the product's use. Let the heading, supporting line, and image share the explanation. Give the reader a way in. |
| Brand story | Show a choice the team made for this audience and the tradeoff behind it. Keep a distinctive point of view when trimming words. |
| Features, cases, and FAQs | Show what someone does and what they see. Use a documented case to support a claim. Answer a remaining objection with the relevant condition or exception. Omit sections that add nothing. |
| Pricing, checkout, access, and deletion | Before commitment, identify who can act, what changes, who is affected, and whether it can be undone. Show actual currency, charge, unit, and renewal interval. Preserve approved legal wording. |
| Navigation, forms, and controls | Name the destination, label the input, and state requirements before submission. Use the verb for the immediate effect. Distinguish viewing, changing, saving, and replacing. |
| Empty, waiting, and error states | Explain what is known and offer a safe next step. Keep the tone calm. If submission times out with no receipt, point to the activity record when available. Avoid a duplicate submission. Do not infer a cause, outcome, deadline, or data safety. |
| Confirmation and completion | Before the action, state its scope and consequences. Afterwards, name the result the product can confirm. A request in a queue still needs a decision. |

## 3. Compose for each audience

For localization, recover the intent before setting the source aside. Write each version from the same facts. Sentence order, humor, line breaks, and sentence count can differ. Honor requests for literal wording and fixed terms.

**台灣繁中。** 用讀者在工作中會說的動詞和介面名稱，例如「匯出明細」。術語依行業習慣。依品牌選用「你」或「您」，語意清楚就省去重複稱呼。涉及不同角色時寫明責任。保留否定、先後與限制，例如「店長核准後，店員才能退款」。用全形中文標點，別靠驚嘆號或刻意撒嬌拉近距離。

**English.** Pair a familiar verb with a specific object, such as "Export receipts". Say who initiates a change when responsibility matters. Keep negatives and qualifiers close to the action they govern. Use the vocabulary readers use at work. Let contractions follow the voice. Read labels aloud to catch translated idioms and unnecessary words.

| Direction | Source | Localized copy | What must survive |
| --- | --- | --- | --- |
| English to Taiwan Chinese | You can enter the parcel number instead of scanning the label. | 不方便掃描標籤？也可以手動輸入包裹編號。 | Typing remains a choice. A failed scan is unnecessary. |
| Taiwan Chinese to English | 先暫停訪談，下次可以從這裡繼續聽。 | Pause the interview and pick up where you left off. | The player remembers the listening position. |

## 4. Edit for meaning and voice

Correct factual errors first. These checks help diagnose a line without a word blacklist or a guess about its author.

- **Conversation.** Say the answer to the reader out loud. Which words sound like instructions translated one word at a time?
- **Substitution.** Could a rival use the entire opening unchanged? Restore the product choice that matters here. Familiar controls can stay familiar.
- **Demonstration.** Point to the action or visible outcome behind each abstract benefit. Use that detail in the line.
- **Deletion.** Read without the ending. Cut it if it contributes neither information nor a deliberate change of tone.
- **Evidence.** Check comparisons, numbers, and causal claims against their source. Narrow the promise to what the evidence supports.
- **Rhythm.** Listen across sections for repeated questions, lists, and slogans. Vary the pace where emphasis changes. Keep turns of phrase that express the brand's view.

## 5. Check what each reader expects

Hide the other language. Read one version as a complete task. Restate the actor, action, object, prerequisites, timing, cost, and result, including recovery. Compare that account with the product facts. Repeat independently, then compare the accounts. Agreement can hide the same mistake in both drafts.

Check minimums against maximums, possibilities against guarantees, defaults against exceptions, and negation in both directions. If a plan bills annually, show the annual debit. Label any monthly equivalent as an average. Keep role restrictions explicit in each version, even in a confirmation. For example, if the rule only covers removing access, keep file retention and the ability to undo removal as separate open questions outside the copy.

Follow the same terms through the heading, field, action, confirmation, and result. Use [interface verification](verification.md) for working screens. Inspect each language at phone and desktop widths. Check wrapping, truncation, button width, type weight, and whether text repeats the image. If languages share a screen, check which leads. Allow independent line breaks. With strings alone, describe wording problems and possible layout risks separately. State which language, rule, or screen was unavailable when it limits a finding.

For resource files, check the project's formatter and callers before editing.

1. Preserve the base key, named arguments, interpolation syntax, markup, and link targets. Move placeholders with the grammar. Keep the outer key for inline choices.
2. Change only the plural categories the target locale and resource format require. In suffix formats, vary only the category suffix. Preserve exact counts such as `=0` and business branches such as membership roles, even when ordinary categories collapse.
3. Run the project checks and render every reachable branch with sample values. For cardinal file counts under standard locale rules, English uses `one` for 1 and `other` for 2. Both numbers use `other` in Taiwan Chinese. Check exact matches separately and verify the rendered links and arguments.

## 6. Return the requested artifact

- For writing, revision, or localization, give one usable version per requested language in reading order. If asked for alternatives, give each a distinct premise.
- For review alone, leave the source intact. Lead with factual or action errors that require correction. Separate readability suggestions and open questions. For each finding, identify the location or key, quote the line, explain the likely misunderstanding and its basis, and suggest a replacement. Keep clear lines.
- For review and revision, also deliver the complete revised copy. Summarize important changes outside the copy. Use the requested language for explanations or follow the conversation.
- After the draft, list each missing fact that affects a decision, even if the brief flags the gap. Write the draft itself using confirmed facts. If asked for final copy only, a patch, or a fixed JSON shape, that format takes priority. Return the artifact alone with known facts, no extra fields, notes, fences, or report.

## Compare these fictional cases

Use these examples to judge wording. Confirm capabilities afresh for each product.

**A. A baker can look up earlier recipes.** A bakery wants a curious, practical voice. The archive shows old recipes but offers no evidence of a restore action.

| Place | 台灣繁中 | English |
| --- | --- | --- |
| Heading | 上回那爐，奶油放了多少？ | How much butter went into that last batch? |
| Detail | 到配方紀錄查每次的用量。 | Check the quantities for each bake in your recipe history. |
| Link | 查看配方紀錄 | View recipe history |

**B. A sensor sometimes misses a reading.** Answer the concern about a single missed reading. End with the alert rule. A delivery time would need separate evidence.

- 每隔 8 分鐘讀取一次水位。連續 4 次讀不到水位，系統才會發簡訊。
- The gauge checks the water level every 8 minutes. We send a text only after 4 missed readings in a row.

**C. A print shop checks page margins.** Calling the first button "Set margins" suggests the layout changes too early. Only confirmation updates the document.

| Step | 台灣繁中 | English |
| --- | --- | --- |
| Preview | 預覽頁邊距 | Preview margins |
| Confirmation | 要將這組頁邊距套用到整份文件嗎？ | Use these margins throughout the document? |
| Action | 套用頁邊距 | Apply margins |
| Result | 已更新整份文件的頁邊距。 | Margins updated on all pages. |
