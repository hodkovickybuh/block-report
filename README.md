# block-report

A Claude skill that turns data into a one-page report, published as an artifact. In English and Czech, most important information first, every section a fixed block that answers one question.

- **Reading order:** the answer and key numbers in a sticky sidebar, then the result as one sum, period by period, where the money goes, the verdict, supporting charts, every entity in a table, the few that decide the result, and the method and checks folded at the end.
- **Two languages:** an EN / CZ switch on every report. Numbers and dates follow the language. A link ending in `#cs` opens in Czech.
- **No setup:** `kit.html` is one ready page with every block. Claude fills in the data and the page, then publishes it. No install, no build.

## Install

```bash
git clone https://github.com/hodkovickybuh/block-report ~/.claude/skills/block-report
```

Claude Code picks it up as the `block-report` skill. On claude.ai, upload the folder as a skill.

## Use

Ask Claude for a report, an analysis, a P&L or a dashboard and give it the data. You get back a link.

Open `kit.html` in a browser to see the example (invented café data).
