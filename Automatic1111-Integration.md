# Automatic1111 Integration

Image MetaHub can integrate with a local Automatic1111 instance.

The Automatic1111 integration is a Pro feature.

## Setup

Start Automatic1111 with API enabled:

```bash
--api
```

If needed, allow the Image MetaHub development origin:

```bash
--cors-allow-origins=http://localhost:5173
```

Then in Image MetaHub:

1. Open Settings.
2. Go to Integrations.
3. Set the Automatic1111 server URL.
4. Test the connection.

## Common URL

The usual local A1111 URL is:

```text
http://127.0.0.1:7860
```

Use your own URL if your setup uses a different host or port.

## Copy to A1111

Image MetaHub can format normalized metadata into A1111’s parameter block.

This is useful for the blue-arrow import workflow in Automatic1111.

Fields can include:

- Prompt
- Negative prompt
- Steps
- Sampler
- CFG scale
- Seed
- Size
- Model
- LoRA references when available

## Generate with A1111

Image MetaHub can also send generation requests directly to the A1111 API.

The generation modal can reuse metadata from an existing image and let you adjust parameters before sending the job.

Common controls include:

- Prompt
- Negative prompt
- Seed
- Random seed
- Steps
- CFG
- Width
- Height
- Model
- LoRAs
- Sampler
- Scheduler when applicable
- Number of images

## Shared generation queue

A1111 jobs use the shared generation queue.

The queue can show:

- Pending jobs
- Active jobs
- Completed jobs
- Failed jobs
- Canceled jobs
- Progress
- Results
- Retry actions
- Cancel actions
- Cleanup actions

## Launch command

Image MetaHub can store a generator launch command in Settings → Integrations.

When configured, the header button can start or reopen the detected generator.

This can be used for A1111 or ComfyUI, depending on the command and configured endpoint.

## Troubleshooting A1111

If Image MetaHub cannot connect:

- Confirm A1111 was started with `--api`.
- Confirm the server URL and port.
- Open the server URL in a browser.
- Check whether another app is already using the port.
- Restart A1111 and test again.
- If CORS blocks requests in development, add the CORS flag.