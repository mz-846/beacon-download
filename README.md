<p align="center"><img src="docs/images/icon.png" width="72" alt=""></p>

<h1 align="center">Beacon</h1>

<p align="center"><strong>Your UK medical-device technical file, reviewed like a document should be.</strong></p>

<p align="center">
  <a href="https://github.com/mz-846/beacon-download/releases/latest/download/Beacon-Setup.exe"><strong>⬇ Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="https://mz-846.github.io/beacon-download/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/mz-846/beacon-download/releases">All versions</a>
  &nbsp;·&nbsp;
  <a href="docs/Beacon-success-rate.pdf"><strong>Success rate (PDF)</strong></a>
</p>

Upload your technical documentation. Beacon reviews it against the Great Britain rules, walks you through what to fix first in plain English, and marks up every page with suggested changes. Each one is tied to the rule behind it, and you decide what to keep.

![Beacon's walkthrough on the built-in fictional CardioPatch AF sample: one must-fix item at a time, in plain English, with why it matters, what to do and the rule behind it](docs/images/walkthrough-light.jpg)

<sub>Screenshots show Beacon reviewing fictional technical files made up for testing: CardioPatch AF (the built-in sample, a wearable ECG patch), FlowGuard IP-500 (an infusion pump), Kestrel KT-20 and VenaGuard HC-7. Every device, company, Approved Body and person in them is invented. The output shown is an example, not advice about any real device.</sub>

## How it works

**1. Drop in your technical file.** Drag in a PDF or Word file, or click **Try a sample file** to open a finished review of a made-up 22-page file straight away.

**2. Start with the walkthrough.** Beacon takes you through what must be fixed first, one item at a time. Each step says what's wrong in plain English, why it matters, what to do and the rule behind it. Agree, answer a question, change the wording, or disagree and say why. Clinicians and regulatory specialists can each choose the view that suits them.

**3. See every change on the page.** Words to replace are struck through, a caret ^ shows where to add something, and questions get a bubble in the margin. Hover over a mark to accept or reject it.

![Hovering over a struck-through sentence in the CardioPatch sample shows the suggestion with Accept and Reject buttons](docs/images/04-hover-popover-light.jpg)

**4. See everything in one table.** Every item has an ID that never changes, such as C-01 for something that must be fixed or Q-01 for a question. Filter and sort, set owners and due dates, accept several items at once, and export the gap log.

![The All items table for the CardioPatch sample, with IDs, severity, section, owner, due date and status, and the chosen item's details beside it](docs/images/all-items-light.jpg)

**5. Fix the wording on the page.** Turn on **Edit text**, click any sentence and rewrite it where it sits. Ask Beacon to check whether your new wording fixes the problem. Your original file is never changed.

![Edit text in the CardioPatch sample: a sentence from the instructions for use being rewritten in a box on the page, with Save my wording and Ask Beacon to check it](docs/images/edit-text-light.jpg)

**6. Ask about anything.** Answers cite the pages of your file and the regulations they rely on. Click a page and the passage lights up.

![The chat answers which class the FlowGuard pump is given and highlights the table rows it relies on](docs/images/06-chat-citation-light.jpg)

**7. Take your work with you.** Download a Word file with tracked changes: your own Word file with the changes tracked in it, or, for a PDF, Beacon's Word version of its text. Every change shows who made it. Or download the PDF with the changes as comments.

![Part of the sample's Word download as Microsoft Word shows it: a draft notice, and two rewritten sentences shown as tracked changes](docs/images/word-tracked-changes.jpg)

## It reads images, tables and diagrams too

Beacon's AI reads every page as a picture as well as text, so block diagrams, charts, labels, scanned certificates and summary tables count too. It compares what a picture says with what the text says: in the built-in sample it spots that an example report pictured in the file was released without the physiologist's review the text promises, and that a scanned certificate's expiry date and scope don't match the text. Text inside a picture can't be checked word for word, so anything read only from an image needs a person to confirm it.

![Image recognition for the fictional Kestrel KT-20 file: the page with its system block diagram, and the AI's reading of the diagram beside it](docs/images/10-image-recognition-light.jpg)

The **Evidence Matrix** checks the whole file area by area (intended purpose, classification, essential requirements, risk management, software and more), showing what's covered, partial or missing, where the evidence is, and the rule it was judged against. Quotes Beacon can't find word for word are dropped, not guessed.

![The Evidence Matrix for the CardioPatch sample](docs/images/12-evidence-matrix-light.jpg)

## You can always see where a suggestion comes from

Every suggestion names its source and provision, and is labelled with one of four words, never by colour alone:

| Label | Meaning |
|---|---|
| **In force** | Law that applies today. |
| **Pending** | Made, or decided as policy, but not applying yet. |
| **Draft** | A draft or proposal that could still change. |
| **Question** | Something only you can answer. |

If Beacon can't find the exact words on the page, it says "location not found" rather than marking the wrong place. Every suggestion and decision is kept in an activity history that can't be altered.

<table>
<tr>
<td><img src="docs/images/walkthrough-dark.jpg" alt="The walkthrough in dark mode"></td>
<td><img src="docs/images/all-items-dark.jpg" alt="The All items table in dark mode"></td>
</tr>
<tr>
<td><img src="docs/images/09-rules-and-sources-light.jpg" alt="The Rules and sources page"></td>
<td><img src="docs/images/08-activity-history-light.jpg" alt="The Activity history page"></td>
</tr>
</table>

## Try Beacon

Beacon is in a free, **invitation-only** trial for Windows 10 and 11. You'll need an invitation to sign in.

1. [Download **Beacon-Setup.exe**](https://github.com/mz-846/beacon-download/releases/latest/download/Beacon-Setup.exe) and open it.
2. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. This appears because Beacon is new and not yet code-signed.
3. Open **Beacon** from the Start menu, click **Sign in**, and use the email address you were invited with.

**Good to know:** your documents are sent to Google's Gemini AI service to be read. Other users can't see them, and you can delete them at any time. Please don't upload patient data. Beacon covers Great Britain only; Northern Ireland is flagged, not assessed.

---

<sub>Beacon gives regulatory information to help you see what needs reviewing. It is not legal, regulatory or clinical advice, it does not decide whether your device complies, and it does not make submissions for you. This repository holds the Windows installer and screenshots only. © 2026 Beacon. All rights reserved.</sub>
