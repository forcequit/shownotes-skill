# 🚀 Quick Installation Guide

## For GitHub Distribution

### Step 1: Create Your Repository

1. Create a new repository on GitHub (e.g., `shownotes-skill`)
2. Clone this distribution folder to your local machine
3. Initialize git and push:

```bash
cd shownotes-distribution
git init
git add .
git commit -m "Initial commit: Shownotes skill v1.0.0"
git remote add origin https://github.com/forcequit/shownotes-skill.git
git push -u origin main
```

### Step 2: Update README with Your Info

Edit these files and replace placeholders:
- `README.md` - Replace `forcequit` and `Cooper`
- `marketplace.json` - Update author info and repository URLs
- `LICENSE` - Add your name and year

### Step 3: Create a Release (Optional)

1. Go to your GitHub repository
2. Click "Releases" → "Create a new release"
3. Tag version: `v1.0.0`
4. Upload the `shownotes.skill` file as a release asset
5. Publish release

---

## Installation Methods

### Method 1: Claude Code Plugin (Recommended)

Users can install your skill with:

```bash
# Add your repo as a marketplace
/plugin marketplace add forcequit/shownotes-skill

# Install the skill
/plugin install shownotes@shownotes-skill
```

### Method 2: Manual Installation (Claude Code)

```bash
# Clone the repository
git clone https://github.com/forcequit/shownotes-skill.git

# Install as plugin
/plugin add /path/to/shownotes-skill/shownotes
```

### Method 3: Personal Skills Directory

```bash
# Copy to personal skills folder
cp -r shownotes ~/.claude/skills/
```

### Method 4: Project Skills (Team Sharing)

```bash
# In your project directory
mkdir -p .claude/skills
cp -r shownotes .claude/skills/

# Commit to version control
git add .claude/skills/shownotes
git commit -m "Add shownotes skill"
```

### Method 5: Download .skill File

Users can download `shownotes.skill` from your releases and:
- Import it in Claude.ai (Skills settings)
- Extract and use in Claude Code

---

## Network Configuration

**IMPORTANT:** Users must configure network access:

### For Claude Code

Edit `~/.claude/config.yaml` to include:

```yaml
network:
  enabled: true
  allowedDomains:
    - plugins.shownotes.io
```

### For Claude.ai

Network settings are configured through the web interface settings menu.

---

## Submitting to Community Marketplaces

### 1. SkillsMP.com

Visit [SkillsMP.com](https://skillsmp.com/) and submit your repository URL.
Their scraper will automatically index your skill within 24 hours.

### 2. Awesome Claude Skills

Submit a PR to [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills):

```markdown
- [shownotes](https://github.com/forcequit/shownotes-skill) - Extract transcripts from podcasts and YouTube, create show notes
```

### 3. Claude Skills Market

Visit [ClaudeSkillsMarket.com](https://claudeskillsmarket.com/) and submit your skill.

---

## File Structure Explanation

```
shownotes-distribution/
├── README.md              # Main documentation
├── EXAMPLES.md            # Detailed usage examples
├── LICENSE                # Apache 2.0 license
├── marketplace.json       # Plugin marketplace metadata
├── .gitignore            # Git ignore rules
├── INSTALL.md            # This file
├── shownotes.skill       # Packaged skill file (for releases)
└── shownotes/            # Source skill directory
    ├── SKILL.md          # Main skill instructions
    ├── scripts/
    │   └── shownotes_api.py
    └── references/
        └── api_reference.md
```

---

## Testing Your Skill

### Local Testing

```bash
# Install locally
/plugin add /path/to/shownotes-distribution/shownotes

# Test with a query
> Find me the latest Lex Fridman podcast

# Check if skill loaded
> /skills list
```

### Verify Installation

The skill should appear when you:
1. List available skills: `/skills list`
2. Mention podcasts or transcripts in conversation
3. Check Claude's chain of thought (it should mention loading shownotes skill)

---

## Troubleshooting

### Skill Not Loading

1. Check SKILL.md has valid YAML frontmatter
2. Verify `name` and `description` fields exist
3. Ensure directory structure is correct

### Network Errors

1. Verify `plugins.shownotes.io` is in allowed domains
2. Test connection: `curl https://plugins.shownotes.io/apple.php?q=test`
3. Check Claude Code network configuration

### API Errors

1. Ensure Python requests library is installed: `pip install requests`
2. Check script has execute permissions
3. Verify API endpoints are accessible

---

## Next Steps

1. ✅ Update placeholders in files
2. ✅ Test locally
3. ✅ Create GitHub repository
4. ✅ Push to GitHub
5. ✅ Create release with .skill file
6. ✅ Submit to community marketplaces
7. ✅ Share on social media!

---

## Support

- 📖 [Full Documentation](README.md)
- 💬 [Usage Examples](EXAMPLES.md)
- 🐛 [Report Issues](https://github.com/forcequit/shownotes-skill/issues)
- 💡 [Discussions](https://github.com/forcequit/shownotes-skill/discussions)

---

**Questions?** Open an issue or discussion on GitHub!
