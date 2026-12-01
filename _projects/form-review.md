---
# ---- Homepage fields ----
title: Deciding which form fields a human should check
tag: Model evaluation · 2026
summary: Confidence analysis on a vision model reading medical forms showed text and date fields couldn't be trusted alone, so they always go to a person.
order: 3

# ---- Case study header ----
lede: A vision model can read most of a scanned medical form, but not every answer is safe to trust. I measured where its confidence scores could separate right answers from wrong ones, and routed the rest to a person.
role: AI engineer
methods: Model evaluation, confidence threshold analysis
when: 2026

layout: project
---

## Question

When can a vision model's answer on a scanned medical form be trusted without a person checking it?

## Method

The pipeline reads a 21-field form with a vision model and gives each answer a confidence score. I compared those scores against correct answers for each type of field (yes/no, checkboxes, multiple choice, scales, dates and free text) and looked for thresholds that cleanly separated right answers from wrong ones. [Add how many forms you tested on.]

## What I found

### An extra step made the model overconfident

The first version described each field before extracting the answer. That two-step process inflated the confidence scores, so I collapsed it into a single extraction step.

### Some field types can be trusted, others can't

For yes/no, checkbox and multiple-choice fields, a confidence threshold reliably separated right answers from wrong ones. For text and date fields, right and wrong answers had overlapping scores, so no threshold worked.

## What changed

Fields above their threshold are accepted automatically. Text and date fields always go to a person for review. [Add the effect: how much review time this saves, or how many errors it catches.]
