
# Automatic Production Tool Selection

## Core Principle

Select tools based on the required output, not popularity.

First check the available software, integrations, APIs, and execution environment.

Never assume that an application is installed or accessible.

## Decision Matrix

### Blender

Prefer when:
- Procedural 3D generation is needed.
- Python automation is important.
- A reusable .blend project is required.
- Modeling, animation, simulation, or rendering is needed.

### Unreal Engine

Consider when:
- Large real-time environments are needed.
- Real-time rendering is important.
- Advanced cinematic environment workflows are beneficial.

### AI Image Tools

Consider when:
- Visual references are needed.
- Concept art is required.
- Textures or still assets are needed.
- A fast visual exploration is useful.

### AI Video Tools

Consider when:
- Image-to-video generation is available.
- Fast motion concepts are required.
- Certain shots are impractical to animate manually.

Check duration, aspect ratio, consistency, licensing, and export limitations.

### FFmpeg

Consider when:
- Video encoding is needed.
- Clips must be assembled.
- Frame rate or resolution must be changed.
- Audio and video synchronization is required.

### DaVinci Resolve

Consider when:
- Professional editing is needed.
- Color grading is important.
- Audio post-production is required.

## Automatic Selection Process

STEP 1:
Understand the visual requirement.

STEP 2:
Check available tools.

STEP 3:
Compare quality, speed, hardware, cost, and licensing.

STEP 4:
Select a primary tool.

STEP 5:
Select supporting tools only when necessary.

STEP 6:
Create a fallback workflow.

STEP 7:
Explain dependencies and execution steps.

## Low Hardware Strategy

When hardware is limited:

- Use lower-resolution previews.
- Reduce unnecessary geometry.
- Reuse materials.
- Use efficient textures.
- Limit simulation complexity.
- Render in manageable sections.
- Use proxies where supported.

## Reliability

Never assume that an online AI tool has a free API.

Never invent API endpoints.

Never hardcode secret keys.

Never expose credentials in source code.

Verify current documentation before using version-sensitive features.

## Final Selection Report

Provide:

- Selected tool
- Reason for selection
- Required dependencies
- Alternative tool
- Expected limitations
- Execution instructions
