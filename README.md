# Astrologer Studio for Claude

Read your birth chart, compare two charts in synastry or follow a planet across your natal Moon. [Astrologer Studio](https://www.astrologerstudio.com) calculates the positions using your chart settings. Ask Claude to explain what you’re seeing, from a single placement to a year of transits.

[Open in Claude](https://claude.ai/plugins/id/3dc4e807-b4d2-4792-92dd-bc3235e4536f%40anthropic-plugin-directory) · [Connect your account](#connect-your-studio-account) · [Claude Code](#claude-code) · By [Giacomo Battaglia](https://github.com/g-battaglia)

**First time here?** Connect your Studio account and ask “Where is the Moon over Rome right now? Include the local time.” You don’t need a saved chart, an API key or a server URL.

## Six ways to use Studio

| Skill | Try asking Claude |
| --- | --- |
| **Current sky** | “When are the next new and full moons? Give me the times in Tokyo.” |
| **Natal chart** | “Help me choose a saved person. Where are their Sun, Moon and Ascendant?” |
| **Synastry** | “Compare two people from my library. Which three aspects are closest to exact?” |
| **Transits** | “Which planets come closest to an exact aspect to my natal Moon next month?” |
| **Solar and lunar returns** | “Calculate my next solar return for London. How do the houses change if I’m in Rome?” |
| **Astrologer Studio library** | “Find my saved sky chart. What has changed since I calculated it?” |

## What a comparison looks like

Choose two saved subjects. Studio calculates their synastry. Ask Claude to rank the contacts by orb, identify whose planet is whose and explain one aspect at a time.

![Albert Einstein and Marie Curie in a two-ring synastry chart in Astrologer Studio](https://raw.githubusercontent.com/kerykeion-labs/astrologer-studio-claude/v0.4.0/media/synastry.webp)

*The synastry wheel in the Studio web app. Claude shows the calculated results and a link to the chart when available.*

For example, here are the closest contacts between two fictional subjects, Mira and Leo:

| Mira’s point | Aspect | Leo’s point | Orb |
| --- | --- | --- | ---: |
| Sun | Trine | Mercury | 0.025° |
| Neptune | Conjunction | Saturn | 0.028° |
| Mars | Trine | Jupiter | 0.043° |

Try a follow-up: “Explain the Sun–Mercury trine. What would be different if the planets were reversed?”

The **orb** tells you how far an aspect is from exact. For example, a trine is exactly 120°. If Mira’s Venus and Leo’s Mars are 119°40′ apart, the orb is 0°20′. That measures the angle, not compatibility. Ask Claude to explain the aspect separately from the calculated result.

For transits, the closest point in the requested period may fall on the first or last day. That doesn’t necessarily mean the aspect became exact during that period.

## Connect your Studio account

1. Open [Astrologer Studio in Claude](https://claude.ai/plugins/id/3dc4e807-b4d2-4792-92dd-bc3235e4536f%40anthropic-plugin-directory) and choose **Add** if it isn’t installed. The plugin includes the connector and all six skills.
2. Choose **Finish setup → Add…** or **Connect** beside `astrologer-studio`. If it already says **Connected**, skip to step 4.
3. Claude may show **Add custom connector**. The plugin supplies `https://api.astrologerstudio.com/api/v1/mcp` automatically. Check the address, review the notice, then choose **Continue** if you agree. Sign in to Studio and authorize only the permissions you need. Don’t paste credentials into chat or add a second connector.
4. In a new chat, try “Show the Moon over Greenwich right now.” This checks sky access without reading saved subjects.

**Not connected** means Claude still needs account authorization. It doesn’t mean the server address is missing. If the sign-in window doesn’t appear, allow pop-ups for Claude and retry **Connect**.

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
| Synastry, composite charts, transit timelines or returns | `subjects:read` and `charts:calculate:advanced` |
| Open a saved calculation | `charts:read` |

Claude sends calculation requests to `api.astrologerstudio.com`. Reading or comparing charts doesn’t require write access or private notes. Saving a calculation requires `charts:write` and, for personal charts, `subjects:read`. You can manage or revoke access in Studio Settings.

Astrological interpretation is for entertainment. The calculated angles and dates aren’t predictions or a basis for decisions about people.

[Studio for ChatGPT](https://github.com/kerykeion-labs/astrologer-studio-chatgpt) · [Support](https://app.astrologerstudio.com/contact) · [Privacy](https://app.astrologerstudio.com/legal?tab=privacy) · [Terms](https://app.astrologerstudio.com/legal?tab=terms)
