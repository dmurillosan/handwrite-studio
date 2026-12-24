# Handwrite Studio

Handwrite Studio is designed to save teachers time while maximizing student learning. Creating detailed, handwritten solutions for every lesson can take hours, limiting the time teachers have to focus on instruction and individualized student support.

![Start page with the four steps, the drop zone and recent worksheets](screenshots/01-start.png)
*The start page: the four steps on the left, the pipeline from blank PDF to handwritten answer key, a drop zone for the worksheet and every worksheet made so far.*

## Overview

The application streamlines the creation of instructional materials by producing step-by-step worked solutions that highlight key concepts, mathematical rules, reasoning, and final answers. These resources help students independently revisit concepts, identify mistakes, and get back on track when they struggle during a lesson.

Handwrite Studio combines the precision of automated document processing with the reasoning capabilities of a large language model (LLM). The program identifies questions, analyzes page layouts, and renders solutions in the teacher's handwriting, while the LLM develops mathematical explanations. Responses are validated question by question before rendering, allowing teachers to review and correct the content before sharing it with students.

The studio provides a four-step web interface: Worksheet, Send to the LLM, Paste the Reply, and Answer Key. Each step includes its corresponding terminal command, allowing teachers to automate repetitive workflows. An additional document-filling feature simplifies routine administrative tasks using the teacher's own handwriting.

The goal is not to replace teachers or the learning process, but to reduce the burden of preparing instructional materials, provide students with more accessible academic support, and give teachers more time to teach.

> [!NOTE]
> The quality of the handwriting in the output depends on the user. The program draws from the characters each person writes for their own handwriting profile, so neat, complete samples give neater results.

This repository holds the documentation, pictures and sample files. The source code is not included.

## Architecture

```mermaid
flowchart LR
  pdf["Blank worksheet PDF"] --> inspect["Inspect<br/>map blocks (text + OCR),<br/>draft skeleton"]
  inspect --> packet["Packet<br/>page images, layout.md, skeleton.md"]
  packet -->|"copy into an LLM chat"| llm["LLM (ordinary chat)"]
  llm -->|"paste the reply"| validate["Validate<br/>format, LaTeX, per question"]
  validate --> draw["Draw<br/>handwriting profile,<br/>one page set per question"]
  draw --> key["Answer key PDF"]
```

*The web interface drives the same `handwrite` command-line tool at each step. The studio only prepares the packet and validates the reply; the original PDF is never modified.*

## Walkthrough

### Start: drop in a blank worksheet

*Pictured at the top of this page.*

The original PDF is never changed; the program works on a copy kept in its own worksheet folder. Each recent worksheet card shows four dots for the four steps it has completed.

### Step 1: the worksheet is inspected

![Worksheet inspected: pages, questions spotted and blocks mapped](screenshots/02-step1-worksheet-inspected.png)
*After `handwrite inspect`, Lesson 54 has 7 pages, 5 draft questions and 114 labelled blocks. Every question, line, expression, graph and table is a block with an ID.*

![One worksheet page with every block outlined and labelled](screenshots/03-step1-labelled-blocks.png)
*Clicking a page opens it with each block outlined and numbered (B1, B2, ...). The LLM later refers to blocks by ID instead of guessing coordinates, so crops of the original question come out exact.*

### Step 2: build the packet for the LLM

![Send to the LLM page with detail and content settings and the four-part packet](screenshots/04-step2-llm-packet.png)
*Step 2 builds the packet: the level of detail (standard, detailed, in-depth, or per question), what the LLM should add (AP scoring, choral reads, "Why this works", common mistakes), and the four things to send: instructions, the labelled page images, the layout map and a skeleton.*

The packet is copied into any capable chat LLM with one button; the LLM does all the math and decides which questions need graphs, tables or a crop of a shared stem.

### Step 3: paste the reply, every question is checked

![Paste the reply: the solution file on the left, per-question checks on the right](screenshots/07-step3-reply-checked.png)
*The LLM's reply is pasted in and validated: format, LaTeX, crop boxes and graphs for every question. Here all 9 questions pass; an author note on one question is shown as a warning with its line number.*

