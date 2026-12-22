# Astrologer Studio for Claude

By [Giacomo Battaglia](https://github.com/g-battaglia) · [Astrologer Studio](https://www.astrologerstudio.com)

**Which two planets form the closest aspect across two birth charts?**

Pick two saved subjects. Studio calculates their synastry using your chart preferences. Ask Claude to rank the contacts by orb, identify whose planet is whose and explain one aspect at a time.

No saved charts yet? Start with the Moon over your city. You only need a connected account with access to sky calculations.

[Connect your Studio account](#connect-your-studio-account) · [Install in Claude Code](#claude-code)

![Albert Einstein and Marie Curie in a two-ring synastry chart in Astrologer Studio](media/synastry.webp)

*The synastry wheel in the Studio web app. Claude shows the calculated results and a link to the chart when available.*

## Ask your first question

- **The sky now** · “Where is the Moon over Rome right now? Include the local time.”
- **Natal chart** · “Help me pick a saved subject. What sign and house is their Moon in?”
- **Transits** · “Which transits come closest to that natal Moon next month? Show the dates and orbs.”
- **Synastry** · “Help me choose two saved subjects and show their three closest cross-chart aspects.”
- **Follow-up** · “Explain the closest aspect. Whose planet is on each side, and what is the orb?”

## Reading the result

The **orb** tells you how far an aspect is from exact. For example, a trine is exactly 120°. If Mira’s Venus and Leo’s Mars are 119°40′ apart, the orb is 0°20′. That measures the angle, not compatibility. Ask Claude to explain the aspect separately from the calculated result.

For transits, the closest point in the requested period may fall on the first or last day. That doesn’t necessarily mean the aspect became exact during that period.

## Connect your Studio account

1. In Claude’s **Directory**, search for **Astrologer Studio**, open the **plugin** and select **Add**. The connector alone gives Claude the tools, but not the chart-reading skill.
2. Open **Connectors** on the plugin page. If Studio already says **Connected**, start a new chat. Otherwise, select **Connect**, sign in to Studio and choose permissions.
3. Try “Show the Moon over Greenwich right now.” This checks the connection without reading any saved subjects.

For a manual install instead, select **Your plugins → Add → Upload plugin** and choose the [latest release ZIP](https://github.com/kerykeion-labs/astrologer-studio-claude/releases/latest/download/astrologer-studio-claude.zip) or the [current source ZIP](https://github.com/kerykeion-labs/astrologer-studio-claude/archive/refs/heads/main.zip). The source can be ahead of the Directory. Use one installation method to avoid duplicate skills.

### Claude Code

If the plugin isn’t already available in Claude Code, run this inside a session (2.1.275 or later):

```text
/plugin install astrologer-studio --marketplace kerykeion-labs/astrologer-studio-claude
```

Use `/mcp` to check the connection and sign in when prompted. To try the unpacked plugin for a single session instead, run `claude --plugin-dir .` from its root directory.

## Which permissions do I need?

| Task | Studio permissions |
| --- | --- |
| Current sky, lunar phases and sky events | `sky:calculate` |
| Natal chart or transits at a specific time | `subjects:read` and `charts:calculate` |
| Synastry, composite chart or transit timeline | `subjects:read` and `charts:calculate:advanced` |
| Open a saved calculation | `charts:read` |

Claude sends calculation requests to `api.astrologerstudio.com`. Reading or comparing charts doesn’t require write access or private notes. Saving a calculation requires `charts:write` and, for personal charts, `subjects:read`. You can manage or revoke access in Studio Settings.

[Studio for ChatGPT](https://github.com/kerykeion-labs/astrologer-studio-chatgpt) · [Support](https://app.astrologerstudio.com/contact) · [Privacy](https://app.astrologerstudio.com/legal?tab=privacy) · [Terms](https://app.astrologerstudio.com/legal?tab=terms)
