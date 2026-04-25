# Next.js Template

A personal full-stack template with auth, backend, and UI pre-wired. Clone and build.

## Tech Stack

| Layer         | Tool                                                                                    |
| ------------- | --------------------------------------------------------------------------------------- |
| Framework     | [Next.js](https://nextjs.org) (App Router)                                              |
| Backend / DB  | [Convex](https://convex.dev)                                                            |
| Auth          | [Clerk](https://clerk.com)                                                              |
| UI Components | [shadcn/ui](https://ui.shadcn.com) + [motion-primitives](https://motion-primitives.com) |
| Styling       | Tailwind CSS                                                                            |
| Runtime       | [Bun](https://bun.sh)                                                                   |
| Env vars      | [@t3-oss/env-nextjs](https://env.t3.gg)                                                 |

## Using This Template

1. **Clone**

   ```bash
   git clone <this-repo> my-app && cd my-app
   ```

2. **Install dependencies**

   ```bash
   bun install
   ```

3. **Set up environment variables**  
   Copy `.env.example` to `.env.local` and fill in keys for Clerk and Convex.

4. **Start Convex dev server** (separate terminal)

   ```bash
   bunx convex dev
   ```

5. **Start the app**
   ```bash
   bun run dev
   ```

Open [http://localhost:3000](http://localhost:3000).

## Adding UI Components

```bash
# shadcn/ui
bunx shadcn@latest add <component>

# motion-primitives
bunx motion-primitives@latest add <component>
```

## Project Structure

```
app/          # Next.js App Router pages and layouts
components/   # Shared UI components
convex/       # Convex backend functions and schema
lib/          # Utilities (cn helper, etc.)
```
