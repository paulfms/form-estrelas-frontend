# Estrelas do Amanhã

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-form-estrelas-frontend/)

## About

A school enrollment form groups the information a guardian needs to provide about a child, their address, and enrollment preferences. The repository covers the form interface.

## Screenshots across devices

![Estrelas do Amanhã · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Estrelas do Amanhã · Tablet](./docs/screenshots/tablet.jpg) | ![Estrelas do Amanhã · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | HTML fieldsets and labels group the questions. Email and required fields use native browser validation. |
| [`styles`](./styles) | Stylesheets define the form layout and input states, including selection controls. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-form-estrelas-frontend/blob/2a1bebd8a7a0b384456d0fd10f567b9e51945a7f/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Tab through the field groups and enter an invalid email to check native validation before submission.
