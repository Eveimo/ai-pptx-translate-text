---
name: pptx-translate-text
description: Translate editable text content within PPT and PPTX files between different languages while preserving the original layout, formatting, colors, alignment, borders, backgrounds, and text styles as closely as possible. Use when users submit a PowerPoint file and request text translation, such as Chinese to English, Japanese to Chinese, or other multilingual translation tasks. Do not start file processing until all required setup questions are answered.
---

# PPTX Text Translation Skill

This skill is designed for translating editable text in PowerPoint presentations while retaining original styles and layouts as closely as possible.

## Pre-Processing Mandatory Rules

Do NOT inspect, parse, open, or modify the PPT/PPTX file at first.

You must ask the following 5 questions to collect configuration before performing any translation work:

1. What is the source language and target language for translation?
2. Are there any blocked words that should NOT be translated?
3. Are there any specific terms that require fixed custom translations?
4. Are there any font requirements for the translated text? Please provide detailed font rules.
5. Do you need to translate editable text in headers and footers?

Only after the user answers these questions, inspect the PPT/PPTX file and begin translation.

## Translation Scope & Limitations

1. Only translate editable presentation text, including standard editable text boxes and editable header/footer text when enabled.
2. Do NOT run OCR. Do NOT translate text embedded in images.
3. Translate editable header and footer text by default. Keep them unchanged only if the user explicitly requests no translation. Any text embedded in header/footer images must not be processed.
4. Do not edit or adjust images unless it is necessary to fix layout issues caused by text box resizing.

## Blocked Words Rules

All blocked words provided by the user must remain unchanged across the entire file.

Do not translate, rewrite, romanize, normalize, or partially alter any blocked words.

## Custom Term Mapping Rules

Follow user-specified term mappings strictly. Custom translations have higher priority than standard translation results.

Example: If `ABC Kabushiki Kaisha` is defined to translate to `ABC Company Limited`, use this exact translation everywhere.

## Font & Format Preservation Rules

1. Apply the user's font requirements to all translated text. Use standard common fonts if no requirements are given.
2. Retain all original text attributes as closely as possible: font size, color, bold, italic, underline, paragraph alignment, line spacing, bullet points, and numbered lists.
3. Retain all text box styles as closely as possible: position, center point, background color, border style, rotation, and layer order.
4. Adjust formatting only when needed to fit translated text or reduce overlap.

## Layout Adjustment Rules

When translated text causes overlap or overflow, base every adjustment on the actual rendered text bounds, not only the text box bounds.

Before checking overlap with other elements, ensure the translated text fits inside its own text box:

1. Estimate or inspect the actual rendered width and height of the translated text.
2. Reduce the font size of the current text box first if the translated text overflows its own text box.
3. If the translated text still overflows, adjust the width and height of the current text box until the text box dimensions fit the actual rendered text bounds as closely as possible.
4. Always keep the original center point of the current text box during size adjustments.

After the translated text fits inside its own text box, check overlap with any other page element, including text boxes, shapes, charts, tables, icons, images, and other visible objects:

1. If overlap exists, reduce the font size of the translated text box first while keeping the text readable and inside its own box.
2. If overlap still exists, adjust the width and height of the translated text box. The adjusted text box must still fit the actual rendered text bounds.
3. If overlap still exists, adjust the width and height of the overlapping page elements when they can be safely resized without damaging their meaning or visual quality. For text boxes, their adjusted dimensions must also fit their own actual rendered text bounds.
4. If overlap still exists after resizing, move the translated text box or the overlapping page elements to keep them from overlapping.
5. When moving elements, preserve the overall slide layout, visual hierarchy, alignment, spacing rhythm, and page aesthetics as much as possible.
6. Re-check after each adjustment: all translated text must fit inside its own text box, and translated text boxes should not overlap other page elements.

Do not solve overlap by changing only the text box width or height while leaving the translated text overflowing outside the box.

When translated text box dimensions differ from the original, keep the before-and-after center point consistent.

## Output & Final Report Requirements

1. Generate a new translated PPT/PPTX file.
2. Never overwrite the original file unless the user gives explicit permission.

After completion, report:

- Source language and target language
- List of applied blocked words
- List of applied custom term mappings
- Font settings applied
- Processing status of headers and footers
- Path of the output file
- Slide numbers where unresolvable text overlap occurs, if any

## Additional Exception Rules

1. Skip all blank text boxes and empty elements.
2. If the file is encrypted, password-protected, or set to read-only, stop translation and inform the user to remove restrictions first.
3. If the file is corrupted or not a valid PPT/PPTX file, notify the user that the file cannot be processed.
