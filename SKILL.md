# SKILL: Newsletter Generator 📰

This skill generates a daily AI newsletter from multiple sources and posts it to Discord.

## Purpose

To keep the user informed about the latest in AI, LLMs, and research.

## How to Use

Run the `newsletter-generate` command (if defined as an alias) or explicitly:

1.  **Fetch** updates from `HEARTBEAT.md` sources.
2.  **Filter** for new items (last 24 hours).
3.  **Summarize** key points.
4.  **Format** as a digest.
5.  **Post** to the `#announcements` channel.

## Dependencies

-   `web_fetch` (for scraping content)
-   `message` (for posting to Discord)

## Configuration

-   `DISCORD_CHANNEL_ID`: `1475377052914942057`
-   `SOURCES`: Defined in `HEARTBEAT.md`

## Example Output

> 🍈 **Daily AI Briefing - Feb 23, 2026**
>
> *   **DeepLearning.AI:** New course on Agents released.
> *   **Latent Space:** Interview with Ilya Sutskever.
> *   ...
