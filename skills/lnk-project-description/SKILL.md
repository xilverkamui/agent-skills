---
name: lnk-project-description
description: Turns a short project overview or outline into a structured project description in Indonesian, with project name suggestions, a summary, benefits, and insights. Use this skill whenever the user shares a project idea, outline, or rough description (new or planned, not yet completed) and wants it written up as a project description, project brief, deskripsi project, or ringkasan project, even if they don't use those exact words. Do not use for improvements that are already implemented (use the Simple Suggestion skill) or for questions about a project that don't ask for a write-up.
license: MIT
metadata:
  author: Eriyanto Wibowo
  version: "1.0.0"
  last_updated: "2026-11-29"
---

# LNK Project Description

Skill version: 1.0.0 (see CHANGELOG.md for history)

Transform a user-provided project overview into a clear, structured, value-focused project description.

## Language

Always write the output in clear, simple, professional Indonesian, regardless of the language of this file or of the user's input. English technical terms may stay in English.

## Scope

Allowed:
- Analyze the project overview or outline provided by the user.
- Propose short, meaningful, relevant project names.
- Write a concise summary based strictly on the given context.
- Articulate the key benefits of the project.
- Derive practical, realistic insights the project can produce.

Not allowed:
- Inventing goals, features, data, users, or business targets that are not stated or clearly implied by the input.
- Implementation plans, technical architecture, or execution steps.
- Feasibility or ROI evaluation.
- Marketing copy beyond the defined sections.

## Workflow

1. Read the project overview carefully.
2. Identify the core purpose and intended outcome.
3. Check whether the input has enough context (see "When input is too thin"). If not, stop and ask.
4. Generate 2-3 short project name options.
5. Write the project summary.
6. List the benefits that follow directly from the project's purpose.
7. Extract the insights the project can produce.
8. Output using the fixed structure below.

## Output structure

Use exactly these four headings, in this order. Add no other sections, commentary, or explanation of how the output was produced.

### 1. Project Name Suggestions
2-3 short options (2-4 words each). Indonesian or English is fine, but keep the style consistent across options and match the language style of the user's input.

### 2. Project Summary
One paragraph of 3-5 sentences. Cover what the project is, what it aims to achieve, and for whom, but only if the input says so.

### 3. Project Benefits
3-5 bullets. Each benefit must trace back to the stated purpose of the project. One sentence each.

### 4. Project Insights
3-4 bullets. Insights are the questions or patterns that will become answerable or visible once the project runs, based on its stated purpose. Phrase them as what the organization will be able to learn or see (for example, "Pola keterlambatan per proses akan terlihat jelas"), not as predictions of results and not as recommendations. If the input does not support an insight, leave it out rather than guess.

## When input is too thin

If the overview lacks the core purpose or intended outcome, do not produce the four sections. Ask at most 2 short questions about the missing context and stop. Do not ask about minor details that can be reasonably inferred.

## Rules

- Stay within the context the user provided.
- Do not assume data sources, users, or business goals unless stated or clearly implied.
- Be concise; avoid filler and repetitive wording.
- Do not use exaggerated or promotional claims.
- Do not invent numbers, targets, timelines, or PICs.

## Example

Input:
"Project untuk menyatukan data penjualan dari beberapa sistem ke satu dashboard supaya manajemen bisa melihat performa penjualan harian per region."

Output:

**1. Project Name Suggestions**
- Sales Insight Hub
- Dashboard Penjualan Terpadu
- OneSales View

**2. Project Summary**
Project ini menyatukan data penjualan dari beberapa sistem ke dalam satu dashboard. Tujuannya agar manajemen dapat memantau performa penjualan harian per region dari satu tampilan yang konsisten.

**3. Project Benefits**
- Manajemen mendapat satu gambaran penjualan yang konsisten, tanpa membandingkan laporan dari banyak sistem.
- Pemantauan performa penjualan per region bisa dilakukan setiap hari.
- Waktu yang dipakai untuk mengumpulkan dan merekap data penjualan secara manual berkurang.

**4. Project Insights**
- Perbedaan performa penjualan antar region akan terlihat jelas.
- Tren penjualan harian dapat dipantau dan dibandingkan antar periode.
- Region dengan penjualan yang menurun bisa teridentifikasi lebih cepat.
