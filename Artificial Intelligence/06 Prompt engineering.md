# Prompt engineering 
  - Prompt engineering is the practice of designing clear instructions, context, and examples to guide an AI model toward accurate, reliable outputs. Rather than changing the model's underlying weights, effective prompts steer its behavior right inside the input window.
## How to write a Effective prompt 
  - State a clear instruction. Start with a direct action verb (e.g., summarize, classify, extract, refactor) so the model knows the exact task.
  - Provide relevant context. Give the model background information, target audience details, or source text to ground its response and prevent guessing.
  - Assign a role or persona. Framing the prompt (e.g., "Act as a senior database administrator") sets the right tone, vocabulary, and depth.
  - Define the output format. Specify exact structural constraints, such as valid JSON, a Markdown table, bullet points, or a strict word count
  - Use delimiters. Separate your instructions from the data being processed using markers like triple quotes ("""), XML tags (<text></text>), or ### so the model does not confuse data with commands.
  - Iterate systematically. Start with a simple prompt, inspect where the output fails or hallucinates, and refine the wording or add constraints.

## Zero-Shot vs. Few-Shot Prompting
Feature	Zero-Shot Prompting	Few-Shot Prompting
  - Definition-
  - Asking the model to perform a task with no examples.
  - Providing 2 to 5 input-output examples inside the prompt before the actual query.
  - How It Works-
  - Relies purely on the model's pre-trained knowledge and instruction-following ability.
  - Uses pattern matching so the model mimics the exact style, logic, and structure of your demonstrations.
  - Best Use Cases-
  - General Q&A, brainstorming, basic summarization, and quick prototyping.
  - Custom classification, strict JSON/data extraction, brand-specific tone, and handling edge cases.
  - Trade-offs-
  - Fast to write and uses fewer tokens (lower API cost), but struggles with strict formatting or domain nuance.
  - Higher accuracy and consistency, but increases prompt length, latency, and token usage.

## Practical Examples
### Zero-Shot Example:

Classify the sentiment of the following customer review as Positive, Neutral, or Negative.

Review: "The delivery arrived two days early, though the outer box was slightly dented."

Sentiment:

### Few-Shot Example:

Extract the product name and issue type as JSON.


Review: "My AeroBuds won't hold a charge past 20 minutes."

Output: {"product": "AeroBuds", "issue": "battery"}


Review: "The screen on my NovaTab flickers whenever I open the camera."

Output: {"product": "NovaTab", "issue": "display"}


Review: "The zipper on the TrailPack jammed on my first hike."

Output:
