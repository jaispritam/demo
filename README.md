# Disciples Community 🚀

> A modern digital platform for Disciples Community, a disciple-making movement starting in Pune and reaching toward the nations, with a focus on making and multiplying disciples of Jesus Christ.

## 📸 Preview

[Visit Disciples Community](https://disciplescommunity.org/)


## 🛠️ Tech Stack

- **TypeScript** — Primary programming language.
- **React** — Frontend UI development.
- **TanStack Start** — Full-stack React framework and application architecture.
- **Supabase** — Backend and data services.
- **Bun** — JavaScript runtime and package manager.
- **Vite** — Development server and build tooling.
- **Tailwind CSS** — Utility-first styling.
- **Vercel** — Deployment platform.

## ⚙️ Prerequisites

Before setting up the project, make sure you have the following installed:

- [Bun](https://bun.sh/)
- Git

## 🚀 Installation & Setup

```bash
# Clone the repository
git clone <repository-url>
cd <repository-name>

# Install dependencies
bun install
```

Create a `.env.local` file in the project root and add the environment variables required by the project.

```env
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=
BIBLE_ADMIN_USERNAME=
BIBLE_ADMIN_PASSWORD=
BIBLE_ADMIN_SESSION_SECRET=
# Optional — only for the Google Search Console sitemap feature:
# LOVABLE_API_KEY=
# GOOGLE_SEARCH_CONSOLE_API_KEY=
```

> **Important:** Never commit `.env.local` or expose sensitive environment variables or secret keys in the repository.

## 💻 Usage

Start the development server:

```bash
bun run dev
```

Create a production build:

```bash
bun run build
```

Preview the production build:

```bash
bun run preview
```

## 📚 Documentation

For detailed information about the project's architecture, development workflow, configuration, onboarding, and knowledge-transfer information, see:

- [KNOWLEDGE-TRANSFER.md](./KNOWLEDGE-TRANSFER.md)

## 🤝 Contributing

Contributions and improvements are welcome.

1. Create a new branch from the appropriate base branch.
2. Make your changes and test them locally.
3. Commit your changes with a clear and descriptive commit message.
4. Push your branch to the repository.
5. Open a Pull Request for review.

Please do not commit sensitive information, `.env.local`, secret keys, or unnecessary generated or dependency files.

## 📄 License

No open-source license is currently specified in the repository.

The project is maintained for **Disciples Community**, and its code and content should not be redistributed or reused without appropriate permission.

## ✉️ Contact

**Disciples Community**

Website: [https://disciplescommunity.org/](https://disciplescommunity.org/)
