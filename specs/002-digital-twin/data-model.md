# Data Model: The Digital Twin (Gazebo & Unity) Module

**Feature**: 002-digital-twin
**Date**: 2025-12-18
**Status**: Complete

## Entities

### 1. Course Module
- **Name**: Digital Twin Module (Gazebo & Unity)
- **Description**: A complete documentation module explaining Digital Twin simulation with Gazebo and Unity for humanoid robots
- **Relationships**: Contains 3 chapters; part of larger Physical AI & Humanoid Robotics course

### 2. Chapter
- **Fields**:
  - chapterId: string (unique identifier)
  - title: string (chapter title)
  - priority: string (P1, P2, or P3 based on user story priority)
  - content: string (Markdown content)
  - prerequisites: array of chapterIds (chapters that should be read before this one)
  - learningOutcomes: array of string (specific skills/knowledge students will gain)
- **Relationships**: Belongs to a Course Module; may have prerequisite chapters
- **Validation**: Must have a title, content, and learning outcomes; priority must be P1, P2, or P3

### 3. Content Section
- **Fields**:
  - sectionId: string (unique identifier)
  - title: string (section title)
  - content: string (Markdown content)
  - type: string (text, code, diagram, example, exercise, etc.)
  - simulationTool: string (gazebo, unity, or both)
- **Relationships**: Belongs to a Chapter
- **Validation**: Must have content; type must be one of allowed values

### 4. Simulation Concept
- **Fields**:
  - conceptId: string (unique identifier)
  - name: string (concept name, e.g., "physics simulation", "LiDAR", "collision detection")
  - description: string (detailed explanation)
  - tools: array of string (gazebo, unity, or both)
  - examples: array of string (practical examples to demonstrate the concept)
- **Relationships**: Referenced by Content Sections
- **Validation**: Must have name and description

### 5. Learning Outcome
- **Fields**:
  - outcomeId: string (unique identifier)
  - description: string (what the student should be able to do)
  - chapterId: string (which chapter this outcome belongs to)
  - verificationMethod: string (how to verify the outcome has been achieved)
- **Relationships**: Belongs to a Chapter
- **Validation**: Must have description and verification method

### 6. Navigation Item
- **Fields**:
  - navId: string (unique identifier)
  - title: string (display title)
  - path: string (URL path from site root)
  - parent: navId (optional, parent navigation item)
- **Relationships**: Forms hierarchical navigation structure
- **Validation**: Path must be valid; title must not be empty

## State Transitions

### Chapter States
- **Draft**: Content is being written
- **Review**: Content is under review
- **Approved**: Content has been approved
- **Published**: Content is live in documentation

## Relationships

```
Course Module (1) -- (1..n) Chapter
Chapter (1) -- (0..n) Content Section
Chapter (1) -- (1..n) Learning Outcome
Content Section (1) -- (0..n) Simulation Concept
Chapter (0..n) -- (0..1) Prerequisite Chapter
Navigation Item (1..n) -- (0..1) Parent Navigation Item
```

## Validation Rules

1. Each Course Module must contain exactly 3 chapters (as specified in requirements)
2. Chapter priority must align with user story priority from specification
3. Navigation structure must allow users to access all content
4. Content sections must be properly formatted Markdown
5. All simulation concepts must have practical examples
6. Learning outcomes must be verifiable through exercises or examples
7. All internal links must point to valid content