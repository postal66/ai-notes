<!-- social-ops-fingerprint:0449312c0fa1af253b5b45996fe2296de537ed1035e1f22e8bf96ffd53319f81 -->
---
title: Gemini Omni 1.2 Flash GIF Guide: Steps, Limits and API Options
---
# Gemini Omni 1.2 Flash GIF Guide: Steps, Limits and API Options

![Gemini Omni 1.2 Flash GIF Guide: Steps, Limits and API Options](https://resource.cometapi.com/console/blog-banner/2026/11/54c4bdfe76014b9f9c70e7ff278ff826.png)

## TL;DR

To create a GIF in Gemini Apps, open the image or video tool, select GIF in the format picker, and describe a short, repeatable action. You can also start directly in the main chat. The result is a looping GIF about three seconds long. For automated workflows, generate a video through the Gemini API or Google Cloud, then convert it to GIF with FFmpeg.

## Key Takeaways

* Gemini Apps makes a roughly three-second GIF from a prompt, a photo or a video reference.
* Account type, age and location determine access to the app. Google publishes separate limits for the developer API.
* Choose Gemini for a loop based on a video reference. Choose GPT Image 2.6 when a sticker needs a specific frame count or playback delay.
* Budget for generated video by the second on Google Cloud and by the request on CometAPI’s Omni Fast route.

## Google brings GIF creation to Gemini Apps

On November 21 (Beijing time), Google announced GIF creation in Gemini Apps. Gemini Omni 1.2 Flash, the video model behind the feature, turns a prompt or reference image into a short, repeating animation. You can make a product highlight glide across a bottle or turn a raised eyebrow into a looping reaction meme.

## How do you make a GIF in Gemini Apps?

1. Sign in to Gemini Apps and open the image or video tool. In the format picker, select GIF. You can also start in the main chat and ask Gemini to make a GIF.
2. Enter a prompt that asks for a looping GIF. Set the subject, the movement and the part of the scene that should stay still.
3. Optionally upload one video and up to five images as references.
4. Submit the prompt. When the result appears, play it through twice to check where the last frame meets the first.
5. Request one adjustment at a time, then copy or download the GIF.

### Example prompt: animate a product photo

Animate the uploaded product photograph into a short looping GIF. Keep the bottle, label, logo, proportions, and camera position unchanged. Add a subtle moving reflection across the glass and a gentle flow of golden light in the background. Do not distort the product typography.

### Refining the loop

Use short, specific follow-up instructions. Identify what should change and what must remain fixed.

* Keep the background completely stationary.
* Preserve the original product label and logo.
* Match the subject’s position and lighting in the final frame to the first frame. Keep the camera and background fixed.

## How much does a Gemini GIF cost?

### Can you create GIFs for free?

Google announced free GIF creation in eight countries. Access is rolling out gradually. See the eligibility details below to check your account and location.

### What does an API-generated GIF cost?

Budget for the source video, even if you use only part of it in the GIF. The examples below use different clip lengths. Storage and conversion may add to the total.

| Route                                       | Source-video request | Estimated video-generation cost per attempt |
| ------------------------------------------- | -------------------- | ------------------------------------------- |
| Google Cloud · gemini-omni-1.2-flash · 720p | 3 seconds            | $0.21                                       |
| CometAPI · omni-fast                        | 4 seconds requested  | $0.40                                       |
| CometAPI · omni-fast-v2v                    | Reference-video edit | $0.48                                       |

The [Google Cloud 720p rate](https://cloud.google.com/blog/products/ai-machine-learning/gemini-omni-1-2-flash-generally-available) puts the three-second example at $0.21. On [CometAPI’s Omni Fast route](https://www.cometapi.com/models/google/gemini-omni-fast/), the four-second request costs $0.40 even when you trim the download to three seconds.

If you start in Google AI Studio, select Gemini Omni 1.2 Flash to generate the source video. Google lists the model on the paid Gemini API tier. At standard 720p pricing, three seconds of video output costs about $0.21 ($0.07 per second), plus input charges. This estimate covers video generation before GIF conversion.

## Who can create Gemini GIFs, and what limits apply?

### Who has access, and how do you start?

Google announced GIF creation for all Google AI subscribers and free access in the US, Japan, South Korea, Australia, Canada, the UK, Germany and France. The [Gemini Apps help page](https://support.google.com/gemini/answer/16126339?hl=en) still lists a Google AI plan for personal accounts and a qualifying Workspace license for work or school accounts. You must be at least 18. As access rolls out, sign in to check what your account supports.

In the main chat, ask Gemini to make a GIF and describe one motion you want to repeat. You can also open the image or video tool, choose GIF in the format picker, and enter your prompt there.

### How long can a GIF be, and what can you upload?

Gemini Apps creates loops of about three seconds. You can supply one video and up to five reference images per prompt. Video uploads for editing are restricted in the EEA, Switzerland, the UK and some US states. If the video option is missing, upload a still image and describe the motion.

Google does not publish a daily or monthly GIF allowance that applies to every account. If you reach a limit, check the reset message in Gemini Apps before starting another batch.

## How can developers create a Gemini GIF with an API?

The workflows below generate an MP4, then convert it to a looping GIF with FFmpeg. Choose one generation route, save the result as source.mp4, and run the shared conversion command.

### Google Cloud: generate a three-second clip with Gemini Omni 1.2 Flash

Use an authenticated gcloud CLI, a billing-enabled project with the API enabled, and a Cloud Storage output folder that the service can write to and you can read. Set `PROJECT_ID and OUTPUT_GCS_URI` (for example, `gs://your-bucket/gif-drafts/`). This [Interactions API request](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/generate-videos-from-text) submits one 720p job, checks its status and downloads the completed video.

Before starting a batch, check the quota for your model and region in your project’s Quotas & System Limits page. If polling times out, use the printed interaction ID to check the existing job. Submitting the prompt again starts another generation.

```
set -euo pipefail
: "${PROJECT_ID:?Set your Google Cloud project ID}"
: "${OUTPUT_GCS_URI:?Set the gs:// output folder}"
base="https://aiplatform.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/global/interactions"
auth="Authorization: Bearer $(gcloud auth print-access-token)"
prompt="Locked camera. A desk lamp glows brighter, then returns to its starting brightness in three seconds."
payload=$(jq -n --arg uri "$OUTPUT_GCS_URI" --arg prompt "$prompt" '{
  model: "gemini-omni-1.2-flash", background: true,
  input: [{type: "text", text: $prompt}],
  response_format: [{type: "video", delivery: "uri", gcs_uri: $uri,
                     duration: "3s", resolution: "720p", aspect_ratio: "16:9"}],
  generation_config: {video_config: {task: "text_to_video"}}
}')
id=$(curl -fsS -H "$auth" -H "Content-Type: application/json" \
  -d "$payload" "$base" | jq -er '.id')
echo "Interaction: $id"
for attempt in {1..120}; do
  result=$(curl -fsS -H "$auth" "$base/$id")
  case $(printf '%s\n' "$result" | jq -r '.status') in
    completed) break ;;
    failed|cancelled|canceled) echo "$result"; exit 1 ;;
  esac
  sleep 5
done
[[ "$(printf '%s\n' "$result" | jq -r '.status')" == completed ]] || { echo "Still pending: $id"; exit 1; }
uri=$(printf '%s\n' "$result" | jq -er 'select(.status=="completed") | .steps[] |
  select(.type=="model_output") | .content[] | select(.type=="video") | .uri')
gcloud storage cp "$uri" source.mp4
```

### CometAPI: generate the source clip with Omni Fast

Set `COMETAPI_KEY` to your API key. The [CometAPI Omni video endpoint](https://apidoc.cometapi.com/api/video/omni/create) accepts the model ID omni-fast and returns a task ID. Omni Fast is available through CometAPI. The example requests a four-second clip and places the full motion in the first three seconds for the GIF export.

Check that your key has access to omni-fast. If you hit a rate limit, check the response for retry information. If polling stops before the video is ready, use the printed task ID to retrieve it.

```
set -euo pipefail
: "${COMETAPI_KEY:?Set your CometAPI key}"
base="https://api.cometapi.com/v1/videos"
auth="Authorization: Bearer $COMETAPI_KEY"
prompt="Locked camera. A desk lamp brightens and returns to its starting brightness within three seconds. Hold the final pose."
id=$(curl -fsS -H "$auth" -F model=omni-fast -F "prompt=$prompt" \
  -F seconds=4 -F resolution=720p -F aspect_ratio=16:9 "$base" | jq -er '.id')
echo "Video task: $id"
for attempt in {1..120}; do
  result=$(curl -fsS -H "$auth" "$base/$id")
  status=$(printf '%s\n' "$result" | jq -r '.status | ascii_downcase')
  case "$status" in
    completed) break ;;
    failed|cancelled|canceled) echo "$result"; exit 1 ;;
  esac
  sleep 5
done
[[ "$status" == completed ]] || { echo "Still pending: $id"; exit 1; }
curl -fsSL -H "$auth" "$base/$id/content" -o source.mp4
```

### Export the MP4 as a looping GIF

With FFmpeg installed, run this command beside source.mp4. It takes the first three seconds, samples 15 frames per second and builds a palette from the clip. Open loop.gif in a browser and watch the point where the lamp returns to its starting brightness.

```
ffmpeg -i source.mp4 -t 3 \
  -vf "fps=15,scale=640:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" \
  -an -loop 0 loop.gif
```

## When to use Gemini for a product GIF

Suppose you need a looping bottle shot for a product page. The label has to stay readable, but the exact number of frames is up to you. That gives you a simple test for Gemini: can you make the glass catch the light while keeping the rest of the photograph still?

### Give Gemini a reference for the motion

Start with a photo where the lettering is sharp. If you also have footage of the light moving across the bottle, attach it as a motion reference when video uploads are available. Tell Gemini what to take from each file: “Use the photo for the bottle and label. Follow the speed of the reflection in the clip. Keep the camera still.”

### Check the label and the loop separately

Play the GIF at the size it will appear on the page. On the first pass, follow one letter as the highlight crosses it. If its shape changes, ask for a narrower reflection that stays on the shoulder of the bottle. Keep the same photo and camera position so you can tell whether that adjustment helped.

On the second pass, watch the instant the GIF starts over. If the highlight jumps from one edge to the other, give it a motion that can finish where it began: “Let the highlight brighten softly on the left shoulder, then fade to its starting brightness.” Replay the join before downloading.

### When a sticker needs an exact beat

A sticker brief can change the choice. If one wave must last exactly 2.4 seconds in 12 evenly spaced frames, each frame must display for 200 milliseconds. Consider the [GPT Image 2.6 GIF workflow](https://developers.openai.com/api/docs/guides/image-generation#generate-animated-gif-output) for that timing requirement. For the bottle shot, judge the Gemini result by the readable label and the smooth join.

## Gemini Omni 1.2 Flash vs GPT Image 2.6

Choose by the result you need to deliver. Gemini accepts moving footage as a reference. The [OpenAI GIF workflow](https://developers.openai.com/api/docs/guides/image-generation#generate-animated-gif-output) takes text or still images and exposes the frame count and delay. These controls lead to different choices even for the same product photo.

| What matters in the finished GIF    | How to judge the result                                                                   | Which workflow fits your GIF?                                                                                                                                |
| ----------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Motion from filmed footage          | Does the subject keep the direction and rhythm of the original gesture?                   | Choose Gemini when your account supports video uploads for editing. Supply the original footage to guide the gesture.                                        |
| Natural movement in a still photo   | Look for smooth reflections or moving fabric while labels and edges stay steady.          | Choose Gemini Apps for a quick photo-to-GIF workflow with conversational edits. Watch the reflection and pause on the lettering before accepting the result. |
| A sticker with a fixed beat         | Does one wave occupy exactly 12 frames and 2.4 seconds?                                   | GPT Image 2.6. Request 12 frames at 200 ms each, then inspect the encoded file.                                                                              |
| Brand artwork for a mascot          | Check the outline, colors and lettering at the peak of the gesture and again at the join. | Choose GPT Image 2.6 when the mascot’s pose must land on a particular beat. Check its colors and outline against the reference image.                        |
| A loop delivered directly by an API | Can the application save and display the animation without a video conversion step?       | GPT Image 2.6 with GIF preview access. Choose Gemini Apps for a one-off download without code.                                                               |

### Comparing motion with the same product photo

For a side-by-side trial, give both tools the same bottle photo and ask for a single reflection to travel across the glass in three seconds. Watch the lettering on the label as the light passes, then replay the join. Those two moments reveal distortions that a still preview can hide.

### Frame count and playback speed

The [OpenAI GIF guide](https://developers.openai.com/api/docs/guides/image-generation#generate-animated-gif-output) gives a range of 20–2,000 milliseconds per frame, rounded to the nearest 10 milliseconds. Multiply the encoded delay by the frame count and divide by 1,000 to get one cycle in seconds.

Watch the lantern rise and fall once. The [original Sunburst GIF](https://developers.openai.com/api/docs/guides/image-generation#generate-animated-gif-output) measures 512 × 512 pixels and contains nine frames, each displayed for 200 milliseconds. One complete gesture takes 1.8 seconds.

![](https://resource.cometapi.com/console/blog-content/2026/11/e2a55d58d8134dc78f38dd28e2a7022d.gif)

## FAQ

### How can I shrink a Gemini GIF to fit an upload limit?

Start with the downloaded animation or its source video. Crop unused margins and resize to the width at which people will actually see it. If the file still exceeds the limit, lower the frame rate and export again. Check the saved file size in bytes and watch small text at the final display size before uploading.

### How many GIFs can I make per day in Gemini Apps?

As of November 25, 2026, Google’s GIF help page gives no daily or monthly allowance that applies to every account. If you are planning a batch of GIFs, check the limit or reset message shown in your own account. The roughly three-second limit describes the length of one loop.

### How do I turn a photo into a GIF with Gemini on Android?

In the Gemini Android app, open Menu, tap [Videos](https://support.google.com/gemini/answer/16126339?co=GENIE.Platform=Android\&hl=en), then tap Add image and select your photo. Ask for one action that can repeat. For a portrait, try “Make a looping GIF where the person blinks once. Keep the camera and background still.” Then tap Submit.

### How do I share a Gemini GIF in an email without losing the animation?

Download the [animated GIF](https://support.google.com/gemini/answer/14286560?hl=en) from Gemini and insert the .gif file into your message. You can also copy and paste the generated GIF into an email app that supports animation. If the preview looks frozen, open the downloaded file in a browser first, then send yourself a test email to check playback.

### Why can I make a Gemini video but still have no GIF option?

Check your account plan, age and location. If you qualify, open Create video and ask for a GIF in the prompt. Google is enabling GIF creation gradually, so two otherwise eligible accounts can receive access at different times.

### Why does my Gemini GIF play once and then stop?

Open the downloaded file in a browser by itself. If it stops there too, open it in an animation editor, set the loop count to forever, and export again. If the file repeats in the browser but stops after upload, check the destination's playback settings and whether it converted the upload into a video.

### Can I make a Gemini GIF sticker with a transparent background?

A GIF can store fully transparent pixels. If the downloaded animation has a solid background, remove it on every frame in an animation editor, then export with transparency enabled. Preview the sticker on both light and dark backgrounds: GIF transparency has hard edges, so a pale fringe can show up around the subject.

### Why do gradients look grainy after I convert a Gemini video to GIF?

GIF supports up to 256 colors per frame. Skies, reflections and shadows can show bands or speckles after conversion. Generate a palette from the source clip and compare exports with different dithering settings. If the destination accepts video, compare the MP4 at the same display size before choosing the final file.

### Can I keep the soundtrack from a Gemini clip?

Keep the original video for placements that need sound. Export a separate GIF for silent placements and preview it muted to make sure the motion still communicates the idea.

### How do I add a logo to a Gemini GIF and keep the lettering sharp?

Generate the motion with space for the logo. Overlay the original artwork at a fixed position throughout the finished clip before exporting the GIF. Inspect the smallest letters at the intended display size and check a frame with a busy background. This lets you replace the artwork later without generating the motion again.

## Conclusion

Before sharing your GIF, preview it at its intended display size and let it loop twice. Check the join, confirm that labels and text stay legible, and make sure the file fits your platform’s upload limit. Save the prompt, reference image, and export settings for future variations.

---

*Originally published at [https://www.cometapi.com/gemini-omni-1-2-flash-gif/](https://www.cometapi.com/gemini-omni-1-2-flash-gif/).*
