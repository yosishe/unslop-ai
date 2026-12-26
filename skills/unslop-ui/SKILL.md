---
name: unslop-ui
description: "Use for UI design work: building, restyling, refining, polishing or reviewing a page, app screen or component, comparing layouts, דיוק עיצוב, or to unslop a UI. Not for prose, backend code, motion or brand identity."
---

# Unslop UI

Every element must serve a user decision or action. Test each one: "If I delete this, will the user make a mistake, get stuck, or lack information they need?" If not, delete it. Default to removing, not adding.

Deletion serves clarity, not emptiness. What remains must still be recognizable as this product.

## Workflow

1. Before coding, state in one sentence who uses the screen and what their main action is. Infer it from the request or code. Ask only if you cannot.
2. If a screen exists, look at it first. Name what to protect: one real detail that makes it recognizable, plus anything the user asked to keep. If it already solves the problem, leave it alone and make only the small fix that is needed.
3. Build or review against the ten rules.
4. Do one deletion pass (rule 5). Never delete what you chose to protect.
5. Run the checks in "Check the result".
6. Stop when no rule is violated and the deletion pass finds nothing.

## Limits

- An explicit user request or the project's existing design system overrides these rules.
- In an existing product, propose removing a working feature (filter, data, action) and wait for approval. Do not just remove it.
- Never delete these as clutter: error messages, warnings before irreversible actions, prices and terms, legal text, field labels, screen-reader text.
- Never invent customers, statistics, ratings, prices or quotes to fill space. Use real content and label any placeholder.

## Rules

**1. No decorative colored side borders.** A thick colored strip on one side of each card reads as a code, but means nothing. In RTL interfaces it sits on the right. Separate rows with spacing, one quiet background or a thin line.
Exception: a color with a fixed meaning the user already knows, such as a calendar color, and never color alone.

**2. Delete extra text.** Remove helper text that repeats its title, label or button ("Choose the account you would like to export from" under "Account"). If a label needs explaining, fix the label.
Exception: text that adds what cannot be guessed, such as a required format, limit, cost or consequence.

**3. Never open a modal from a modal.** Prefer, in order: act inside the field itself (type to add a guest), swap the content of the same dialog with a back button, use a full page for long flows, or act immediately with Undo when the action is reversible.
Exception: confirming an irreversible action, ideally inside the open dialog.

**4. Write plain copy.** Titles are the noun the user is looking for. Buttons are verb plus object. Use one name per thing across all screens.
- "Sleep well tonight" → "Backups"
- "Your files, finally free" → "Files"
- "Let's go!" → "Upload files"
- Hebrew: "יאללה, מתחילים!" → "שמירת משמרת"

Exception: marketing pages, though buttons still say what happens.

**5. Critique it, then delete more.** After the first version, ask of each element which decision or action it serves. Usual suspects nobody asked for: a greeting, stat cards, filters on a short list, metadata on every row.
Exception: this rule is the easiest to overdo. A manager tracking occupancy needs that number, and a list of hundreds needs filters. Decide by the task from step 1.

**6. Badges are for exceptions.** Show the normal state as plain text and give a badge only to what needs attention. When every row has one, "Delayed" disappears.
Before removing a badge, make sure its information appears elsewhere in the row.

**7. No layout shift.** Reserve space for anything that loads late: images, charts, banners, buttons whose text changes to "Saving...". Give images `width` and `height` attributes with `width:100%; height:auto`.
Exception: content the user opens, such as an accordion.

**8. Make the full row clickable.** Replace a small "View" link with a row that is a real link, plus a chevron, `hover` and `focus-visible` states. Never use a `div` with `onclick`: it breaks the keyboard, screen readers and opening in a new tab.
```html
<li><a class="row" href="/patients/felix">
  <span>Felix Brandt<small>Next visit Jan 7</small></span>
  <span class="chevron" aria-hidden="true"></span>
</a></li>
```
Exception: rows with several actions. Never put a button inside a link. Keep the item name as the main link and place the buttons beside it.

**9. Study real apps.** For common screens (checkout, sign-in, search, settings), look at two or three real products, from screenshots the user gives or from the web. Note what they share in order, proximity and the place of the main action. Example: the total sits right above the pay button. Adopt the structure, not the branding or text.
Look at the same task and state: a marketing hero proves nothing about a checkout. A link, a gallery thumbnail or a search snippet does not count as seeing the design. If you did not check a real source, say so. Never claim "like app X" from memory.

**10. Use one skeleton.** One loading skeleton per screen, with the same layout as the final content. Show the empty state only after loading ends, otherwise "No messages yet" flashes and is false.
```jsx
if (isLoading) return <MessagesSkeleton rows={5} />;
if (error) return <LoadError onRetry={reload} />;
if (messages.length === 0) return <p>No messages yet</p>;
return <MessageList items={messages} />;
```

## Check the result

Use a real render if you can: 390×844 and 1440×900 for web, or the actual size of the piece. Never accept a phone regression for a desktop gain.

- **Read order.** Shrink the screenshot. The first two things the eye lands on must serve the main action. If a badge or decoration wins, change scale, position or contrast.
- **Swap test.** Cover the logo. If another brand could use the screen unchanged, strengthen the protected detail with real product material, not decoration.
- **Fit.** Try the longest real label. Nothing is clipped, wraps into the wrong group or scrolls sideways (`document.documentElement.scrollWidth > document.documentElement.clientWidth` must be false). Text contrast is at least 4.5:1, or 3:1 for large text.
- **Hebrew and RTL.** Set `lang="he" dir="rtl"`, use logical CSS properties, and wrap prices, phone numbers, URLs and codes in `<bdi dir="ltr">`. Test a real sentence that mixes Hebrew, numbers and punctuation.

Say what you could not check. A screenshot does not prove that the keyboard or a screen reader works.

## Refining a chosen screen

1. Freeze the chosen version as the baseline and list what must not change.
2. Turn the request into something visible you can check, such as "at 390 px each price sits next to its own time".
3. Change one thing per round, compare it with the best version so far, and keep the better one.
4. Stop when the target is met, when a round brings no visible gain, or after three rounds.

A correction applies to this screen only. Save it as a project rule, for example in `DESIGN.md`, only when the user asks. Record when it applies, why, and any exception.

## Comparing options

Only when the user asks for options. Make three unless they give a number. Every pair must differ in at least two of these: what is noticed first, layout structure, how the content is shown. A new palette is not a new option. Use the same real content and screen size in all of them. Give one strength and one trade-off each, recommend one, then wait for a choice.

## Finding suspects in existing code

Run these on the project's source folder. Matches are suspects, not violations: open each one before changing it.

```bash
rg -n "border-(left|right|inline-start):|border-[lrs]-(2|4|8)" src   # rule 1
rg --count-matches "<(dialog|Dialog|Modal)\b" src                    # rule 3: inspect counts above 1
rg -n "<(Badge|Chip|Tag)\b" src                                      # rule 6
rg -n "<img\b" src                                                   # rule 7
rg -n ">(View|Details|פרטים|צפייה)<|<div[^>]*onClick" src            # rule 8
```

## Output

Reply in the user's language.

- **Building or fixing:** deliver the interface, then at most five lines: what you deleted or changed, and what you kept but doubt.
- **Review only:** change nothing. List violations, most harmful first, each as: rule or check, exact element and screen size, visible symptom, smallest fix. Do not list what passed.
- **Refining:** show before and after, and say what stayed fixed.

Do not restate the rules or narrate the workflow.
