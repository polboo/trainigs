# Training Materials Project

## Overview
Educational project for creating comprehensive training materials including text, video recordings, and audio content. Each training course has its own agenda with materials organized in numbered folders by topic.

## Project Structure

```
trainings/
├── prompts/                    # AI prompts storage
├── 01-streaming-video/         # Streaming Video training course
│   ├── metadata.md            # Course metadata and requirements
│   ├── agenda.md              # Course agenda and schedule
│   └── lessons/
│       ├── 01-image-encoding/
│       │   ├── slides.md      # Theoretical content and slides
│       │   └── exercises.md   # Practical exercises with ffmpeg
│       ├── 02-transmission-protocols/
│       ├── 03-content-protection/
│       └── 04-stream-presentation/
└── README.md                  # This file
```

## Course Status

### ✅ Completed
- **01-streaming-video**: Initial structure created
  - Course metadata and requirements
  - Comprehensive agenda
  - Lesson 1: Image Encoding Fundamentals
    - 5 detailed slides with theory and code examples
    - 5 comprehensive practical exercises using ffmpeg

### 🔄 In Progress
- Lesson 2: Transmission Protocols (HLS, MPEG-DASH)
- Lesson 3: Content Protection (PlayReady, Widevine)
- Lesson 4: Stream Presentation in Applications

## Content Standards
- **Language**: English
- **Format**: Markdown
- **Structure**: Each lesson contains 3-5 slides + practical exercises
- **Tools**: FFmpeg for video processing exercises
- **Visuals**: Diagrams, charts, and code examples included

## Getting Started
1. Navigate to the specific training folder
2. Start with `metadata.md` to understand requirements
3. Review `agenda.md` for course structure
4. Begin with Lesson 1 slides and exercises
5. Progress through each lesson sequentially

## Adding New Content
When creating new lessons or courses:
1. Follow the established folder structure
2. Include metadata for each course
3. Create both theoretical slides and practical exercises
4. Use consistent markdown formatting
5. Include code examples and visual elements where appropriate
