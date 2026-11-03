# MarketFlow — Multimodal Marketing Workflow

## Overview
MarketFlow is a Google Opal workflow concept for preparing marketing campaign assets from a product image, a person photo, and a product description. It is designed to create a promotional composite image, marketing copy, and a structured five-second advertisement plan.

## Inputs
- **Product Image:** image of the product to promote.
- **Person Photo:** image of the adult person intended to appear holding the product.
- **Product Details:** user-provided description of the product.

## Workflow
1. Collect the three user inputs.
2. Generate a promotional composite image using the supplied product image and person photo.
3. Prepare accurate marketing text from the product details.
4. Prepare a five-second video script, storyboard, and generation prompt.
5. Assemble available outputs into a campaign report.

## Current implementation status
- Marketing copy and a five-scene storyboard have been prepared.
- The final report has previously displayed **“Product description unavailable”**, so the input binding must be checked and tested.
- The current Opal workflow does not have a video-generation tool. Therefore, the final MP4 is **not generated** and must be created using an external video tool/editor.
- The promotional image link exists in the report, but the final image should be inspected to confirm it shows the supplied person holding the exact supplied product.

## Accuracy and safety
- Use the user-provided product description as the source of truth.
- Do not invent product features, certifications, performance claims, or labels.
- Do not claim that a PNG or MP4 has been completed until the actual file has been generated and checked.
- This workflow prepares marketing materials; it does not automatically publish to social media.

## Repository contents
- `concept_guide.md` — project concept and workflow.
- `requirement_document.md` — scope, inputs, outputs, and constraints.
- `implementation_plan.md` — build and integration plan.
- `testing_plan.md` — test cases and acceptance criteria.
- `prompts/` — prompts used by the workflow.

## Final deliverables still to verify
- Composite promotional PNG.
- Five-second MP4 with motion and captions.
- Correct product description displayed in the final report.
- Project explanation screen recording.
