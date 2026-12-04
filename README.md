# PRISMA flow diagram editor

A no-code visual editor for PRISMA 2020 flow diagrams, for LaTeX users and everyone else.

**Open it:** https://dotstefano.github.io/Prisma-flow/

## Features

- PRISMA 2020 template for new reviews, with an optional "other methods" column
- Edit directly on the figure: boxes, arrows, phase blocks, colours, font, legend
- Counts written as `(n = 25)` update totals and subtractions
- Live check that reports where the diagram differs from the template
- Live TikZ code (snippet or full document in several paper sizes)
- Export to PDF (fonts embedded), SVG, PNG and PowerPoint
- Save and reopen projects as JSON

## Privacy

There is no server: your diagram is autosaved in your browser's local storage.
Export libraries are loaded from public CDNs, so exporting needs an internet connection.

## Limitations

- No templates for updated reviews
- The check covers the flow diagram only, not the PRISMA 2020 checklist, and cannot tell whether your counts are correct
- The PDF fonts cover Latin and Greek text and common symbols; other scripts are not included

## Credits

The flow diagram follows the PRISMA 2020 template, distributed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and adapted here:

> Page MJ, McKenzie JE, Bossuyt PM, Boutron I, Hoffmann TC, Mulrow CD, et al.
> The PRISMA 2020 statement: an updated guideline for reporting systematic reviews.
> BMJ 2021;372:n71. doi: [10.1136/bmj.n71](https://doi.org/10.1136/bmj.n71)

This is an independent tool. It is not affiliated with or endorsed by the PRISMA group.

Exports use [jsPDF](https://github.com/parallax/jsPDF),
[svg2pdf.js](https://github.com/yWorks/svg2pdf.js) and
[PptxGenJS](https://github.com/gitbrent/PptxGenJS).

PDF exports embed subsets of the Liberation fonts 2.x, renamed "PF" as required by their
[SIL Open Font License](fonts/LICENSE.txt).

## License

Code: MIT (see [LICENSE](LICENSE)). The fonts in `fonts/` keep the SIL OFL 1.1. The PRISMA template keeps its CC BY 4.0 license.
