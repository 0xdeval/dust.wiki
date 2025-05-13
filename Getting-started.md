# Getting Started

1. Clone and Configure
   ```bash
   cp .env.example .env
   ```
   Edit `.env` to provide the necessary values.

2. Install Dependencies
   ```bash
   bun install
   ```

3. Start the Dev Server
   ```bash
   bun run dev
   ```
   Open http://localhost:3000 in your browser.

## Testing and Linting

Dust utilizes Vitest for testing core logic and components. To run tests, use the following command:

```bash
bun run test
```

Ensure code quality with:

```bash
bun run lint
```

To automatically fix common issues:

```bash
bun run lint —-fix
```

