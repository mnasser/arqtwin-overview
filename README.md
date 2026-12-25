# ArqTwin: overview

**ArqTwin helps construction teams see whether a site matches its design, without leaving the office.** It links 360° site photos to the project's BIM model and tracks the progress of each building element.

Website: [arqtwin.com](https://arqtwin.com)

> This repository is documentation only. ArqTwin is a commercial product and its source code is private.

## The problem

Construction teams struggle to confirm from photos whether a site matches its design.

## What the platform does

- Pins 360° site photos to the floor plan
- Shows the real photo beside the Revit / IFC model from the same viewpoint
- Tracks the status of each building element and shows progress on a dashboard
- Produces progress reports in English and Arabic

## The AI photo check

The AI suggests a status for each element. A person always makes the final decision.

1. Each building element is cropped from the 360° site photo, using the BIM model.
2. Elements that are not in the line of sight are skipped.
3. A self-hosted vision model suggests a status, or answers "not visible".
4. If the result would change the current status, a second model checks it.
5. A person reviews and approves everything before it is published.

## What testing showed

Both versions were measured on the same synthetic test set of 72 images, which included five planted deviations.

| | First version | After the fixes |
|---|---|---|
| Accuracy | 92% | 94% |
| False alarms | 5 | 3 |
| Planted deviations caught | 5 of 5 | 5 of 5 |

The first version scored well, but a real site visit exposed a weakness: the model guessed about elements hidden by scaffolding or below the floor. Three changes followed:

1. Skip elements that cannot be seen
2. Let the model answer "not visible"
3. Add a line-of-sight check

**Limits:** the test set is small and synthetic, so these numbers do not show how accurate the check is on real sites. That is one reason a person approves every result.

**Lesson:** good test scores are not enough. AI must be able to say "I can't tell."

## How it was built

- **Frontend:** Vue
- **API:** Laravel (PHP)
- **AI:** self-hosted Qwen vision model running on Ollama
- **Process:** specifications are approved before coding, Claude writes the code, Codex reviews it first, then I review, fix and release it

## Who built it

ArqTwin was the idea of my partner, an architecture specialist, and we build it together. I developed the AI photo check with his input.

**Mohamed Nasser Mostafa**, Cairo, Egypt: [LinkedIn](https://www.linkedin.com/in/mohamed-nasser-darwiesh/)
