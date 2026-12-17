# Udiply · What should a résumé assistant ask first?

I started thinking about Udiply after watching peers struggle to describe work they had already done. A vague bullet often hides a missing fact. Could a writing tool ask for that fact before suggesting a rewrite?

[View the original demo link](https://www.youtube.com/watch?v=frETXjd1WAk) · [Read the landing page](index.html)

![Udiply hero and product mockup](docs/previews/udiply.png)

## A revision built from the writer's answers

> **Draft** · Helped organize workshops.

| Question | Fictional answer |
|---|---|
| What were you responsible for? | I coordinated the sessions. |
| How did you know who attended? | I used sign-in sheets at three workshops. |
| What could you verify afterward? | Attendance totaled 60 visits, including repeat visitors. |

> **Revision** · Coordinated three workshops and tracked 60 visits using sign-in sheets.

Calling those visits “60 students” would overstate the evidence. This hand-written example illustrates the STAR-style feedback I wanted the product to support. The page presents a concept and embedded video. Résumé scoring, screening performance and hiring outcomes were never established by the page.

<details>
<summary>Preview the static site and see credits</summary>

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` and scroll from the feature cards to the demo. The static page rendered in Chromium with outside requests blocked. Playback depends on an external host and was not verified.

The compiled [styles](css) and [scripts](js) work independently of the historical [Gulp pipeline](gulpfile.js). The [HTML metadata](index.html#L9) credits Sameer Mehta. [The package manifest](package.json) identifies Start Bootstrap's New Age template and its MIT license.

</details>
