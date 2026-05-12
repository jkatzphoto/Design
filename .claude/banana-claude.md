# banana-claude

Installed from https://github.com/AgriciDaniel/banana-claude

Skill files: `~/.claude/skills/banana`
Cost tracking / presets: `~/.banana/`

## Usage

```
/banana generate <idea>     # Full creative pipeline
/banana edit <path> <instructions>  # Image editing
/banana chat                # Multi-turn visual session
/banana inspire [category]  # Browse prompt database
/banana batch <idea> [N]    # Generate N variations
/banana preset [list|create|show|delete]  # Manage presets
```

## MCP Setup (optional)

To enable full image generation, run:

```bash
bash ~/.claude/skills/banana/../install.sh --with-mcp YOUR_GOOGLE_AI_API_KEY
```

Get a free API key at https://aistudio.google.com
