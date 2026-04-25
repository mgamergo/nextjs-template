# motion-primitives

> A collection of reusable animated React components built with Motion and Tailwind CSS for marketing sites and web apps.

**Docs**: https://motion-primitives.com/docs  
**Version noted**: 0.1.0 (CLI: `motion-primitives@latest`)

## Install

Dependencies (install once per project):

```sh
bun add motion lucide-react clsx tailwind-merge
```

Add a component via CLI:

```sh
bunx motion-primitives@latest add <component-name>
```

## Quick Start

motion-primitives is a copy-paste / CLI-driven component library — there is no runtime package to import. Running `bunx motion-primitives@latest add <name>` downloads the component source into `components/motion-primitives/` and installs its dependencies automatically. Components are built on top of the `motion` library (formerly Framer Motion) and styled with Tailwind CSS.

## Key Commands / API

| Command                                    | Description                                     |
| ------------------------------------------ | ----------------------------------------------- |
| `bunx motion-primitives@latest add <name>` | Add a specific component to the project         |
| `bunx motion-primitives list`              | List all available components with descriptions |

## Available Components

| Category    | Components                                                                                                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Text        | `text-effect`, `text-loop`, `text-morph`, `text-roll`, `text-scramble`, `text-shimmer`, `text-shimmer-wave`                                                                      |
| Numbers     | `animated-number`, `sliding-number`                                                                                                                                              |
| Layout      | `accordion`, `carousel`, `dialog`, `disclosure`, `transition-panel`, `morphing-dialog`, `morphing-popover`                                                                       |
| Interactive | `magnetic`, `tilt`, `spotlight`, `cursor`, `dock`, `toolbar-dynamic`, `toolbar-expandable`                                                                                       |
| Visual      | `animated-background`, `animated-group`, `border-trail`, `glow-effect`, `in-view`, `infinite-slider`, `progressive-blur`, `image-comparison`, `scroll-progress`, `spinning-text` |

## Usage Examples

```tsx
// After running: npx motion-primitives@latest add text-effect
import { TextEffect } from "@/components/motion-primitives/text-effect";

export function Hero() {
  return (
    <TextEffect per="word" preset="fade-in-blur">
      Animate your ideas with motion-primitives
    </TextEffect>
  );
}
```

```tsx
// Per-character animation with custom delay
<TextEffect per="char" preset="slide" delay={0.3}>
  Hello World
</TextEffect>
```

## TextEffect Props (representative API)

| Prop                  | Type                                                          | Default  | Description                              |
| --------------------- | ------------------------------------------------------------- | -------- | ---------------------------------------- |
| `per`                 | `'word' \| 'char' \| 'line'`                                  | `'word'` | Animate per word, character, or line     |
| `preset`              | `'blur-sm' \| 'fade-in-blur' \| 'scale' \| 'fade' \| 'slide'` | `'fade'` | Built-in animation preset                |
| `as`                  | keyof JSX.IntrinsicElements                                   | `'p'`    | HTML tag to render                       |
| `delay`               | number                                                        | `0`      | Delay before animation starts (seconds)  |
| `trigger`             | boolean                                                       | `true`   | Programmatically control animation start |
| `speedReveal`         | number                                                        | `1`      | Speed multiplier for the reveal          |
| `speedSegment`        | number                                                        | `1`      | Speed multiplier per segment             |
| `variants`            | `{ container?, item? }`                                       | —        | Custom Framer Motion variants            |
| `onAnimationComplete` | `() => void`                                                  | —        | Callback when animation finishes         |

## Configuration

No config file. Requires `lib/utils.ts` with `cn` helper:

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## Notes

- Components are copied into your repo, not imported from a package — you own and can modify the source
- Peer dependencies: `motion`, `tailwindcss`, `clsx`, `tailwind-merge`, `lucide-react`
- CLI auto-detects package manager from lockfiles (bun.lock → bun)
- Pro/advanced components available at https://pro.motion-primitives.com
