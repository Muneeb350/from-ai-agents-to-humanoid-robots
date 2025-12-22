# Data Model: Module 3: The AI-Robot Brain (NVIDIA Isaac)

## Documentation Entities

### Chapter Entity
- **Name**: Chapter
- **Fields**:
  - id: string (e.g., "chapter-1-isaac-sim")
  - title: string (e.g., "NVIDIA Isaac Sim and Synthetic Data Generation")
  - description: string (brief description)
  - content: markdown text
  - learning_outcomes: array of strings
  - hands_on_exercises: array of exercise objects
  - prerequisites: array of strings
  - target_duration: number (minutes)
- **Validation rules**:
  - id must follow pattern: "chapter-[number]-[topic]"
  - title and description are required
  - content must be valid markdown
  - learning_outcomes must have at least 3 items
- **Relationships**:
  - Belongs to one Module
  - Contains many Sections

### Module Entity
- **Name**: Module
- **Fields**:
  - id: string (e.g., "003-ai-robot-brain")
  - title: string (e.g., "The AI-Robot Brain (NVIDIA Isaac)")
  - description: string
  - chapters: array of Chapter references
  - target_audience: string
  - prerequisites: array of strings
  - estimated_duration: number (hours)
- **Validation rules**:
  - id must follow pattern: "00[number]-[name]"
  - title and description are required
  - must have at least 1 chapter
- **Relationships**:
  - Contains many Chapters

### Section Entity
- **Name**: Section
- **Fields**:
  - title: string
  - content: markdown text
  - section_type: enum ("concept", "example", "exercise", "best_practice")
  - difficulty_level: enum ("beginner", "intermediate", "advanced")
  - estimated_time: number (minutes)
- **Validation rules**:
  - title is required
  - content must be valid markdown
  - section_type must be one of the defined values
- **Relationships**:
  - Belongs to one Chapter

### Hands-On Exercise Entity
- **Name**: HandsOnExercise
- **Fields**:
  - objective: string
  - steps: array of step objects (with description and expected outcome)
  - required_tools: array of strings
  - estimated_duration: number (minutes)
  - difficulty_level: enum ("beginner", "intermediate", "advanced")
- **Validation rules**:
  - objective is required
  - must have at least 1 step
  - estimated_duration must be positive
- **Relationships**:
  - Belongs to one Chapter

## Navigation Entities

### Navigation Item Entity
- **Name**: NavigationItem
- **Fields**:
  - label: string (display name)
  - path: string (URL path)
  - type: enum ("category", "document", "link")
  - children: array of NavigationItem references
  - sidebar_id: string (reference to sidebar)
- **Validation rules**:
  - label is required
  - path must be valid URL format
  - type must be one of the defined values
- **Relationships**:
  - Belongs to one Sidebar

### Sidebar Entity
- **Name**: Sidebar
- **Fields**:
  - id: string (unique identifier)
  - label: string (sidebar name)
  - items: array of NavigationItem references
- **Validation rules**:
  - id must be unique
  - label is required
  - must have at least 1 item
- **Relationships**:
  - Contains many NavigationItems

## Configuration Entities

### Docusaurus Config Entity
- **Name**: DocusaurusConfig
- **Fields**:
  - title: string (site title)
  - tagline: string (site tagline)
  - url: string (production URL)
  - baseUrl: string (base path)
  - favicon: string (favicon path)
  - themeConfig: object (theme configuration)
- **Validation rules**:
  - title and tagline are required
  - url must be valid URL format
  - baseUrl must start with "/"
- **Relationships**:
  - References many Sidebars

## Learning Outcome Entity
- **Name**: LearningOutcome
- **Fields**:
  - id: string (unique identifier)
  - description: string (what the learner will be able to do)
  - module_id: string (reference to Module)
  - chapter_id: string (reference to Chapter)
  - measurable: boolean (can it be assessed)
- **Validation rules**:
  - description is required and specific
  - measurable should be true
- **Relationships**:
  - Belongs to one Module and one Chapter