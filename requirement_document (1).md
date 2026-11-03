# MarketFlow Requirement Document

## 1. Project title
MarketFlow — Multimodal Marketing Workflow

## 2. Objective
Build a Google Opal workflow that accepts product and person imagery plus product details, then prepares promotional campaign assets and a short advertisement plan.

## 3. Functional requirements

### FR-01: Product image input
The workflow must allow the user to provide a product image.

### FR-02: Person photo input
The workflow must allow the user to provide a person photo.

### FR-03: Product details input
The workflow must accept a text description of the product.

### FR-04: Promotional composite image
The workflow should generate a polished image showing the person from the supplied photo naturally holding the exact product from the supplied product image. Preserve recognizable appearance and visible product design as accurately as possible.

### FR-05: Marketing text
The workflow should generate concise promotional copy grounded in the supplied product details. It must not invent product features or claims.

### FR-06: Five-second advertisement plan
The workflow should produce a five-second storyboard, captions, and a generation prompt.

### FR-07: Campaign report
The workflow should assemble available outputs into a readable campaign report and identify missing assets honestly.

## 4. Required outputs
- A composite promotional PNG image.
- Marketing copy.
- A five-second MP4 advertisement with motion and captions.
- A campaign report showing the product details and production status.

## 5. Constraints and exclusions
- Do not create a full 30-second advertisement.
- Do not automate social-media publishing.
- Do not invent product details, features, certifications, or claims.
- Do not describe a storyboard or generation prompt as a completed video.
- If the current Opal environment does not provide video generation, create the MP4 externally and document that limitation.

## 6. Acceptance criteria
- All three inputs can be supplied and passed to the correct nodes.
- The composite image visibly uses the supplied person and exact supplied product.
- The product description appears in the final report rather than an unavailable placeholder.
- Marketing copy is consistent with the product description.
- The storyboard totals five seconds and includes captions.
- The actual MP4 exists, lasts five seconds, includes motion and captions, and can be opened.
- The repository contains the required documentation and prompt files.
- The project explanation screen recording demonstrates the workflow and its verified outputs.

## 7. Current known status
The storyboard and marketing copy are prepared. The final report has shown “Product description unavailable,” indicating that the description binding needs verification. The current Opal workflow has no video-generation tool, and no MP4 has been confirmed. The composite image must be inspected to verify its content and file format.
