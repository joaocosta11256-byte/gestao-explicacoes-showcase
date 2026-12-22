# Gestão de Explicações

**English** · [Português](README.pt.md)

A web app that a private tutor uses to run her classes: weekly calendar, attendance and payments. I designed and built it on my own, as both product manager and developer.

This repository presents the project. The app is private, so there is no source code or public demo here. Every name and amount in the images is fictional.

![Weekly calendar with group and individual classes](imagens/marcar-aula.png)

## The problem

A private tutor teaches groups and individual students, on different days and at different hourly rates. Keeping track of who came, who missed a class and who still owes money was done on paper or from memory.

She has no technical background and works only on a PC. That shaped the whole app: few screens, large buttons, plain language, and a clear next step at all times.

## What it does

> **About the language:** the real app is in Portuguese, the language of the person who uses it. I translated it into English only for this demo.

### Schedule classes that repeat

Click an empty slot, pick the group, and its students are added. A class can repeat every week. The image at the top shows the result.

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/50d648fd-44c4-4dae-9cec-06b6b39db4f2

</details>

### Record absences and guest students

Everyone starts as present, and she unticks whoever missed the class. A student from another group can join for one class and pays their own hourly rate. Students are found by name, in a list organised by group.

![A class with one absence and one guest student](imagens/faltas-e-convidados.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/dee5c3d5-0865-4359-81f2-3b3fdf17c633

</details>

### Change one week or all the following ones

When a repeating class moves, the app asks whether the change is for this week only or also for the weeks after it. Past classes stay as they were.

![The app asks whether to change only this week or the following weeks too](imagens/esta-e-proximas.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/fcb7e393-1542-4374-adac-38208f666f1c

</details>

### Confirm that a class happened

A class only counts towards what students owe after it is marked as taught. Past classes that are still waiting are flagged at the top of every page.

![Checking who came before marking a class as taught](imagens/aulas-por-confirmar.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/74c33a32-c0cb-4ae7-a67a-5fece3bec621

</details>

### Record a payment

A payment covers whole classes, chosen from the unpaid ones. The total follows the selection, so there is no amount to type.

![Choosing which classes a payment covers](imagens/registar-pagamento.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/bfd96c90-4e53-4161-b861-725e27de711a

</details>

### See each student's account

The student page shows the amount owed, the unpaid classes by month and the payments received.

![Student page with the amount owed and the payments received](imagens/ficha-do-aluno.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/f2c2b244-bf47-42ff-81dd-93189833885e

</details>

### See who owes what

The finances page shows the total to receive, what came in this month, who owes money and the latest payments.

![Finances page with totals and the list of students who owe money](imagens/financas.png)

<details>
<summary>Watch the video</summary>

https://github.com/user-attachments/assets/f32c2602-f36b-4bea-8e54-4c5c2cb61864

</details>

## How it fits together

```mermaid
flowchart LR
    B["Browser<br/>installable web app"] --> C["Cloudflare<br/>static hosting"]
    B --> S
    subgraph S["Supabase"]
        A["Google sign-in<br/>by invitation"]
        D["Postgres<br/>access rules"]
    end
    G["GitHub Actions"] -->|"checks and deploys"| C
    G -->|"encrypted backups"| S
```

There is no server of my own to maintain. The browser talks to Supabase, and the database decides what each person can read and change.

## Technical decisions

### Money

- **What a student owes is calculated, never stored.** It is the sum of the classes they attended and have not paid for. With no stored balance, there is no second number that can drift from the first.
- **The price is fixed when the class is marked as taught.** Changing a student's hourly rate later does not rewrite past classes.
- **Payments cover specific classes.** The database works out the amount from the chosen classes and refuses to pay the same class twice. Nobody can end up with money in advance.
- **Critical operations either finish completely or change nothing.** Recording a payment or marking a class as taught runs as a single step in the database, so a dropped connection cannot leave it half done.

### Calendar

- **A repeating class is stored as a rule.** A given week is saved on its own only when it is changed or taught. The calendar can go as far ahead as needed without creating hundreds of future classes.

### Security and privacy

- **Sign-in is by invitation, with Google.** Accounts that were not invited cannot be created, and there are no passwords for me to store.
- **Access rules live in the database.** Hiding a button is not protection. Someone without permission cannot read or change data even when they bypass the interface.
- **I tested it as an attacker without an account**, trying to read and write data directly.
- **Security headers** limit what the page can load and stop other sites from embedding it. The app also asks search engines not to index it.

### Quality and operations

- **Every change goes through a pipeline**: formatting, linting, type checking, unit tests, static security analysis and a search for leaked secrets. A dependency audit runs as a warning.
- **The database is tested too.** Each run builds a new database from scratch and checks access rules, classes and payments.
- **Only a version that passes is published**, automatically, along with a list of every component it includes (an SBOM).
- **Backups cost nothing.** The free plan has none, so a scheduled job exports the database every week, encrypts it and keeps it for 90 days. A daily job stops the project from being paused for inactivity.

### Interface

- **It installs like a desktop app** and updates itself.
- **Groups have 24 colours to choose from.** An automated test checks that white text is readable on each one.
- **Each component has its own SCSS Module**, which keeps structure and appearance apart.

### Demo videos

- **The demo videos are recorded by a script** that drives the app with fictional data. It blocks any request that is not local, so real data cannot appear. When the interface changes, the videos can be recorded again with one command.

## Stack

| Area | Tools |
|---|---|
| Interface | React 19, TypeScript, Vite, SCSS Modules, Radix UI |
| Data in the browser | TanStack Query, Zod, date-fns |
| Database and sign-in | Supabase (Postgres, Google sign-in) |
| Tests | Vitest, database tests in SQL |
| Pipeline | GitHub Actions, Semgrep, Gitleaks |
| Hosting | Cloudflare |
| Demo videos | Playwright, FFmpeg |

## What I learned

- **Design for the person who will use it.** For someone without a technical background, a clear sentence and one obvious button matter more than another option.
- **Being product manager and developer means deciding before coding.** An early version allowed payments in advance. Nobody had asked for it, and it made everything harder to explain. Removing it made both the app and the data simpler.
- **Put money rules in the database.** The interface helps people avoid mistakes. The database makes the mistakes impossible.
- **A one-person project can still have a serious pipeline.** Free tools were enough for security checks, database tests, automatic publishing and encrypted backups.
- **Automating the demo was worth it.** The videos are repeatable and never touch real data.

## Rights

© 2026 [João Costa](https://github.com/joaocosta11256-byte). All rights reserved. You are welcome to read this and share the link. Please ask before reusing the text, images or videos.
