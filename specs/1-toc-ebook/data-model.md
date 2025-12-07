# Data Model: E-book Content Structure

## Chapter Entity

**Definition**: A self-contained section of the e-book covering specific aspects of Physical AI and Humanoid Robotics

**Attributes**:
- `id`: (string) Unique identifier for the chapter in format "chapter-{number}"
- `title`: (string) Chapter title
- `number`: (integer) Sequential number (1-12)
- `learning_objectives`: (array of strings) Specific learning outcomes for the chapter
- `content`: (string) Main content with clear explanations of concepts
- `visual_descriptions`: (array of strings) Descriptions of diagrams, illustrations, or visual models
- `formulas`: (array of objects) Mathematical formulas relevant to the chapter
  - `expression`: (string) Mathematical expression in LaTeX format
  - `explanation`: (string) Plain text explanation of what the formula represents
- `mini_case_study`: (string) Real-world application example demonstrating the chapter's concepts
- `summary`: (string) Concise review of key points covered in the chapter
- `prerequisites`: (array of strings) Knowledge required before reading this chapter
- `related_chapters`: (array of integers) Numbers of related chapters

**Relationships**:
- Prerequisite relationship: Each chapter (except Chapter 1) has one or more prerequisite chapters
- Sequential relationship: Chapters are ordered from 1 to 12 to build foundational knowledge

## Formula Entity

**Definition**: Mathematical representation of principles relevant to the chapter

**Attributes**:
- `id`: (string) Unique identifier for the formula
- `expression`: (string) Mathematical expression in LaTeX format
- `explanation`: (string) Plain text explanation of what the formula represents
- `chapter_id`: (string) Reference to the chapter containing this formula
- `use_case`: (string) Description of how and when to apply the formula

## Visual Element Entity

**Definition**: Diagram, illustration, or image that supports understanding of concepts

**Attributes**:
- `id`: (string) Unique identifier for the visual element
- `description`: (string) Text description of the visual element
- `chapter_id`: (string) Reference to the chapter containing this visual element
- `type`: (enum) Type of visual element: "diagram", "illustration", "image", "chart", "graph"
- `purpose`: (string) Explanation of how this visual supports understanding

## Case Study Entity

**Definition**: Real-world application example demonstrating the chapter's concepts

**Attributes**:
- `id`: (string) Unique identifier for the case study
- `title`: (string) Title of the case study
- `chapter_id`: (string) Reference to the chapter containing this case study
- `scenario`: (string) Description of the real-world situation
- `application`: (string) How the chapter's concepts apply to this scenario
- `outcomes`: (string) Results or lessons learned from the case study

## Summary Entity

**Definition**: Concise review of key points covered in the chapter

**Attributes**:
- `id`: (string) Unique identifier for the summary (same as chapter ID)
- `chapter_id`: (string) Reference to the chapter containing this summary
- `key_points`: (array of strings) Main concepts covered in the chapter
- `takeaways`: (array of strings) Key insights readers should remember
- `next_steps`: (string) Brief mention of how this connects to upcoming chapters