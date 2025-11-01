# Changelog

All notable changes to the Shownotes skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-01

### Added
- Initial release of Shownotes skill
- Apple Podcasts search functionality
- YouTube video search and transcript extraction
- Audio transcription request system
- Existing transcript database access
- Professional show notes generation in Markdown format
- Interactive HTML show notes with navigation and styling
- Python API helper script (`shownotes_api.py`)
- API reference documentation
- Comprehensive README with installation instructions
- Usage examples documentation
- Apache 2.0 license
- Marketplace.json for plugin installation support

### Features
- Search Apple Podcasts by keyword, show name, or topic
- Search YouTube for podcast videos
- Extract transcripts from YouTube videos (11-character video IDs)
- Request transcription of podcast audio files
- Access previously transcribed episodes from shownotes.io database
- Automatic detection of protected content
- Email notifications for completed transcriptions
- Generate formatted show notes with:
  - Executive summaries (TL;DR)
  - Key topics with bullet points
  - Notable quotes
  - Numbered key takeaways
  - Policy position tables
  - Interactive navigation
  - Responsive design

### Technical
- Progressive disclosure: only loads when relevant to conversation
- Composable: works alongside other Claude skills
- Network requirement: plugins.shownotes.io domain access
- Python 3.7+ compatible
- Requests library dependency

### Documentation
- README.md with comprehensive setup guide
- EXAMPLES.md with detailed usage scenarios
- INSTALL.md with distribution instructions
- API reference in references/api_reference.md
- Inline documentation in SKILL.md

## [Unreleased]

### Planned Features
- Support for more podcast platforms (Spotify, Google Podcasts)
- Batch transcription requests
- Custom show notes templates
- Export to additional formats (PDF, DOCX)
- Integration with note-taking apps
- Transcript search and filtering
- Speaker identification in transcripts
- Timestamp extraction and navigation

### Under Consideration
- Real-time transcription for live streams
- Multi-language transcript support
- Audio file upload and transcription
- Podcast RSS feed integration
- Playlist/series transcription
- Collaborative show notes editing

---

## Version History

### How to Read Version Numbers

Given a version number MAJOR.MINOR.PATCH:
- MAJOR: Incompatible API changes or major feature overhauls
- MINOR: New functionality added in a backwards-compatible manner
- PATCH: Backwards-compatible bug fixes

### Contributing to Changelog

When contributing, please:
1. Add changes under [Unreleased]
2. Follow the format: `- Category: Description`
3. Categories: Added, Changed, Deprecated, Removed, Fixed, Security
4. Be concise but descriptive
5. Link to issues/PRs where applicable

---

[1.0.0]: https://github.com/forcequit/shownotes-skill/releases/tag/v1.0.0
