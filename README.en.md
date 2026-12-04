<div align="center">

# Real Estate Mobile Application

[Português](README.md) | English

A mobile app for real estate agents to register and manage properties for sale or rent, with a **Flutter** app and a **NestJS** API.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

## About

Each agent has an account and their own property portfolio. In the app, the agent registers a property with full address, price, owner, type and purpose, adds a photo, and can later edit or delete it. The API makes sure an agent can only change their own properties.

The project has two parts:

- **mobile/**: a Flutter app (Android) with session and preferences stored in SQLite.
- **api/**: a NestJS REST API with Prisma, PostgreSQL, JWT authentication and image upload.

## Features

- Agent sign-up and login; the JWT is stored locally and decoded in the app.
- Property list in cards, details screen, and create and edit with a dedicated form.
- Property type (house or apartment), use (residential or commercial) and purpose (rent or sale).
- Property photo and profile picture picked from the gallery and sent as multipart.
- Profile with data editing and account deletion, side menu, confirmation dialogs and toasts.
- Dark mode with the preference saved in SQLite.
- On the API: images over 1 MB go through a Python compressor before being saved.

## Architecture

```mermaid
flowchart LR
    App["mobile/<br/>Flutter + Provider"] -- "Dio / http + JWT" --> API["api/<br/>NestJS :3000"]
    App --> Local[("SQLite<br/>session and preferences")]
    API --> Guards["JwtAuthGuard, RolesGuard<br/>PropertyGuard"]
    API --> DB[("PostgreSQL<br/>Prisma")]
    API --> Img["Compressor<br/>Python / Pillow"]
```

```mermaid
erDiagram
    USERS ||--o{ PROPERTY : "responsible agent"
```

## Tech stack

### Mobile

| Technology | Used for |
|---|---|
| Flutter + Dart | Login, sign-up, home, property, create/edit property and profile screens |
| Provider (`ChangeNotifier`) | Global app state, such as the theme |
| sqflite | Local session (token) and config (dark mode) tables |
| Dio and http | API calls and image upload with `FormData` |
| jwt_decoder | Reading user data from the token |
| image_picker | Picking photos from the gallery |
| mask_text_input_formatter, flutter_masked_text2, intl | Input masks and value formatting |
| fluttertoast | Feedback messages |

### API

| Technology | Used for |
|---|---|
| NestJS 9 | `user` and `property` modules, guards, pipes and decorators |
| Prisma + PostgreSQL | `users` and `property` models |
| Passport (local and JWT) + bcrypt | Login, access token and password hashing |
| `PropertyGuard` | Only lets agents edit or delete their own properties |
| Multer + fs-extra | Profile and property image upload |
| Python + Pillow (PyInstaller) | Compressing large images (Strategy pattern) |
| class-validator | DTO validation |

## Project structure

```
├── api/
│   ├── prisma/                 # schema
│   └── src/
│       ├── routers/            # user, property
│       ├── security/           # auth, guards, bcrypt
│       └── utils/              # images and Python compressor
└── mobile/lib/app/
    ├── views/android/          # screens and components
    ├── services/               # login, user, property
    ├── database/               # SQLite DAOs
    ├── controllers/            # AppController
    └── models/
```

## Getting started

### API

```bash
cd api
npm install
# set DATABASE_URL in .env
npm run migrate:dev
npm run start:dev      # port 3000
```

### Mobile

1. Set `apiUrl` in `mobile/lib/app/env/environment.dart` to the IP of the machine running the API (on the Android emulator, `http://10.0.2.2:3000`).
2. Run the app:

```bash
cd mobile
flutter pub get
flutter run
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
