# Project Initialization & Rules: CDO Knowledge Video Series

## 1. Project Objective (项目目标)
将《首席数据官知识体系指南》及其相关PDF书籍拆解，制作成一套系统化、高质量的短视频系列（共5季，约52集），旨在帮助数据从业者快速掌握CDO核心知识。

## 2. Naming Conventions (命名规范)
All script files must follow this strict naming pattern:
- **Format**: `S{Season}E{Episode}_{Topic_Slug}.md`
- **Example**: `S01E01_Defining_CDO.md`
- **Slug Rules**:
  - English only.
  - Max 3 words.
  - Use underscores (`_`) as separators.
  - Focus on Nouns (Topics) or Verb-Objects (Actions).

## 3. Script Structure Standards (脚本标准)
Every video script must be formatted as a **Markdown Table** containing the following columns:
1. **Time (时间)**: Timeline marker.
2. **Module (模块)**: E.g., Hook, Core 1, Core 2, Summary.
3. **Audio/Oral (口播文案)**: The actual spoken script (A-Roll).
4. **Visual/B-Roll (画面指令)**: Specific visual descriptions, AI prompts, or animation cues.

### Structure Template:
- **Hook (开场钩子)**: 15-20s, pose a problem or counter-intuitive fact.
- **Core Content (核心内容)**: 2-3 key points, explained simply.
- **Storytelling (案例贯穿)**: Use consistent cases (e.g., "Daton Retail") where applicable.
- **Summary (金句总结)**: One memorable sentence.
- **Interaction (互动预告)**: Call to action + Next episode teaser.

## 4. Visual & Production Principles (视觉与制作原则)
- **Visual First**: No "talking heads" only. Every concept must have a visual metaphor (e.g., Data = Oil, Tech = Pipeline).
- **AI-Ready**: Visual descriptions should be detailed enough to serve as Prompts for AI image generators (Midjourney/Flux).
- **Tone**: Professional, authoritative, yet engaging and accessible.

## 5. Directory Structure (目录结构)
- `/`: Root directory (Raw Markdowns: `S1_...md`, `S2_...md`).
- `/Video_Scripts`: Finalized, storyboard-ready scripts (e.g., `S01E01_Defining_CDO.md`).
- `/Assets`: (Future) Generated images, audio files.
