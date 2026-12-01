# Browser Workflows

- An n8n-inspired workflow automation application that allows users to build and execute workflows powered by AI agents through cloud-based browser automation

## Tech Stack

- Next.js, TypeScript, Trigger.dev, Browserbase, Stagehand, PostgreSQL, Drizzle ORM, React Flow, shadcn/ui, Tailwind CSS

## Features

- Authentication and organization-based workspace management
- Collaborative visual workflow builder with real-time synchronization
- AI-powered cloud browser automation for web navigation, interaction, observation, data extraction and email actions
- Event-driven workflow orchestration with queue-based background job processing
- Session replay for execution monitoring and debugging

## Screenshots

Here are some screenshots showcasing the application

<img src="public/readme/executing.jpeg" />
<img src="public/readme/completed.jpeg" />

## Prerequisites

- [Node.js](https://nodejs.org)
- [pnpm](https://pnpm.io)

## Installation

```bash
# Clone the repository
git clone https://github.com/enyan27/browser-workflows.git

# Navigate to the project directory
cd browser-workflows

# Install dependencies
pnpm install

# Create the environment file
cp .env.example .env

# Start the development server
pnpm dev
```
