# ATS-Friendly CV

Build your own CV generator with a coding agent in a private clone of this repository.

- **One source, many CVs.** A small target file per job offer picks the language, the headline, the sections, the skills and the descriptions to show.
- **Built for ATS parsers.** Real selectable text in reading order, standard section titles, tagged PDF, numeric dates, explicit separators between fields. The agent checks the layout and fonts against [ATS Rules](docs/ats.md).
- **Multilingual.** Keep several languages in the same CV. English and French labels ship with the project.
- **Your design.** The agent creates the PDF stylesheet around your preferences. No PDF design or fonts are bundled.
- **LinkedIn helper.** A page with one copyable field per LinkedIn input.

## Installation

```sh
mkdir .plans
npx -y alignfirst workspace setup
npm install
npx playwright install chromium
```

## Getting Started

Create a private copy of this repository before adding personal CV data. Clone that copy: cloning the public source sets the public repository as `origin`. Before pushing personal data, verify that the destination is private and belongs to you.

Give your coding agent your existing CV and ask:

```markdown
My old CV: `/path/to/my/cv.docx`

Create a first draft of my new CV. Keep the original texts by default. Ask me about the design, build my stylesheet, then generate and check the PDF.
```

## Generate a CV

Ask your agent:

> Create a CV tailored to this job offer: …

## License

[CC0 1.0](LICENSE): public domain. Use, modify and share without conditions.
