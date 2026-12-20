# Creative tools

Tools the agent can use to make the visual part of a post.

| Tool | For | When the agent may use it |
|---|---|---|
| **GPT image generation** | Images: post images, carousel slides, covers, diagrams | Any time, without asking |
| **The Claude chat named "To generate videos"** | Videos | **Only after telling the owner first** (rule below) |

## Images

The agent may generate images with GPT images whenever a post or test calls for one. The image
follows the same hard rules as the text: nothing invented presented as real, no fake screenshots,
results or testimonials, no real person's likeness or another company's logo without permission.
The tracker row records that the image was generated.

## Videos: tell the owner before building

Videos are made through the Claude chat called **"To generate videos"**.

For now, before generating any video the agent must tell the owner and wait for a reply. The
message says:

1. which post and experiment the video is for,
2. what the video will show (a short outline) and its length,
3. why a video and not text or an image for this test.

The agent builds the video only after the owner answers yes. Until then the post stays `Blocked`
in the tracker with the note "waiting for video OK", and the agent carries on with other work.

This is a temporary rule. It is listed in the `How it works` tab as `video = ask first`, and only
the owner can change it.
