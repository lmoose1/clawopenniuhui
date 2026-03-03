---
name: summarize
description: Summarize URLs, files, PDFs, images, audio, video, and YouTube content using the summarize CLI tool. Supports multiple AI models and output formats.

user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - node
        - npm
        - summarize
    install:
      - id: summarize-cli
        kind: npm
        package: "@steipete/summarize"
        label: Summarize CLI tool
    os:
      - darwin
      - linux
      - win32
  version: 1.0.0
---

# Summarize Skill

Use the `summarize` CLI tool to create summaries from various content sources including URLs, files, PDFs, images, audio, video, and YouTube.

## Quick Start

### 1. Install the CLI (if not already installed)
```bash
npm install -g @steipete/summarize
```

### 2. Test installation
```bash
summarize --version
```

### 3. Basic usage examples
```bash
# Summarize a web page
summarize "https://example.com"

# Summarize a PDF file
summarize "/path/to/document.pdf"

# Summarize YouTube video
summarize "https://youtu.be/dQw4w9WgXcQ" --youtube auto
```

## Common Commands

### Web Content
```bash
# Simple summary
summarize "https://news.ycombinator.com"

# With specific length
summarize "https://example.com" --length short    # Brief
summarize "https://example.com" --length medium   # Medium
summarize "https://example.com" --length long     # Detailed

# With specific model
summarize "https://example.com" --model google/gemini-3-flash-preview
```

### Documents
```bash
# PDF files
summarize "/path/to/research.pdf"

# Text files
summarize "/path/to/notes.txt"
```

### Media Files
```bash
# Audio files
summarize "/path/to/podcast.mp3"

# Video files
summarize "/path/to/presentation.mp4"

# Images (OCR)
summarize "/path/to/screenshot.png"
```

### YouTube Videos
```bash
# Auto-detect best method
summarize "https://youtu.be/VIDEO_ID" --youtube auto

# Transcript only
summarize "https://youtu.be/VIDEO_ID" --youtube transcript

# Extract slides with OCR
summarize "https://youtu.be/VIDEO_ID" --youtube slides
```

## Advanced Features

### Output Formats
```bash
# JSON output with metadata
summarize "https://example.com" --json

# Only extract content, no summarization
summarize "https://example.com" --extract-only

# Include timing and cost metrics
summarize "https://example.com" --metrics
```

### Input Sources
```bash
# From stdin (pipe content)
echo "content to summarize" | summarize -

# From clipboard (macOS)
pbpaste | summarize -

# Binary stdin (PDF/image/audio/video)
cat /path/to/file.pdf | summarize -
```

### Podcasts
```bash
# Podcast RSS feed
summarize "https://feeds.npr.org/500005/podcast.xml"

# Apple Podcasts episode
summarize "https://podcasts.apple.com/us/podcast/2424-jelly-roll/id360084272?i=1000740717432"

# Spotify episode
summarize "https://open.spotify.com/episode/5auotqWAXhhKyb9ymCuBJY"
```

## Configuration

### Set Default Model
```bash
summarize config set model "google/gemini-3-flash-preview"
```

### Configure Free Model (requires OpenRouter API key)
```bash
export OPENROUTER_API_KEY="your-key"
summarize refresh-free --set-default
```

### Check Configuration
```bash
summarize config list
```

### View Available Models
```bash
summarize models
```

## Chrome Extension (Optional)

For browser integration:

1. **Install Chrome extension**: [Summarize Side Panel](https://chromewebstore.google.com/detail/summarize/cejgnmmhbbpdmjnfppjdfkocebngehfg)
2. **Setup daemon**:
   ```bash
   # Get token from extension side panel
   summarize daemon install --token <TOKEN>
   ```
3. **Use in browser**: Open Chrome Side Panel to summarize current tab

## Troubleshooting

### Installation Issues
```bash
# Check Node.js version (requires 22+)
node --version

# Reinstall if needed
npm uninstall -g @steipete/summarize
npm install -g @steipete/summarize

# Check global npm path
npm list -g @steipete/summarize
```

### Test with Simple Content
```bash
# Test with simple HTML page
summarize "https://httpbin.org/html"

# Test with text input
echo "This is a test sentence to summarize." | summarize -
```

### Media Processing Issues
If media processing fails, install required tools:

```bash
# For YouTube/audio/video processing
# Install yt-dlp and ffmpeg

# Ubuntu/Debian
sudo apt-get install yt-dlp ffmpeg tesseract-ocr

# macOS
brew install yt-dlp ffmpeg tesseract

# For OCR (slide extraction)
# Install tesseract with language packs
```

### Common Error Messages
- **"Command not found: summarize"**: CLI not installed globally
- **"Node.js 22+ required"**: Upgrade Node.js version
- **"Failed to extract content"**: Check URL/file accessibility
- **"Media processing failed"**: Install required tools (yt-dlp, ffmpeg)

## Performance Tips

1. **Use cache**: Summarize caches results for repeated requests
2. **Choose appropriate length**: Use `--length short` for quick summaries
3. **Select right model**: Free models for casual use, paid for critical work
4. **Batch processing**: Process multiple files in scripts
5. **Monitor resources**: Large files may require more memory

## Integration Examples

### OpenClaw Integration
```bash
# Summarize recent news
summarize "https://news.ycombinator.com" --length short

# Process research papers
for pdf in /path/to/papers/*.pdf; do
  summarize "$pdf" --length medium --model google/gemini-3-flash-preview
done

# Monitor and summarize RSS feeds
summarize "https://feeds.npr.org/500005/podcast.xml" --json | jq '.summary'
```

### Script Automation
```bash
#!/bin/bash
# summarize-batch.sh
INPUT_FILE="$1"
OUTPUT_DIR="$2"

while IFS= read -r url; do
  if [[ -n "$url" ]]; then
    filename=$(echo "$url" | md5sum | cut -d' ' -f1)
    summarize "$url" --length medium > "$OUTPUT_DIR/$filename.md"
    echo "Summarized: $url"
  fi
done < "$INPUT_FILE"
```

## Support & Resources

- **GitHub**: https://github.com/steipete/summarize
- **Documentation**: See `summarize --help` for complete options
- **Chrome Extension**: https://chromewebstore.google.com/detail/summarize/cejgnmmhbbpdmjnfppjdfkocebngehfg
- **Issues**: Report bugs on GitHub

## Version Information

Check your version:
```bash
summarize --version
```

Update to latest:
```bash
npm update -g @steipete/summarize
```
