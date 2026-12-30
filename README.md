# GATE CSE/DA mistake log

A free website by **VisionGATE** where GATE CSE and GATE DA students record their mistakes, find out why they happen, and practise them again before the exam.

**Open the site:** https://aarushiaiyyariitb.github.io/Student-Error-Log-VisionGATE/

There is no account to create and nothing to install. Everything a student adds is saved in a folder on their own computer.

## What you need

- A Windows, Mac or Linux computer
- Google Chrome or Microsoft Edge

The site does not work on phones or tablets, or in Firefox or Safari, because they cannot save to a folder you choose.

## Getting started

1. Make a new, empty folder on your computer, such as `GATE mistakes` in Documents.
2. Open the site and click **Choose my folder**. Pick that folder and allow the browser to save in it.
3. Click **Add a mistake**, fill in the form and click **Submit**.

Next time, open the site and choose to open the same folder. The browser may ask you to click **Allow** again.

## Adding a mistake

| Field | Needed? | Notes |
|---|---|---|
| Question | Yes | One or more screenshots, text or a link. Any one is enough. |
| Subject and topic | Yes | The topic list changes with the subject. |
| Tag | Yes | CS, DA or both |
| Date of mistake | Yes | Already set to today |
| Type of mistake | Yes | See the list below |
| What went wrong in my thinking? | Yes | |
| What will I do next time? | Yes | |
| Correct answer | Optional | Text or a screenshot. It stays hidden during practice until you ask for it. |
| Source | Optional | For example, `AIMT 5` or `PYQ 2024` |

To add a screenshot, paste it with Ctrl+V (Cmd+V on a Mac), drop it on the page or choose a file. If you leave before submitting, your unfinished entry is kept.

### Types of mistake

- Concept not clear
- Forgot a formula or fact
- Wrong method or condition not checked
- Wrong step or missed a case
- Misread the question
- Calculation error
- Copying error
- Unit or rounding error
- Marked the wrong answer or guessed
- Time problem
- Miscellaneous, which you describe in your own words

## What else you can do

- **My mistakes:** open a subject, then a topic, to see its mistakes. You can also search them and star the important ones.
- **All mistakes:** see everything in one list. Filter it by subject, topic, tag, time period or type, and sort it by newest or oldest.
- **Practice:** solve old questions again with your notes hidden.
- **Statistics:** see which types of mistake you make most, overall or for one subject or topic. You can also compare time periods and see your mistakes month by month.
- **PDFs:** make a PDF of one subject, with a clickable list of topics at the start. You can also make a PDF of all your mistakes from one date.

### How practice works

A new mistake is ready to practise the next day. Each time you get it right, it comes back after a longer gap: 3, 7, 15 and then 30 days. If you get it wrong, it comes back the next day and the gaps start again.

## Where your work is saved

Your folder will look like this:

```text
GATE mistakes/
├── Algorithms.pdf                   PDFs you make
├── Mistakes 2026-12-30.pdf
└── website data (do not delete)/
    ├── mistakes.json                your mistakes
    ├── mistakes-previous.json       the copy from just before the last change
    ├── images/                      your screenshots
    ├── thumbs/                      small versions of your screenshots
    └── previous PDFs/               older copies of your PDFs
```

**Do not delete, rename or edit `website data (do not delete)`.** The site reads your mistakes from it.

### Highlighting your PDFs

You can highlight a PDF and add your own pages to it. When you make the same PDF again, the site keeps them. Save and close the PDF in your PDF reader first.

### Backups

Your mistakes exist only in your folder, so make a backup regularly. Open **Backup**, click **Make a backup** and keep the zip file somewhere else, such as Google Drive or a pen drive.

To move to another computer, open the site there, choose a new folder and restore the zip file. Restoring adds the mistakes that are missing. It does not change or delete the ones already there.

## Privacy

The site has no server, login or tracking code. Your mistakes, screenshots and PDFs are not sent to VisionGATE or anyone else.

## Questions

**My mistakes are not showing. Are they lost?**
You have probably opened a different folder. Click **Change folder** and pick the one that contains `website data (do not delete)`.

**Can I use it on two computers?**
Yes, but they do not update each other. Use a backup to move your mistakes across.

**Will an update to the site delete my mistakes?**
No. They are in your folder, not on the site.

**Can I open it without internet?**
Yes. Download `index.html` from this repository and open it in Chrome or Edge. Choose the same folder when it asks.

## Subjects

<details>
<summary><b>GATE CSE</b></summary>

- Algorithms
- Compiler Design
- Computer Networks
- Computer Organisation
- Databases
- Digital Logic
- Discrete Mathematics
- Engineering Mathematics
- Operating Systems
- Programming and Data Structures
- Theory of Computation

</details>

<details>
<summary><b>GATE DA</b></summary>

- Probability and Statistics
- Linear Algebra
- Calculus and Optimization
- Programming, Data Structures and Algorithms
- Database Management and Warehousing
- Machine Learning
- Artificial Intelligence

</details>

**Both papers:** General Aptitude

## For whoever looks after this repository

The whole site is one file, `index.html`. The logo, fonts and PDF tools are inside it, so there is nothing to build or install.

**To put it online with GitHub Pages**

1. Add `index.html` to the top level of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

**To update it,** replace `index.html` with the new version. Students get it when they refresh the page, and their saved mistakes stay in their folders.

## Credits

Made for VisionGATE students. PDFs are made with [pdf-lib](https://github.com/Hopding/pdf-lib) and [fontkit](https://github.com/Hopding/fontkit). The fonts are Barlow Semi Condensed and Liberation Serif.

The VisionGATE name and logo belong to VisionGATE.
