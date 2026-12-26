---
name: unslop-ui
description: Use when building, restyling or reviewing a user interface (page, app screen, component), or when asked to unslop it or make it look less AI-generated. Not for prose, backend code or brand design.
---

# Unslop UI

Every element must serve a user decision or action. Test each one: "If I delete this, will the user make a mistake, get stuck, or lack information they need?" If not, delete it. Default to removing, not adding.

## Workflow

1. Before coding, state in one sentence who uses the screen and what their main action is. Infer it from the request or code. Ask only if you cannot.
2. Build or review against the ten rules.
3. Do one deletion pass (rule 5).
4. Check the result against the rules. If a browser is available, check a screenshot, not only the code.
5. Stop when no rule is violated and the deletion pass finds nothing.

## Limits

- An explicit user request or the project's existing design system overrides these rules.
- In an existing product, propose removing a working feature (filter, data, action) and wait for approval. Do not just remove it.
- Never delete these as clutter: error messages, warnings before irreversible actions, prices and terms, legal text, field labels, screen-reader text.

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
If you did not check a real source, say so. Never claim "like app X" from memory.

**10. Use one skeleton.** One loading skeleton per screen, with the same layout as the final content. Show the empty state only after loading ends, otherwise "No messages yet" flashes and is false.
```jsx
if (isLoading) return <MessagesSkeleton rows={5} />;
if (error) return <LoadError onRetry={reload} />;
if (messages.length === 0) return <p>No messages yet</p>;
return <MessageList items={messages} />;
```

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
- **Review only:** change nothing. List violations, most harmful first, each as: rule number, location, problem, fix. Do not list rules that passed.

Do not restate the rules or narrate the workflow.
