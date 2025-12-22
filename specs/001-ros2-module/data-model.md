# Data Model: The Robotic Nervous System (ROS 2) Module

**Feature**: 001-ros2-module
**Date**: 2025-12-18
**Status**: Complete

## Entities

### 1. Course Module
- **Name**: ROS 2 Module (The Robotic Nervous System)
- **Description**: A complete documentation module explaining ROS 2 as the nervous system of humanoid robots
- **Relationships**: Contains 3 chapters; part of larger Physical AI & Humanoid Robotics course

### 2. Chapter
- **Fields**:
  - chapterId: string (unique identifier)
  - title: string (chapter title)
  - priority: string (P1, P2, or P3 based on user story priority)
  - content: string (Markdown content)
  - prerequisites: array of chapterIds (chapters that should be read before this one)
- **Relationships**: Belongs to a Course Module; may have prerequisite chapters
- **Validation**: Must have a title and content; priority must be P1, P2, or P3

### 3. Content Section
- **Fields**:
  - sectionId: string (unique identifier)
  - title: string (section title)
  - content: string (Markdown content)
  - type: string (text, code, diagram, example, etc.)
- **Relationships**: Belongs to a Chapter
- **Validation**: Must have content; type must be one of allowed values

### 4. Navigation Item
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
Chapter (0..n) -- (0..1) Prerequisite Chapter
Navigation Item (1..n) -- (0..1) Parent Navigation Item
```

## Validation Rules

1. Each Course Module must contain exactly 3 chapters (as specified in requirements)
2. Chapter priority must align with user story priority from specification
3. Navigation structure must allow users to access all content
4. Content sections must be properly formatted Markdown
5. All internal links must point to valid content