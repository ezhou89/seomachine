# CLAUDE.md - SEO Machine Development Guide

This document provides essential context for AI assistants working on the SEO Machine codebase.

## Project Overview

SEO Machine is a Claude Code workspace for creating long-form, SEO-optimized blog content. It combines Claude AI capabilities with Python-based SEO analysis modules and real-time data integrations (Google Analytics 4, Google Search Console, DataForSEO).

**Key Characteristics:**
- Built on Claude Code architecture with custom commands and agents
- Python backend for data analysis (12 modules)
- Markdown-driven configuration system
- File-based content workflow (no traditional database)

## Directory Structure

```
seomachine/
├── .claude/
│   ├── agents/                    # Specialized analysis agents (7 files)
│   │   ├── content-analyzer.md    # Comprehensive data-driven analysis
│   │   ├── seo-optimizer.md       # On-page SEO recommendations
│   │   ├── meta-creator.md        # Meta title/description generation
│   │   ├── internal-linker.md     # Strategic internal linking
│   │   ├── keyword-mapper.md      # Keyword placement analysis
│   │   ├── editor.md              # Humanity scoring & editing
│   │   └── performance.md         # Analytics-based prioritization
│   └── commands/                  # Custom workflow commands (7 files)
│       ├── research.md            # Keyword & competitive research
│       ├── write.md               # Content creation
│       ├── rewrite.md             # Content updates
│       ├── analyze-existing.md    # Existing post analysis
│       ├── optimize.md            # Final SEO polish
│       ├── performance-review.md  # Analytics-based prioritization
│       └── scrub.md               # AI watermark removal
│
├── data_sources/
│   ├── modules/                   # Python integration modules (10 files)
│   │   ├── keyword_analyzer.py    # Keyword density/clustering (600 lines)
│   │   ├── search_intent_analyzer.py  # Intent classification (375 lines)
│   │   ├── seo_quality_rater.py   # SEO scoring 0-100 (450+ lines)
│   │   ├── readability_scorer.py  # Flesch/readability metrics (400+ lines)
│   │   ├── content_length_comparator.py  # SERP length analysis (330 lines)
│   │   ├── content_scrubber.py    # Remove AI watermarks (170 lines)
│   │   ├── google_analytics.py    # GA4 integration
│   │   ├── google_search_console.py  # GSC integration
│   │   ├── dataforseo.py          # DataForSEO API client
│   │   └── data_aggregator.py     # Multi-source data combining
│   ├── config/                    # API credentials (.env, not in git)
│   ├── cache/                     # Cached API responses (diskcache, 24h TTL)
│   └── requirements.txt           # Python dependencies
│
├── context/                       # Company-specific configuration (templates)
│   ├── brand-voice.md             # Brand voice & messaging
│   ├── style-guide.md             # Writing style conventions
│   ├── seo-guidelines.md          # SEO requirements
│   ├── target-keywords.md         # Keyword research by topic cluster
│   ├── internal-links-map.md      # Key pages for internal linking
│   ├── competitor-analysis.md     # Competitive intelligence
│   ├── features.md                # Product/service features
│   └── writing-examples.md        # Exemplary blog posts
│
├── topics/                        # Raw topic ideas (user-created)
├── research/                      # Research briefs & analysis reports
├── drafts/                        # Work-in-progress articles
├── published/                     # Final versions ready to publish
├── rewrites/                      # Updated existing content
└── output/                        # Generated content artifacts
```

## Technology Stack

**Python Dependencies** (via `data_sources/requirements.txt`):
- **Google APIs**: google-analytics-data, google-auth-oauthlib, google-api-python-client
- **HTTP**: requests, urllib3, aiohttp
- **Data Processing**: pandas, numpy, orjson
- **NLP/Text Analysis**: textstat, nltk
- **Machine Learning**: scikit-learn (for topic clustering)
- **Web Scraping**: beautifulsoup4, lxml
- **Caching**: diskcache
- **Configuration**: python-dotenv

## Key Commands

