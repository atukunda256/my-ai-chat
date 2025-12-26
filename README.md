# My AI Chat

A simple AI chat application built with Next.js 16 and the Vercel AI SDK.

This project was built as part of the blog post [Building an AI Chat App with Next.js](https://www.tenxdeveloper.com/blog/building-ai-chat-app-nextjs).

## Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/)
- **AI SDK**: [Vercel AI SDK 6](https://sdk.vercel.ai/)
- **Model**: OpenAI GPT-4o
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Language**: TypeScript

## Getting Started

### Prerequisites

- Node.js 18+
- OpenAI API key

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd my-ai-chat
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file and add your OpenAI API key:

   ```env
   OPENAI_API_KEY=your-api-key-here
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command         | Description                 |
| --------------- | --------------------------- |
| `npm run dev`   | Start development server    |
| `npm run build` | Build for production        |
| `npm run start` | Start production server     |
| `npm run lint`  | Run ESLint                  |

## License

MIT
