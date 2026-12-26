# Unslop AI

A Claude skill with ten rules that keep AI-built interfaces from looking AI-generated.

[עברית](#עברית)

## The idea

Every element on a screen must serve a user decision or action. If it does not, it goes. Most of the fixes are deletions.

| # | Rule |
|---|---|
| 1 | No decorative colored side borders |
| 2 | Delete extra text |
| 3 | Never open a modal from a modal |
| 4 | Write plain copy |
| 5 | Critique it, then delete more |
| 6 | Badges are for exceptions |
| 7 | No layout shift |
| 8 | Make the full row clickable |
| 9 | Study real apps |
| 10 | Use one skeleton |

Deleting alone can leave a bland screen, so the skill also protects one detail that makes the product recognizable, checks the result on phone and desktop, and refines a chosen version one change at a time.

The skill also says when each rule does not apply, and what must never be deleted: errors, warnings, prices, legal text, labels and accessibility.

## Install

**Claude Code, for all your projects:**

```bash
git clone https://github.com/yosishe/unslop-ai.git
mkdir -p ~/.claude/skills
cp -r unslop-ai/skills/unslop-ui ~/.claude/skills/
```

**Another agent:** add [`SKILL.md`](skills/unslop-ui/SKILL.md) to its instructions or project files.

## Use

Ask Claude to build or fix a screen, or ask for a review:

> Review this page with unslop-ui. List the violations and do not change anything yet.

> Refine this version with unslop-ui. Keep the date and the font. Fix only the link between time and price.

> Show me three layout options for this screen with unslop-ui, then wait for my choice.

## What is here

- [`skills/unslop-ui/SKILL.md`](skills/unslop-ui/SKILL.md): the skill, in English
- [`docs/unslop-ui.he.md`](docs/unslop-ui.he.md): the full guide in Hebrew, with before and after code for every rule

## Credit and limits

The ten rules and their examples come from the video [How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589) by [@gkurttech](https://x.com/gkurttech). In the replies, [@gwevans6](https://x.com/gwevans6) says they overlap with tips he posted two days earlier. The explanations, code, exceptions and search commands were written with Claude.

The parts on protecting, checking, refining and comparing were distilled from an earlier skill of mine, which drew on [Taste](https://github.com/Leonxlnx/taste-skill) and [Cook](https://github.com/Leonxlnx/cook) by Leonxlnx, among others.

These are a designer's rules of thumb, not research findings. The skill has not been measured against a baseline yet.

---

<div dir="rtl">

## עברית

‏Skill ל־Claude עם עשרה כללים שמונעים מממשק שנבנה עם AI להיראות כאילו AI ייצר אותו.

**העיקרון:** כל אלמנט על המסך צריך לשרת החלטה או פעולה של המשתמש. אם הוא לא משרת, מוחקים אותו. במקביל שומרים על פרט אחד שמזהה את המוצר, בודקים בנייד ובמחשב, ומדייקים שינוי אחד בכל פעם.

**התקנה:** הפקודות נמצאות למעלה, תחת Install. לסוכן אחר, מוסיפים את הקובץ `SKILL.md` להוראות שלו.

**המדריך המלא בעברית:** [`docs/unslop-ui.he.md`](docs/unslop-ui.he.md), עם קוד לפני ואחרי לכל כלל.

**מקור:** הכללים והדוגמאות מהסרטון של ‎@gkurttech, בקישור למעלה. ההסברים, הקוד והחריגים נכתבו עם Claude. אלה כללי אצבע של מעצב, לא ממצאי מחקר, והיעילות של ה־Skill עוד לא נמדדה.

</div>
