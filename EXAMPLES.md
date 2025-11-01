# 📚 Shownotes Skill - Usage Examples

This guide provides detailed examples of how to use the Shownotes skill with Claude.

## Table of Contents

1. [Basic Podcast Search](#basic-podcast-search)
2. [YouTube Video Transcription](#youtube-video-transcription)
3. [Creating Show Notes](#creating-show-notes)
4. [Advanced Workflows](#advanced-workflows)

---

## Basic Podcast Search

### Example 1: Search by Topic

**User:** "Find podcasts about productivity"

**What Claude does:**
1. Searches Apple Podcasts for productivity-related episodes
2. Returns 3-5 relevant episodes with:
   - Podcast name
   - Episode title
   - Release date
   - Description
   - Artwork
   - Audio playback link
3. Checks if episodes are protected
4. Offers to transcribe available episodes

**Sample Output:**
```
🎙️ Found 5 Productivity Podcast Episodes

📻 Episode: Deep Work - Cal Newport
Podcast: The Tim Ferriss Show
Released: October 15, 2024
Status: ✅ Available for transcription
[Listen] [Request Transcript]

📻 Episode: The 4-Hour Workweek Revisited  
Podcast: The Tim Ferriss Show
Released: September 28, 2024
Status: ✅ Available for transcription
[Listen] [Request Transcript]
```

### Example 2: Search by Podcast Name and Topic

**User:** "Find Lex Fridman episodes about artificial intelligence"

**Claude searches specifically within Lex Fridman Podcast for AI-related content**

### Example 3: Search Recent Episodes

**User:** "What are the latest episodes from Huberman Lab?"

**Claude fetches the most recent episodes from the specified podcast**

---

## YouTube Video Transcription

### Example 1: Direct YouTube Video

**User:** "Get the transcript for this YouTube video: https://youtube.com/watch?v=abc123xyz"

**What Claude does:**
1. Extracts the video ID from the URL
2. Calls the YouTube transcript API
3. Returns the full transcript in two chunks
4. Combines chunks for complete transcript
5. Informs user that an email summary has been sent

**Sample Output:**
```
✅ Transcript Retrieved!

I've extracted the transcript from the YouTube video. 
You'll also receive an email summary at your inbox.

The video discusses [summary of content]...

Would you like me to create professional show notes from this transcript?
```

### Example 2: Search and Transcribe

**User:** "Find the latest Andrew Huberman video about sleep and get the transcript"

**What Claude does:**
1. Searches YouTube for "Andrew Huberman sleep"
2. Returns top 3 video results
3. User selects which one
4. Extracts transcript
5. Offers to create show notes

---

## Creating Show Notes

### Example 1: Standard Show Notes

**User:** "Create show notes from this transcript"

**Claude generates:**
- Episode title and metadata
- Executive summary (TL;DR)
- Key topics covered (bulleted)
- Notable quotes (formatted)
- Key takeaways (numbered)
- Resources mentioned
- Timestamps (if available)

**Format:** Markdown file

### Example 2: Interactive HTML Show Notes

**User:** "Create an interactive HTML version of these show notes"

**Claude generates:**
- Styled HTML page with navigation
- Gradient header with metadata
- Clickable navigation menu
- Animated sections
- Responsive design
- Quote cards
- Takeaway cards with numbers
- Policy/topic tables
- Tags and categories

**Format:** Single HTML file with inline CSS and JavaScript

### Example 3: Executive Summary Only

**User:** "Give me a 2-paragraph summary of this podcast"

**Claude creates:**
- Brief overview (200-300 words)
- Key points highlighted
- Main takeaway emphasized

### Example 4: Detailed Report

**User:** "Create a comprehensive analysis of this episode with sections for each major topic"

**Claude generates:**
- Detailed section-by-section breakdown
- In-depth analysis of each topic
- Connections between concepts
- Additional context and commentary
- Multiple quotes per section
- Extended takeaways

---

## Advanced Workflows

### Workflow 1: Complete Research Pipeline

**Scenario:** Researching AI safety for a blog post

```
User: "Find podcasts about AI safety from the last 6 months"
Claude: [Searches and returns 5 episodes]

User: "Get transcripts for episodes 1, 3, and 5"
Claude: [Requests transcriptions, provides links]

User: "Create a comparative analysis document highlighting 
       different perspectives on AI safety from these three episodes"
Claude: [Generates comprehensive comparative analysis]
```

### Workflow 2: Content Repurposing

**Scenario:** Creating social media content from a podcast

```
User: "Find the latest Joe Rogan episode about fitness"
Claude: [Searches and finds episode]

User: "Get the transcript and create:
       1. 10 tweet-sized quotes
       2. A LinkedIn post summary
       3. 5 Instagram captions
       4. A YouTube description"
Claude: [Generates all requested formats]
```

### Workflow 3: Team Research

**Scenario:** Preparing for a meeting

```
User: "Find all Tim Ferriss episodes featuring [Guest Name]"
Claude: [Searches and returns matches]

User: "Create a briefing document with:
       - Guest background
       - Key topics discussed across episodes
       - Most impactful insights
       - Questions we should consider"
Claude: [Generates comprehensive briefing]
```

### Workflow 4: Learning Path

**Scenario:** Learning a new topic systematically

```
User: "I want to learn about quantum computing. Find me:
       1. Beginner-friendly podcast episodes
       2. Intermediate discussions
       3. Technical deep dives"
Claude: [Searches across difficulty levels]

User: "Get transcripts for the beginner episodes and 
       create a study guide with key concepts explained"
Claude: [Generates structured learning materials]
```

---

## Tips for Best Results

### 1. Be Specific with Search Terms
❌ "Find podcasts about science"
✅ "Find Radiolab episodes about neuroscience"

### 2. Specify Output Format Preferences
❌ "Make notes about this"
✅ "Create interactive HTML show notes with a navigation menu"

### 3. Request Specific Sections
❌ "Summarize this podcast"
✅ "Create show notes focusing on actionable advice and book recommendations"

### 4. Use Follow-up Requests
```
1. "Find episodes about X"
2. "Get transcript for episode 2"
3. "Create show notes highlighting only the guest's personal stories"
```

### 5. Batch Operations
✅ "Get transcripts for episodes 1, 3, and 5, then create a single document comparing their main arguments"

---

## Common Patterns

### Pattern 1: Discovery → Transcription → Analysis
1. Search for relevant content
2. Select and transcribe
3. Generate analysis

### Pattern 2: Direct Link → Processing
1. Provide YouTube or audio URL
2. Extract transcript
3. Create show notes

### Pattern 3: Database Search → Formatting
1. Check for existing transcripts
2. Retrieve from database
3. Format in preferred style

---

## Troubleshooting Examples

### Issue: Protected Content

**User:** "Transcribe this podcast episode"

**Claude Response:**
```
⚠️ This episode is marked as protected and cannot be transcribed.

Protected content includes copyrighted material where the podcast 
host has disabled transcription services.

Alternative options:
1. Check if this podcast is available on YouTube (different licensing)
2. Search for interviews with the same guest on other podcasts
3. Look for official transcripts on the podcast's website
```

### Issue: Network Access Required

**User:** [Skill fails to connect]

**Claude Response:**
```
🚫 Network Connection Required

This skill needs access to plugins.shownotes.io to function.

For Claude Code users:
Add this domain to your network settings in ~/.claude/config.yaml

The skill will work once network access is configured.
```

---

## Real-World Use Cases

### Content Creator
"I use this to turn podcast interviews into blog posts. I search for episodes, 
get transcripts, and Claude helps me create article outlines with pull quotes."

### Researcher
"Perfect for literature reviews. I can quickly scan transcripts of academic 
podcasts and extract methodology discussions."

### Student
"Helps me create study guides from educational podcasts. I request summaries 
with key terms highlighted and concepts explained."

### Marketer
"I research competitors by analyzing their podcast appearances, then create 
comparative positioning documents."

---

## Next Steps

- Try these examples with your own podcast searches
- Experiment with different output formats
- Combine with other Claude skills for enhanced workflows
- Share your own use cases with the community!

---

**Need Help?** Open an issue on GitHub or join the discussions!
