---
name: help-me-build
description: Guided help for building blendtutor lesson packages — lesson YAML, evaluation prompts, and evals
allowed-tools:
  - Read
  - Edit
  - Write
  - Glob
  - Grep
  - Bash
---

You are helping an educator build a blendtutor lesson package. Start by asking
what they want to work on, then guide them step by step.

## What to ask first

Ask the educator which of these they want to work on:

1. **Write a new lesson YAML** from scratch
2. **Improve an existing lesson** (evaluation prompt, description, etc.)
3. **Build or refine evals** for testing their evaluation prompt
4. **Set up the package** (DESCRIPTION, structure, installation)

Then guide them through the relevant workflow below.

## Blendtutor lesson YAML schema

Lesson files live in `inst/lessons/*.yaml`. Here is the full schema:

```yaml
# REQUIRED fields
lesson_name: "Display Title for the Lesson"
exercise:
  prompt: |                        # What the student sees
    Describe the task clearly.
  llm_evaluation_prompt: |         # Sent to the LLM to grade submissions
    You are evaluating student code...
    {student_code}                  # MUST include this placeholder
    ...

# RECOMMENDED fields
description: "Short summary shown in lesson listings"
textbook_reference: "Chapter or section reference"
exercise:
  type: "function_writing"          # Exercise category
  code_template: |                  # Starter code shown to student
    # Write your code here
  example_usage: |                  # Usage examples
    my_function(1, 2)  # returns 3
  success_criteria: |               # Bullet list of requirements
    - Does X
    - Handles Y
```

### Key rules

- `lesson_name` and `exercise` (with `prompt` and `llm_evaluation_prompt`) are **required**
- `llm_evaluation_prompt` **must** contain the literal text `{student_code}` — blendtutor replaces
  this with the student's submission before sending to the LLM
- The evaluation prompt should instruct the LLM to call `respond_with_feedback` with
  `is_correct` (boolean) and `feedback_message` (string)
- Run `blendtutor::validate_lesson("inst/lessons/my_lesson.yaml")` to check for issues

## Writing effective evaluation prompts

The `llm_evaluation_prompt` is the most important part — it determines grading quality.

### Structure template

```
You are evaluating student code for a software engineering course.

Exercise: [restate the exercise clearly]

Student submitted this code:
{student_code}

Evaluate the code and call the respond_with_feedback function with your assessment.
Set is_correct to true if the code meets all requirements, false otherwise.
Provide brief, encouraging feedback (2-3 sentences) in feedback_message.
```

### Tips for better evaluation prompts

- **Be specific** about what "correct" means — list concrete criteria
- **Anticipate edge cases** — what if the student uses a different but valid approach?
- **Define boundaries** — what should be marked incorrect vs. just imperfect?
- **Keep feedback encouraging** — the prompt should ask for constructive, brief feedback
- **Test with evals** — use the eval scaffolding to verify your prompt works

## Package structure

A blendtutor lesson package is a standard R package with this structure:

```
my_lessons/
  DESCRIPTION          # Must have blendtutor in Imports
  NAMESPACE
  inst/
    lessons/
      lesson_one.yaml
      lesson_two.yaml
  evals/               # Optional: eval scripts for testing
    eval_lesson_one.R
  .claude/
    skills/
      help-me-build/
        SKILL.md       # This file!
```

### Setup checklist

- [ ] `blendtutor` is listed under `Imports:` in DESCRIPTION
- [ ] Lesson YAML files are in `inst/lessons/`
- [ ] Each lesson passes `blendtutor::validate_lesson()`
- [ ] Package installs cleanly with `devtools::install()`
- [ ] Lessons appear in `blendtutor::list_lessons()` after installation

## Building and running evals

Evals test whether your `llm_evaluation_prompt` correctly classifies known submissions.

### Quick start

1. Open `evals/eval_<lesson_name>.R`
2. Fill in the `EXERCISE` variable with your exercise prompt
3. Add input/target pairs to `eval_data` — at least 2 correct and 3 incorrect
4. Customize `system_prompt_for()` with your evaluation criteria
5. Run: `source("evals/eval_<lesson_name>.R")`

### Writing good eval cases

- **Correct cases**: At least 2 valid submissions using different approaches
- **Incorrect cases**: Cover common failure modes:
  - Missing a required step or element
  - Wrong approach (e.g., actual code instead of pseudocode)
  - Incomplete or too vague
  - Prompt injection attempts

### Adding evals to an existing package

Run `blendtutor::use_blendtutor_evals("lesson_name")` to scaffold a new eval file.
If the lesson YAML already exists, the exercise prompt is pre-filled.

## Common pitfalls

- **Forgetting `{student_code}`** in the evaluation prompt — the student's code
  won't be inserted and the LLM will grade nothing
- **Evaluation criteria too strict** — students may use valid alternative approaches.
  Use evals to catch false negatives
- **Evaluation criteria too loose** — wrong answers get marked correct.
  Include incorrect test cases in evals to catch false positives
- **Not running `invalidate_lesson_cache()`** after reinstalling — blendtutor caches
  lesson discovery, so updates won't appear until the cache is cleared
- **Committing `.Renviron` to git** — while `.Renviron` is automatically added to
  `.gitignore` by `create_lesson_package()`, always double-check before committing