| Command | Purpose | Output Location |
|---------|---------|-----------------|
| `/research [topic]` | Keyword & competitive research | `research/brief-[topic]-[date].md` |
| `/write [topic]` | Create SEO article (2000-3000+ words) | `drafts/[topic]-[date].md` |
| `/rewrite [topic]` | Update existing content | `rewrites/[topic]-rewrite-[date].md` |
| `/analyze-existing [URL]` | Analyze existing posts | `research/analysis-[topic]-[date].md` |
| `/optimize [file]` | Final SEO optimization pass | `drafts/optimization-report-[date].md` |
| `/performance-review` | Analytics-based prioritization | Performance report |
| `/scrub` | Remove AI watermarks | Cleaned content |

## Python Module Quick Reference

### Keyword Analyzer (`keyword_analyzer.py`)
```python
from data_sources.modules.keyword_analyzer import KeywordAnalyzer
analyzer = KeywordAnalyzer()
result = analyzer.analyze(content, primary_keyword)
# Returns: word_count, density, critical_placements, topic_clusters, lsi_keywords
```

**Density Thresholds:**
- Optimal: 1-2% density
- Keyword stuffing risk: >2.5% MEDIUM, >3.0% HIGH

### Search Intent Analyzer (`search_intent_analyzer.py`)
```python
from data_sources.modules.search_intent_analyzer import SearchIntentAnalyzer
analyzer = SearchIntentAnalyzer()
result = analyzer.analyze(keyword, content=None, serp_features=None)
# Returns: primary_intent (informational/navigational/transactional/commercial)
```

### SEO Quality Rater (`seo_quality_rater.py`)
```python
from data_sources.modules.seo_quality_rater import SEOQualityRater
rater = SEOQualityRater(guidelines)  # Optional custom guidelines
result = rater.rate(content, meta_title, meta_description, primary_keyword)
# Returns: 0-100 score with category breakdowns
```

### Readability Scorer (`readability_scorer.py`)
```python
from data_sources.modules.readability_scorer import ReadabilityScorer
scorer = ReadabilityScorer()
result = scorer.score(content)
# Returns: Flesch Reading Ease, grade level, sentence/paragraph analysis
```

### Content Scrubber (`content_scrubber.py`)
```python
from data_sources.modules.content_scrubber import ContentScrubber
scrubber = ContentScrubber()
cleaned, stats = scrubber.scrub(content)
# Removes: Unicode watermarks, em-dashes, zero-width chars
```

## Code Conventions

### Python Style
- **Classes**: PascalCase (`KeywordAnalyzer`)
- **Methods/Functions**: snake_case (`analyze_keyword`)
- **Constants**: UPPER_SNAKE_CASE (`WATERMARK_CHARS`)
- **Private methods**: Leading underscore (`_private_method`)
- **Type hints**: Required on all public methods
- **Error handling**: Try/except with graceful degradation (return empty dict/None)

### File Naming
- **Content files**: `{topic-slug}-{YYYY-MM-DD}.md`
- **Python modules**: `descriptive_name.py`
- **Command/Agent files**: `descriptive-name.md`

### Data Structure Patterns
```python
# Standard analysis result format
{
    'metadata': {},           # Input information
    'analysis': {},           # Detailed analysis data
    'score': 0-100,          # Numeric rating
    'recommendations': [],   # Actionable items
    'status': 'string'       # Human-readable status
}
```

### Markdown Conventions
- **Command files**: H1 command name, Usage section, Process steps, Output section
- **Agent files**: Core Mission, Analysis Modules, Analysis Process, Output Format
- **Context files**: Templates with `[BRACKETED]` placeholders

## SEO Guidelines (Default Values)

| Metric | Target |
|--------|--------|
| Word count | 2,000-3,000 words |
| Primary keyword density | 1-2% |
| Meta title | 50-60 characters |
| Meta description | 150-160 characters |
| H2 sections | 4-7 |
| Internal links | 3-5 (minimum 3) |
| External links | 2-3 (minimum 2) |
| Reading level | 8th-10th grade (Flesch-Kincaid) |
| Sentence length | 15-20 words average |
| Passive voice | <20% |

