# AI Development Workflow

## Overview

This document compares two rounds of building the same contact form feature using AI. Round 1 used a short and vague prompt, while Round 2 used a detailed prompt with project context, design requirements, technical constraints, and verification steps.

## Round 1: Vague Prompt

For the first round, I gave the AI a very simple instruction: “Build me a contact form.” The AI generated a visually appealing interface with a color scheme that I personally preferred. The overall UI looked good and had a clean visual appearance.

However, the implementation had functional problems. The Submit button did not work properly, which meant that the feature was not fully usable despite looking good. I had to identify the issue through manual review and could not rely on the generated result as complete.

This showed me that a vague prompt can produce a good-looking interface, but visual quality does not guarantee correct functionality.

## Round 2: Detailed Prompt

For the second round, I gave the AI a detailed prompt with clear context and constraints. I defined its role as an expert graphic designer, UI/UX designer, and frontend developer. I specified the required content and form fields, provided a complete color palette, and described the desired visual style.

I also specified React and Vite, required the existing project architecture to be followed, and asked the AI to inspect relevant files and explain its implementation plan before coding. I included requirements for responsiveness, accessibility, and technical structure.

Unlike Round 1, the form features worked properly in Round 2, including the Submit button. The detailed instructions gave the AI clearer expectations and produced a more reliable implementation.

## Comparison

The main difference between the two rounds was the amount of direction provided. Round 1 was faster to prompt but required more manual checking because the Submit button did not work. Round 2 required more effort when writing the prompt, but it produced a more functional and structured result.

Visually, I preferred the colors from Round 1, showing that a more detailed prompt does not automatically mean every design decision will be better. However, Round 2 was stronger in functionality and reliability.

The main AI mistake I caught was the non-functional Submit button in Round 1. This reinforced the importance of testing AI-generated code instead of assuming that generated code is correct.

Overall, this experiment showed me that effective AI-assisted development requires clear requirements, project context, verification, and human review rather than simply accepting the first generated result.
