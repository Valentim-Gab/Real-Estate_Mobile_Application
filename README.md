<div align="center">

# Real Estate Mobile Application

Português | [English](README.en.md)

Aplicativo mobile para corretores de imóveis cadastrarem e gerenciarem imóveis para venda ou aluguel, com app em **Flutter** e API em **NestJS**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

## Sobre o projeto

Cada corretor tem sua conta e sua carteira de imóveis. No app, ele cadastra o imóvel com endereço completo, valor, proprietário, tipo e finalidade, adiciona uma foto e depois pode editar ou excluir. A API garante que um corretor só altere os próprios imóveis.

O projeto tem duas partes:

- **mobile/**: app Flutter (Android) com sessão e preferências salvas em SQLite.
- **api/**: API REST em NestJS com Prisma, PostgreSQL, autenticação JWT e upload de imagens.

## Funcionalidades

- Cadastro e login de corretores; o token JWT fica salvo localmente e é decodificado no app.
- Lista de imóveis em cards, tela de detalhes, cadastro e edição com formulário próprio.
- Tipo do imóvel (casa ou apartamento), uso (residencial ou comercial) e finalidade (aluguel ou venda).
- Foto do imóvel e foto de perfil escolhidas na galeria e enviadas por multipart.
- Perfil com edição dos dados e exclusão da conta, menu lateral, diálogos de confirmação e toasts.
- Modo escuro com a preferência guardada no SQLite.
- Na API: imagens acima de 1 MB passam por um compressor em Python antes de serem salvas.

## Arquitetura

```mermaid
flowchart LR
    App["mobile/<br/>Flutter + Provider"] -- "Dio / http + JWT" --> API["api/<br/>NestJS :3000"]
    App --> Local[("SQLite<br/>sessão e preferências")]
    API --> Guards["JwtAuthGuard, RolesGuard<br/>PropertyGuard"]
    API --> DB[("PostgreSQL<br/>Prisma")]
    API --> Img["Compressor<br/>Python / Pillow"]
```

```mermaid
erDiagram
    USERS ||--o{ PROPERTY : "corretor responsável"
```

## Tecnologias

### Mobile

| Tecnologia | Para quê |
|---|---|
| Flutter + Dart | Telas de login, cadastro, início, imóvel, cadastro e edição de imóvel e perfil |
| Provider (`ChangeNotifier`) | Estado global do app, como o tema |
| sqflite | Tabelas locais de sessão (token) e configuração (modo escuro) |
| Dio e http | Chamadas à API e envio de imagens com `FormData` |
| jwt_decoder | Leitura dos dados do usuário a partir do token |
| image_picker | Seleção de fotos da galeria |
| mask_text_input_formatter, flutter_masked_text2, intl | Máscaras de campos e formatação de valores |
| fluttertoast | Mensagens de retorno |

### API

| Tecnologia | Para quê |
|---|---|
| NestJS 9 | Módulos `user` e `property`, guards, pipes e decorators |
| Prisma + PostgreSQL | Modelos `users` e `property` |
| Passport (local e JWT) + bcrypt | Login, token de acesso e hash de senhas |
| `PropertyGuard` | Permite editar ou excluir apenas imóveis do próprio corretor |
| Multer + fs-extra | Upload de imagens de perfil e de imóveis |
| Python + Pillow (PyInstaller) | Compressão de imagens grandes (padrão Strategy) |
| class-validator | Validação dos DTOs |

## Estrutura do projeto

```
├── api/
│   ├── prisma/                 # schema
│   └── src/
│       ├── routers/            # user, property
│       ├── security/           # auth, guards, bcrypt
│       └── utils/              # imagens e compressor Python
└── mobile/lib/app/
    ├── views/android/          # screens e components
    ├── services/               # login, user, property
    ├── database/               # DAOs do SQLite
    ├── controllers/            # AppController
    └── models/
```

## Como executar

### API

```bash
cd api
npm install
# configure DATABASE_URL em .env
npm run migrate:dev
npm run start:dev      # porta 3000
```

### Mobile

1. Ajuste `apiUrl` em `mobile/lib/app/env/environment.dart` para o IP da máquina que roda a API (no emulador Android, `http://10.0.2.2:3000`).
2. Rode o app:

```bash
cd mobile
flutter pub get
flutter run
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