## Critical Keyword Placements
1. H1 heading (exactly one)
2. First 100 words
3. 2-3 H2 subheadings
4. Conclusion paragraph
5. Meta title
6. Meta description
7. URL slug

## Development Workflow

### Setup
```bash
# Install Python dependencies
pip install -r data_sources/requirements.txt

# Configure environment (optional for analytics)
cp .env.example data_sources/config/.env
# Edit with GA4, GSC, DataForSEO credentials
```

### Testing
```bash
# Test DataForSEO connection
python test_dataforseo.py

# Quick wins analysis
python research_quick_wins.py

# Module-level testing (each module has __main__ example)
python -m data_sources.modules.keyword_analyzer
```

### Content Creation Workflow
1. Add topic to `topics/`
2. `/research [topic]` - generates research brief
3. Review brief in `research/`
4. `/write [topic]` - creates draft with auto-triggered agents
5. Review agent feedback
6. Make improvements
7. `/optimize drafts/[file]` - final polish
8. Move to `published/` when ready

## Environment Variables

```bash
# Google Analytics 4
GA4_PROPERTY_ID=your_property_id
GA4_CREDENTIALS_PATH=./credentials/ga4-credentials.json

# Google Search Console
GSC_SITE_URL=https://yoursite.com/
GSC_CREDENTIALS_PATH=./credentials/gsc-credentials.json

# DataForSEO
DATAFORSEO_LOGIN=your_email@example.com
DATAFORSEO_PASSWORD=your_api_password

# Optional
BLOG_PATH=/blog/
COMPANY_NAME=Your Company
COMPANY_DOMAIN=yoursite.com
TARGET_INDUSTRY=your-industry
CACHE_TTL_HOURS=24
```

## Important Implementation Notes

### Content Processing
- All text processing is case-insensitive by default
- Word count excludes markdown syntax
- Stop words are handled separately from content analysis
- Caching uses diskcache with 24-hour default TTL

### Keyword Matching
- Primary keyword: exact phrase match
- Variations: word order flexibility (e.g., "podcast hosting" matches "hosting podcast")
- LSI keywords: top 15 semantically related terms discovered via TF-IDF

### Content Scrubbing
The `content_scrubber.py` module removes AI-generated content markers:
- Unicode watermark characters (zero-width spaces, byte order marks)
- Em-dashes replaced with contextually appropriate punctuation
- Format-control characters (21 specific Unicode chars)

## Common Tasks for AI Assistants

### Adding a New Analysis Module
1. Create Python file in `data_sources/modules/`
2. Follow class-based pattern with type hints
3. Add `__main__` block for testing
4. Update `data_sources/requirements.txt` if new dependencies
5. Document in this file and README.md

### Modifying SEO Guidelines
1. Edit `context/seo-guidelines.md` for user-facing changes
2. Update default values in `seo_quality_rater.py` for scoring changes
3. Ensure keyword_analyzer.py thresholds align

### Adding a New Command
1. Create markdown file in `.claude/commands/`
2. Follow structure: H1, Usage, What This Command Does, Process, Output
3. Document in README.md

### Adding a New Agent
1. Create markdown file in `.claude/agents/`
2. Follow structure: Core Mission, Analysis Modules, Analysis Process, Output Format
3. Reference from relevant commands that should trigger it

## Files to Never Commit
- `data_sources/config/.env` (API credentials)
- `data_sources/config/*.json` (Google API credentials)
- `data_sources/cache/` (cached responses)
- Any file containing API keys or passwords

## Quick Debugging

### Module not found
```bash
# Ensure you're in project root
cd seomachine
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
```

### API authentication failing
- Check `.env` file exists in `data_sources/config/`
- Verify credential JSON files are in correct location
- Test with `python test_dataforseo.py`

### Content analysis returning empty
- Verify content is valid markdown
- Check for minimum word count (most modules require 100+ words)
- Review module's error handling (most return empty dict on error)
