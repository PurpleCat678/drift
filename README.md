# Drift

**Status: In progress**

Drift is an AI design system auditor. It checks product screens against a design system and shows where the UI has drifted: off-palette colors, sizes and spacing between steps of the scale, custom corners and borders, and one-off components. Each finding comes with the value found, the closest token, a plain reason and a confidence score, so a designer can fix it, dismiss it or allow it as an exception.

## Why

Products drift away from their design system one small decision at a time. Nobody has time to audit every screen by hand, and an automated checker is only useful if people can see why it flagged something and can push back when it's wrong. Drift is an exploration of that problem: explainable AI findings, honest confidence, and fast human decisions.

## What works today

- **Sample audit:** three sample screens of a fictional app (Harbor) checked against a sample system (Harbor UI), with numbered markers on the screen.
- **Decisions with undo:** apply a fix and watch the preview update, dismiss an issue, or always allow it as an exception. Bulk-apply high-confidence fixes.
- **Change log:** every decision keeps its time, the found and expected values, a reason, and a code diff that can be copied for engineering.
- **New audit:** upload a design tokens file (JSON from Figma variables, Tokens Studio or Style Dictionary) and screenshots of your own screens.
- **Live analysis:** when the page runs inside Claude, each screenshot is sent with your tokens to Claude, which returns issues with positions, reasons and confidence scores.

## In progress

- Reading Figma frames and libraries directly through the Figma API, for exact values instead of estimates from screenshots
- A standalone hosted version with its own analysis backend
- Saving audits and exceptions between sessions
- Component-level checks against a component inventory

## Run it

Open `index.html` in a browser. The sample audit works anywhere. Live analysis of your own screenshots runs when the page is opened as a Claude artifact.

## Design notes

- **Confidence is visible on every finding.** Screenshot values are estimates, so low-confidence items say so and ask for a human check.
- **Every action is reversible.** Fix, dismiss, allow and bulk actions all have undo, and any decision can be reopened.
- **Exceptions teach the tool.** "Always allow" records an intentional deviation so it isn't flagged again.

Built with plain HTML, CSS and JavaScript. Sample screens, brand and data are fictional.
