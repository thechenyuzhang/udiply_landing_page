# Udiply · Writing stronger résumé bullets

This landing page presents a résumé assistant that helps job seekers describe their actions and results. Its sections move from an introductory pitch to feature descriptions and a demo.

![Udiply hero and product mockup](docs/previews/udiply.png)

The idea came from watching peers struggle to describe their work in a résumé. A small improvement in phrasing can help a reader see what someone actually did, especially when the initial draft only lists responsibilities.

## What a stronger bullet looks like

> **First draft** · Helped organize workshops.
>
> **Revision** · Coordinated three workshops for 60 students and collected feedback after each session.

This fictional example shows the intended change. The revision names an action, its scope and a follow-up. The figures are invented for this example. A real rewrite should only use details the applicant can verify.

A good review question for the page is whether a visitor can infer what information to bring to the demo. The applicant supplies the facts. A writing assistant can help put them in a useful order.

## Implementation

Read [the page](index.html) alongside [the styles](css) and [client scripts](js). The compiled assets can be inspected without running the historical [Gulp pipeline](gulpfile.js).

Serve the root locally, scroll to the demo section and inspect the feature cards. Embedded content may depend on external hosts. Use fictional résumé content if exploring any connected service.

## Run locally

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Verification and limits

The local page rendered in Chromium with outside requests blocked. The evidence covers the marketing interface. No résumé scoring model or job-search outcome was evaluated.
