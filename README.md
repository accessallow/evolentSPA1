# ContactManager (Angular SPA)

A single-page contact management app built with Angular 6, with contacts stored in the browser's localStorage.

![Angular](https://img.shields.io/badge/Angular-6-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2.7-3178C6?logo=typescript&logoColor=white)

## Overview

ContactManager was built in July 2018 as a front-end assignment for a recruitment process. It is a small, self-contained Angular SPA that manages a list of contacts: add, edit, deactivate/reactivate and delete. It needs no backend, because all data is saved in the browser's `localStorage`.

A live demo was hosted at <http://evcontact.22web.org/> in 2018 and may no longer be available.

## Features

- **Contact dashboard**: table of active contacts (name, email, phone) with per-row actions
- **Add / edit contact**: one form component used for both create and edit (`/add_new_contact`, `/edit_contact/:id`)
- **Two-step delete**: a delete page asks for confirmation (`/delete_contact/:id` -> `/confirm_delete/:id`)
- **Activate / deactivate**: contacts can be marked inactive instead of deleted, with a separate inactive view (`/inactive_contacts`)
- **Persistence**: `ContactService` loads sample contacts on first run and writes every change to `localStorage`
- **Layout**: header, sidebar and footer components around a routed content area

## Tech Stack

| Area | Technology |
|---|---|
| Framework | Angular 6 (Router, FormsModule) |
| Language | TypeScript 2.7 |
| State / storage | Injectable service + browser `localStorage` |
| Tooling | Angular CLI 6, Karma + Jasmine, Protractor |

## Project Structure

```
src/app/
├── models/Contact.ts           Contact model (id, name, email, number, status)
├── services/ContactService.ts  CRUD + activate/deactivate, persisted to localStorage
├── dashboard/                  active / inactive contact lists
├── add-new/                    add + edit form
├── delete-item/                delete confirmation
├── header/ sidebar/ footer/    layout
└── app.module.ts               route definitions
```

## Getting Started

The project uses Angular CLI 6, so an older Node.js version (for example Node 8 or 10) works best.

```bash
npm install
npm start          # ng serve -> http://localhost:4200
```

Other scripts:

```bash
npm run build -- --prod   # production build into dist/
npm test           # unit tests via Karma
npm run e2e        # end-to-end tests via Protractor
```

To reset the sample data, clear the site's localStorage in your browser's dev tools.

## Status

The feature set is complete. Unit tests are mostly the default spec files that the Angular CLI generated.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
