# Entropix: Password Strength Checker and Leaked Password Auditor in Next.js

A cyber security web app that tells you how guessable a password is, whether it is on a leaked-password list and whether it meets a company policy. The password is hashed in the browser, and only the first five characters of its SHA-1 hash ever reach the server.

![Entropix password strength checker dashboard on a laptop](https://project-api.codeaj.com/media/projects/images/entropix-password-strength-breach-checker-nextjs.webp)

**Get the full source code:** [Entropix on CodeAj Marketplace](https://projects.codeaj.com/projects/entropix-password-strength-breach-checker-nextjs/)

## Demo video

[![Entropix password strength checker demo video](https://img.youtube.com/vi/SnOHkwlje94/maxresdefault.jpg)](https://youtu.be/SnOHkwlje94)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is Entropix?

Most password meters only count symbols and length, so `Rahul@1998` looks fine to them. Entropix splits a password the way a cracking tool would: a common name, a look-alike swap, a year. It then estimates the entropy that is really left, shows crack time for four attack speeds and checks the password against 10,000 leaked passwords. It runs offline on a normal laptop with Node.js and SQLite, with no paid API.

## Features

- **Live analyzer:** a 0 to 4 score, entropy in bits and a colour-coded strip of the guessable pieces, updated as you type.
- **Pattern detection:** common words and Indian names, P@ssw0rd-style swaps, keyboard runs, sequences, repeats, dates, years and 10-digit mobile numbers.
- **Private leaked-password check:** the browser sends a 5-character SHA-1 prefix and matches the returned suffixes itself (k-anonymity).
- **Crack time table:** rate-limited online login, unthrottled online, offline bcrypt and offline unsalted SHA-1 on a GPU.
- **Bulk audit:** upload a CSV of SHA-1 hashes to find leaked and shared passwords, broken down by department.
- **Generator:** EFF passphrases or random strings from crypto.getRandomValues.
- **Policy, history and users:** an Admin sets the policy and manages users, an Analyst runs checks. History never stores passwords.

## How the leaked check stays private

```
Password typed in browser
        |
  SHA-1 hash in the browser (Web Crypto API)
        |
  first 5 hex characters  ->  /api/range  ->  SQLite prefix index
        |
  matching 35-character suffixes come back
        |
  browser compares the full hash locally  ->  leaked or not
```

## Tech stack

| Part | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router, Route Handlers), React 19, TypeScript |
| Backend | Node.js 22, bcryptjs, session cookies with role checks |
| Database | SQLite via better-sqlite3 |
| Front end | CSS3, Chart.js 4, lucide-react icons, Geist fonts |

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for a defensive cyber security final year project
- Anyone learning Next.js route handlers with a real database
- Faculty explaining entropy, hashing and k-anonymity

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[Entropix: Password Strength Checker in Next.js](https://projects.codeaj.com/projects/entropix-password-strength-breach-checker-nextjs/)**

The download has the Next.js source code, the leaked-password and EFF word lists, a sample CSV of fictional staff hashes, a seed script with demo logins and a setup guide. Setup help on your laptop is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, FastAPI, Next.js, Flutter, machine learning, computer vision, LLM, cyber security and more.
