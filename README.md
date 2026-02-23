# Daily AI Newsletter Skill

This skill generates a daily AI newsletter from multiple sources (RSS, blogs, sites) and posts it to a Discord channel.

## Installation

```bash
npm install
```

## Usage

```bash
node generate.js
```

## Configuration

Set `DISCORD_WEBHOOK_URL` or run this within an OpenClaw agent session to use the `message` tool directly.

This skill is designed to be called by Melon Claw's daily heartbeat.