![Crop checker showing each question's crop with highlights](screenshots/08-step3-crop-checker.png)
*"Check crops and highlights" shows each question exactly as it will appear at the top of its pages, with the blocks it uses. Any crop can be edited by picking blocks by hand.*

### Step 4: build the handwritten answer key

![Answer key step with output options and all 36 page thumbnails](screenshots/09-step4-answer-key-built.png)
*Step 4 sets the output (full key or quick preview), the handwriting profile, a handwriting "draw" seed to vary the letters, the file name, optional Xournal++ files, callout markers and which questions to redraw. The result here is a 36-page answer key with a per-question summary.*

![Page 1 of the answer key opened in the page viewer](screenshots/10-answer-key-page-viewer.png)
*Each page can be opened full size. The question is cropped from the original worksheet, followed by "Understand the problem", numbered steps, formula boxes and callouts, all in handwriting.*

### Handwriting profiles

![Handwriting page with my profile and the built-in original profile](screenshots/11-handwriting-profiles.png)
*Every handwriting is a profile. Mine has 285 of 287 characters written by hand; anything missing falls back to the program's print handwriting. Characters are written in Xournal++. (Server address replaced.)*

![Trained math symbols and letter pairs, several samples each](screenshots/12-handwriting-characters.png)
*Math symbols, letter pairs and common words, each written several times (the "6×" badges) so the same character does not look identical every time it appears.*

![Sample sentences written in my handwriting](screenshots/13-handwriting-sample.png)
*Text rendered by the program in my handwriting: a pangram, a heading, a math instruction and the digits.*

### Fill a document

![Fill a document start page](screenshots/14-fill-a-document.png)
*The second flow fills in forms. The program finds every blank line and box, an LLM plans what goes where, and the program writes it on the pages in handwriting (document names replaced).*

## Outputs

The finished product is a PDF answer key saved on the server and downloadable from step 4 (optionally with all files as a zip). The full Lesson 54 key is in [reports/lesson-54-answer-key.pdf](reports/lesson-54-answer-key.pdf) (36 pages); a few pages rendered by the app:

![Answer key page 1: question HW1 with the first step](reports/lesson-54-answer-key-p01.png)
*Page 1: the question cropped from the worksheet, the problem restated, and step 1 with a formula box.*

![Answer key page 9: question HW3 with the original graph grid](reports/lesson-54-answer-key-p09.png)
*Page 9: a sketching question. The crop includes the empty graph grid from the worksheet, and the first step is written underneath.*

![Answer key page 11: the drawn graph](reports/lesson-54-answer-key-p11.png)
*Page 11: the program draws the graph the LLM specified, with labelled points, then the explanation and the final answer.*

Colours carry meaning on every page: black for the math, blue for explanations, purple for formula boxes, green for choral reads (rules the class says out loud together), orange for common mistakes, and red for the final answer and notes.

## How it works

- **Inspect:** `handwrite inspect` reads the blank PDF, maps every text line, expression, graph and table to a numbered block (using the PDF's own text and OCR, and flagging blocks where the two disagree), and drafts a skeleton with the questions it spotted.
- **Solve:** the LLM is used through an ordinary chat; the studio only prepares the packet (instructions, labelled page images, `layout.md`, `skeleton.md`) and takes back one solution file in a fixed Markdown format with LaTeX math.
- **Validate:** `handwrite validate` checks the reply against the worksheet before drawing: format, LaTeX, crop block IDs and graph definitions, per question.
- **Draw:** the program renders each question on its own pages with a crop of the original question, highlights and underlines, numbered steps, callouts and graphs, written with the selected handwriting profile. Questions can be redrawn individually after a fix; the rest are reused.
- **Files:** worksheets live in one folder each on the server; answer keys are saved to a downloads folder. The original PDF is never modified.
- **Hosting:** runs on a separate machine outside the Proxmox cluster, reached privately over Tailscale. The web interface drives the same `handwrite` command-line tool shown in each step's terminal line.

## Tech stack

- Python 3 (`handwrite` command-line tool and a standard-library HTTP server for the studio)
- PDF text extraction and OCR for the block map; LaTeX-style math in the solution format
- MuPDF-based PDF output
- Xournal++ for writing handwriting characters, with a helper for doing it from another computer
- A chat LLM that can read images, used through copy and paste
- Private access over Tailscale
