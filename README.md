<p align="center"><a href="https://caietop.pages.dev/"><img src="assets/logo.svg" alt="CAIETop logo" width="84"></a></p>

<h1 align="center">CAIETop</h1>

<p align="center">Paste a Cambridge exam question and find the past paper it came from, with its question number and mark scheme answer.</p>

<p align="center">
  <a href="https://caietop.pages.dev/"><img alt="Open the live website" src="https://img.shields.io/badge/Open%20the%20website-caietop.pages.dev-0a5fe6?style=for-the-badge"></a>
  <a href="https://github.com/SujailXD"><img alt="Made by SujailXD" src="https://img.shields.io/badge/Made%20by-SujailXD-111814?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

## Demo

<p align="center"><img src="media/full-demo.gif" alt="Pasting a question, seeing the answer highlighted in the mark scheme, then opening the paper and mark scheme side by side" width="820"></p>

<p align="center"><b><a href="media/full-demo.mp4">Watch the video</a></b> | <b><a href="https://caietop.pages.dev/">Try the public website</a></b></p>

This is the full version, shown with a sample paper I wrote for the demo, so no real exam pages appear here.

## What it does

Teachers and worksheets often use past paper questions without saying where they came from. Paste one into CAIETop and it:

- finds the exam session, paper, question number and page
- highlights the part you pasted
- shows the mark scheme answer for that part, with the marks
- opens the question paper and mark scheme side by side, at the right pages
- lists the other papers if the same question was used more than once
- has a light and a dark mode
- still works if you make a typing mistake or only remember roughly what the question said

## Examples

I typed these in my own words instead of copying the question, then checked the results against the real papers.

| Subject | What I typed | What it found | Mark scheme |
|---|---|---|---|
| Biology 9700 | how water moves up the xylem by cohesion and tension | Feb/March 2022, Paper 22, question 1(c), page 5 | page 6 |
| Chemistry 0620 | why aluminium is extracted by electrolysis | May/June 2024, Paper 31, question 3, page 6 | page 6 |
| Computer Science 9618 | benefits of using a relational database instead of a flat file | Oct/Nov 2024, Paper 12, question 6(a), page 8 | page 7 |
| Chemistry 9701 | trend in thermal stability of group 2 carbonates | Oct/Nov 2025, Papers 41 and 43, question 1(a)(ii), page 3 | page 7 |

These are from the full version. The public website may put a different paper first when several are close.

Pasting two or three lines of the real question works best. Very short or general searches can match the wrong paper.

## How accurate it is

I copied 740 pieces of text from the papers with a different PDF reader and searched for each one. The full version found the right paper for 719 of them (97%). Most of the misses I looked at were formula pages or instructions that are printed the same in many papers.

## Two versions

| | Full version | Public website |
|---|---|---|
| Finds the paper, question and page | Yes | Yes |
| Shows the question and answer | Yes | No |
| Opens the paper and mark scheme | Yes | No |
| Where it runs | On my computer | [caietop.pages.dev](https://caietop.pages.dev/) |

The papers and mark schemes belong to Cambridge, so the full version stays on my computer.

## How it works

1. A Python script reads the text of each PDF, page by page, and works out where every question part starts. Papers with unreadable text are read from pictures of their pages.
2. It reads the mark schemes too, and matches each answer to its question.
3. When you search, rare words narrow it down to a few pages. The site then looks for the longest run of your words in the same order.
4. The search runs in your browser with plain JavaScript, so your question is never sent to a server.

## Subjects

CAIETop searches 1,902 question papers.

| Level | Subjects |
|---|---|
| A Level | Computer Science 9618, Physics 9702, Chemistry 9701, Biology 9700, Mathematics 9709, Further Mathematics 9231 |
| O Level | Computer Science 2210, Physics 5054, Chemistry 5070, Biology 5090, Mathematics D 4024, Additional Mathematics 4037 |
| IGCSE | Mathematics 0580, Physics 0625, Chemistry 0620 |

## Screenshots

The full version, with the sample paper:

| Question and answer | Paper and mark scheme side by side |
|---|---|
| <img src="media/full-result.png" alt="The question with the pasted part highlighted, and its mark scheme answer below"> | <img src="media/full-reader.png" alt="Question paper on the left and mark scheme on the right"> |

The public website:

| Home | Result |
|---|---|
| <img src="media/home.png" alt="CAIETop home page"> | <img src="media/result.png" alt="A search result with the paper, question number and pages"> |

| Dark mode | On a phone |
|---|---|
| <img src="media/dark.png" alt="CAIETop in dark mode"> | <img src="media/phone.png" alt="CAIETop on a phone"> |

## Good to know

- The public website is free, with no account and no ads.
- A computer found the page and question numbers, so a few may be wrong. Check the paper before you rely on one. If one is wrong, please [report it](https://github.com/SujailXD/caietop/issues/new?template=wrong-match.yml).
- CAIETop is an independent project. It is not connected to Cambridge or approved by them. The papers and mark schemes belong to Cambridge University Press & Assessment, and none of them are in this repository.
- This repository shows the project. The source code isn't included.

## More projects by SujailXD

- [MuseBot](https://github.com/nebucoders/MuseBot), a robot museum guide
- [Fire Fighting Robot](https://github.com/SujailXD/fire-fighting-robot)
- [Flood-Lift House](https://github.com/SujailXD/flood-lift-house)

## Author

Made by **[SujailXD](https://github.com/SujailXD)** (Sujail Bin Abdullah).

- Email: [sujail.info@gmail.com](mailto:sujail.info@gmail.com)
- Instagram: [@sujail_abdullah](https://www.instagram.com/sujail_abdullah/)
- GitHub: [@SujailXD](https://github.com/SujailXD)

<a href="https://github.com/SujailXD"><img src="assets/nebucoders-logo.png" alt="NebuCoders" height="28"></a>
