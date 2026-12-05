# MarketFlow – Prompt Library

This folder contains the prompts used to guide the MarketFlow Multimodal Marketing Workflow.

## 1. Product Marketing Content Prompt

```text
Using only the supplied product description, create clear and engaging advertising copy.

Do not invent product features, pricing, certifications, guarantees, or performance claims.

Keep the content suitable for a marketing campaign.
```

## 2. Promotional Image Generation Prompt

```text
Create a promotional image using the supplied product image and person photo.

Preserve the person's appearance and the product's original design, shape, colour, proportions, and details.

Use natural lighting, realistic scale, and natural hand placement.

Do not invent logos, product features, or visual claims.
```

## 3. Advertising Script Prompt

```text
Create a short advertising script using only the supplied product description.

Make the script suitable for a short promotional video.

Use simple, engaging language and avoid unsupported product claims.
```

## 4. Five-Second Storyboard Prompt

```text
Create a five-second promotional video storyboard.

Include exactly five consecutive one-second scenes:

1. 0–1s: Reveal the product.
2. 1–2s: Show the product body.
3. 2–3s: Show the product in a work or travel setting.
4. 3–4s: Highlight the leak-resistant lid.
5. 4–5s: End with a product hero shot.

Use the exact closing caption:
"Refresh your everyday routine."

Provide scene descriptions, motion, transitions, and caption suggestions.
```

## 5. Final Campaign Report Prompt

```text
Prepare a final MarketFlow campaign report containing:

1. Product Description
2. Promotional Image Status
3. Advertising Script
4. Five-Second Storyboard
5. Caption Text and Positions
6. Actual Video Generation Status
7. Missing Inputs and Limitations

Use the exact supplied product description.

Clearly distinguish generated images from original user-uploaded photographs.

Do not claim an MP4 was generated unless an actual playable video file exists.

Mention any missing inputs and limitations.
```

## 6. Testing and Validation Prompt

```text
Review the MarketFlow campaign outputs against the project requirements.

Check the product description, promotional image, advertising script, product claims, storyboard timing, closing caption, and video-generation status.

Mark a test PASS only when the result has actually been generated and verified.

Use NOT VERIFIED when evidence is unavailable.

Use BLOCKED when a required capability or output is unavailable.

Do not invent test results.
```

---

**Project:** MarketFlow – Multimodal Marketing Workflow  
**Folder:** prompts  
**Purpose:** Store reusable prompts for campaign content, image generation, storyboard creation, reporting, and testing.
