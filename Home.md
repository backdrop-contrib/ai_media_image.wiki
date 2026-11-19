## AI Media Image

Generate an image from a text prompt and save it directly in Backdrop’s file library. Choose the shape and model before generating.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and AI and File. Configure a provider with an image generation model.

## Set up and try it

1. Enable a provider offering image generation at `admin/config/ai/settings`. Choose a default image model if you want the form to preselect it.
2. Grant **Generate AI Media Images** to the roles that should use the form.
3. Open the file library at `admin/content/files` and select **Generate AI Image**, or visit `file/add/ai-image`.
4. Enter a prompt, choose a model and shape, and optionally supply a base filename. Generate the image and find the saved file in the library.
5. With AI Alt enabled and configured, use the optional alt-text generation for the new image. The module saves a permanent managed file under `ai-media-images/` on the default file scheme and logs the generation.

## Provider-neutral options

Image APIs disagree on dimensions: OpenAI accepts a few fixed pixel sizes per
model, while Gemini and OpenRouter take aspect ratios. The form therefore
offers shapes (1:1, 3:2, 2:3, 16:9, 9:16) and each provider adapter maps the
shape to the closest size or ratio its API supports, using `AIImageHelper` in
the `ai` module. Provider-specific options such as DALL-E 3's quality and style
are not offered.

Responses are read with `AIImageHelper::extract()`, which handles base64,
remote HTTPS URLs and `data:` URLs, and only accepts real JPEG, PNG or WebP
data. The file extension comes from the detected image type; a custom filename
only supplies the base name.

## Permissions

- **Generate AI Media Images** (`generate ai media images`) — required for the
  form and the action link.

## Troubleshooting

- If the action link is absent, check the **Generate AI Media Images** permission.
- If no model appears, check that an enabled provider lists a model under image generation. A vision model may only accept images as input.
- If saving fails, check the file scheme and write access, then inspect the site log for the provider or file error.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_media_image/issues)
