# Nano Banana Builder

A Claude Code skill for building full-stack web applications powered by Google Gemini's Nano Banana & Nano Banana Pro image generation APIs.

## What is this?

This is a [Claude Code](https://claude.ai/code) skill that provides guidance and code patterns for building Next.js applications with AI image generation capabilities using Google's Gemini models.

## Features

- **Model guidance** - Exact model strings and selection frameworks
- **Server Actions** - Production-ready patterns with storage and error handling
- **API Routes** - Streaming responses for real-time generation
- **Client Components** - React components with useChat integration
- **Advanced Patterns** - Multi-turn editing, batch generation, progressive loading
- **Configuration** - Storage (Vercel Blob, S3), rate limiting (Upstash), cost optimization

## Installation

Copy the `.claude/skills/nano-banana-builder` folder to your project:

```bash
# Clone this repo (or download the files)
git clone https://github.com/yourusername/nano-banana-builder.git

# Copy the skill to your project
cp -r nano-banana-builder/.claude your-project/
```

Or manually copy the folder structure:

```
your-project/
└── .claude/
    └── skills/
        └── nano-banana-builder/
            ├── SKILL.md
            └── references/
                ├── advanced-patterns.md
                └── configuration.md
```

## Usage

Once installed, use the skill in Claude Code by typing:

```
/nano-banana-builder
```

Then describe what you want to build:

- "Create a text-to-image generator with model selection"
- "Build an iterative image editor with chat history"
- "Add image generation to my existing Next.js app"

## Model Reference

| Model String | Alias | Best For |
|-------------|-------|----------|
| `gemini-2.5-flash-image` | Nano Banana | Fast iterations, drafts, high volume |
| `gemini-3-pro-image-preview` | Nano Banana Pro | Quality output, text rendering, 2K resolution |

**Important:** Use these exact model strings. Do not add date suffixes or invent variations.

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Node.js 18+
- A Google AI API key (`GEMINI_API_KEY`)

### Recommended packages

```bash
npm install @ai-sdk/google ai @ai-sdk/react
```

### Optional (for storage/rate limiting)

```bash
npm install @vercel/blob          # Vercel Blob storage
npm install @upstash/ratelimit @upstash/redis  # Rate limiting
npm install @aws-sdk/client-s3    # S3/R2 storage
```

## Documentation

- **[SKILL.md](.claude/skills/nano-banana-builder/SKILL.md)** - Main skill definition, philosophy, quick start
- **[advanced-patterns.md](.claude/skills/nano-banana-builder/references/advanced-patterns.md)** - Server actions, components, multi-turn editing
- **[configuration.md](.claude/skills/nano-banana-builder/references/configuration.md)** - Provider options, storage, rate limiting

## License

MIT License - see [LICENSE](LICENSE) for details.
