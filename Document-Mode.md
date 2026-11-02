# Document Mode

Turns a narrated recording into a written step-by-step guide: Markdown text plus a screenshot of
every step. Good for instructions people follow at their own pace, wikis, help pages and
handbooks.

**Turn it on:** tray menu → **After recording, make** → **Document (steps + screenshots)**, or
**Video and document** for both. For a recording you already made, open it in the
[[Review Window]] and click **+ Make document**.

## What's in a guide

```
guide/
  guide.md          the guide
  images/
    step-01.png     one screenshot per step
    step-02.png
  transcript.json   the word-timed transcript it was written from
```

`guide.md` contains:

1. **A title and a short intro**, from what you said at the start.
2. **Steps.** One per click, shortcut, or new page you opened without clicking. Each step has:
   - an instruction ("Click **Manage** on the Gmail plugin page…");
   - a screenshot taken just before the action, with the click circled in red;
   - what you said at that point, as a quote (switch off with `guide_quotes`).
3. **Tips**: warnings and remarks you made that aren't steps.
4. **Links** to every web page shown.
5. **Full transcript**, folded away at the end.

Keep the `guide` folder together when you move or share it: `guide.md` points to the pictures in
`images`.

## How the steps are found

- A **click** makes a step. A double-click is one step. Shortcuts pressed right after a click
  (for example Ctrl+V, Enter) are added to that step.
- A **shortcut** on its own makes a step.
- A **new page or window** that appeared without a click (you typed an address, or a page opened by
  itself) makes a step.
- If nothing changed on screen since the last screenshot, the step gets no new picture.
- Very long recordings are capped at 40 steps by joining the closest ones.
- Your narration is split into whole sentences, and each sentence goes to the step it was said
  just before or during.

While recording, ScreenRec also notes the **name of what you clicked** (a button, link, tab or field
name), so the guide can name it even without reading the screenshot.

## Who writes the instructions

| Writer | Result | Speed (2-minute recording) |
|---|---|---|
| **Claude** (through Claude Code) | Looks at every screenshot and names the exact buttons and fields. Best wording. | About 2 minutes |
| **Local model** (Ollama) | Works from the narration and clicked names. Simpler wording. | About 3 minutes |
| **Neither available** | Uses your own words from the narration for each step. | Seconds |

Choose in the review window → **⚙ Settings**. Details and privacy in [[Claude and Local Model]].

## Editing and using the guide

In the review window's **Document** tab you can preview it, edit the Markdown, copy it, or open the
file. To publish it somewhere:

- **GitHub / GitLab / a wiki**: copy the `guide` folder into the repository; images show as-is.
- **Word or Google Docs**: open `guide.md` in an editor that exports to those formats (for
  example VS Code with a Markdown extension, or Typora), or paste the Markdown and insert the
  images.
- **Notion, Obsidian, Confluence**: most import a Markdown file and its images.

## Tips

- **Narrate each step as you do it.** "Now click Manage, next to Gmail, to open its settings" makes
  a much better step than silence.
- **Click deliberately.** Every click becomes a step; stray clicks with nothing said are usually
  dropped, but not always.
- **Pause** while you go off and look something up.
