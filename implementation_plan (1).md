# MarketFlow Implementation Plan

## Phase 1 — Build the inputs
Create or verify these input nodes:
- `ask_user_product_image` — Product Image (image upload).
- `ask_user_person_photo` — Person Photo (image upload).
- `ask_user_product_description` — Describe Product (text input).

## Phase 2 — Generate the promotional image
Use the product image and person photo as the only image inputs for the composite-image node. Do not substitute marketing text for either image. Request a realistic composite with consistent lighting, natural hand placement, and the exact visible product design. Verify the returned image before calling it complete.

## Phase 3 — Generate marketing copy
Use the product description as the source of truth. Example prompt:
“Write concise, accurate marketing copy using only the supplied product description. Do not invent features, certifications, performance claims, or environmental claims. If the description is missing, report that it is missing.”

## Phase 4 — Prepare the advertisement
Generate:
- A five-second script.
- Five one-second storyboard beats.
- On-screen captions.
- A prompt suitable for an external video-generation tool/editor.

Do not claim the MP4 exists at this stage.

## Phase 5 — Assemble the campaign report
Connect the actual outputs to the final report node:
- `ask_user_product_description`
- `node_step_promotional_image`
- `node_step_campaign_content`
- `node_step_video_ad`

Verify node input bindings in the Opal interface; mentioning a node name in prompt text does not necessarily pass its output. The final report must show available content and explicitly label unavailable outputs.

## Phase 6 — Produce the MP4 externally
Because the current Opal workflow has no video-generation tool:
1. Select an external video-generation tool or video editor that supports a five-second output.
2. Use the approved storyboard and generation prompt.
3. Include visible motion and the required captions.
4. Export as MP4.
5. Play the exported file to verify duration, motion, caption legibility, and product consistency.

## Phase 7 — Test and document
Run the test cases in `testing_plan.md`, capture evidence, update the actual results, and record a short project explanation showing the canvas, inputs, outputs, tests, and limitations.
