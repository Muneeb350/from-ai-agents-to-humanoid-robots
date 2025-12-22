# Data Model: Module 4: Vision-Language-Action (VLA)

## Documentation Entities

### Chapter Entity
- **Name**: Chapter
- **Fields**:
  - id: string (e.g., "chapter-1-voice-processing")
  - title: string (e.g., "Voice Command Processing with OpenAI Whisper")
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
  - id: string (e.g., "004-vla")
  - title: string (e.g., "Vision-Language-Action (VLA)")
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
  - section_type: enum ("concept", "example", "exercise", "best_practice", "architecture")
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

## VLA System Entities

### VoiceCommand Entity
- **Name**: VoiceCommand
- **Fields**:
  - id: string (unique identifier)
  - text: string (the recognized text)
  - intent: string (the intended action)
  - confidence: number (0-1 confidence score)
  - timestamp: string (ISO 8601 format)
  - audio_file: string (path to audio file, optional)
- **Validation rules**:
  - text and intent are required
  - confidence must be between 0 and 1
- **Relationships**:
  - Associated with one or more ActionSequences

### ActionSequence Entity
- **Name**: ActionSequence
- **Fields**:
  - id: string (unique identifier)
  - name: string (sequence name)
  - steps: array of ActionStep objects
  - validation_status: enum ("pending", "valid", "invalid", "modified")
  - created_by: string (LLM identifier or manual)
- **Validation rules**:
  - name and steps are required
  - must have at least 1 step
- **Relationships**:
  - Belongs to one or more VoiceCommands
  - Contains many ActionSteps

### ActionStep Entity
- **Name**: ActionStep
- **Fields**:
  - action_type: string (e.g., "move_to", "grasp", "speak")
  - parameters: object (action-specific parameters)
  - ros_topic: string (ROS 2 topic for action)
  - timeout: number (seconds to wait for completion)
  - error_handling: string (how to handle failure)
- **Validation rules**:
  - action_type and ros_topic are required
  - timeout must be positive
- **Relationships**:
  - Belongs to one ActionSequence

### CognitivePlan Entity
- **Name**: CognitivePlan
- **Fields**:
  - id: string (unique identifier)
  - original_command: string (the original natural language command)
  - parsed_intent: string (parsed intent from LLM)
  - action_sequence: ActionSequence reference
  - confidence_score: number (0-1 confidence in plan correctness)
  - safety_validation: boolean (whether safety checks passed)
  - execution_context: object (environmental context for execution)
- **Validation rules**:
  - original_command, parsed_intent, and action_sequence are required
  - confidence_score must be between 0 and 1
- **Relationships**:
  - Belongs to one VoiceCommand
  - References one ActionSequence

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

## Code Example Entity
- **Name**: CodeExample
- **Fields**:
  - id: string (unique identifier)
  - title: string (example title)
  - language: string (programming language)
  - code: string (the actual code)
  - description: string (what the code demonstrates)
  - chapter_id: string (reference to Chapter)
  - execution_environment: string (where code runs)
- **Validation rules**:
  - title, language, and code are required
  - language must be a valid programming language
- **Relationships**:
  - Belongs to one Chapter