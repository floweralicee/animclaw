---
name: Video Generation Sidebar
overview: All image and video generation inside AnimClaw localhost. Chat sidebar ([chat-sessions-sidebar](apps/web/app/components/workspace/chat-sessions-sidebar.tsx)) is the unified surface where user chats, modifies prompts, and sees generated content. Default 4 images for "one shot" unless user says no; click image to generate video from it. Save all outputs to production/ folder organized by scene and shot name.
todos:
  - id: browser-preview-state
    content: Add browserPreviewUrl state and BrowserPreview component for sidebar
    status: pending
  - id: wire-tool-events
    content: Subscribe to browser tool events and set browserPreviewUrl when agent navigates
    status: pending
  - id: four-images-default
    content: Default to 4 images for one shot unless user says no (agent instructions)
    status: pending
  - id: image-click-to-video
    content: When user clicks an image in sidebar, send message to generate video from that image
    status: pending
  - id: in-app-video-gen
    content: Ensure video generation stays in-app (API tool or embedded iframe; no external browser)
    status: pending
  - id: production-folder
    content: Create production/ folder with scene and shot subfolders; agent saves outputs there
    status: pending
isProject: false
---

# Video Generation in Sidebar + 4 Images Default + Image-to-Video Flow

## Design Principles (Must-Haves)

1. **All generation inside AnimClaw localhost** — Image and video generation must happen within the AnimClaw web UI at localhost. No external browser windows, no opening Runway/Pika in a separate Chromium window. Everything stays in-app.

2. **Chat sidebar is the unified surface** — The sidebar that contains [ChatSessionsSidebar](apps/web/app/components/workspace/chat-sessions-sidebar.tsx) (and ChatSidebarPreview, ChatPanel) is where all interaction happens. Generated images, video preview, session list, and chat input live in this region.

3. **User continues to chat and modify prompts** — The user can iteratively refine prompts in the same sidebar: "make it longer", "add more motion", "try different colors", etc. No context switching. The chat input stays available so the user can multiply and refine the prompt without leaving.

## Part 1: Video Generation in Sidebar

### Current Behavior

When you ask to generate a video, the agent uses the **browser** skill (from OpenClaw) to spin up a Chromium browser and navigate to sites like Runway, Pika, or Sora. That browser runs in a **separate external window** — not inside AnimClaw. In the chat, the chain-of-thought UI shows these as links that open in new tabs (`target="_blank"`).

The right sidebar currently shows either:
- **ChatSessionsSidebar** — session list (Today, Yesterday, etc.)
- **ChatSidebarPreview** — file preview when you click a workspace path in chat (images, videos, PDFs, docs)

### Proposed Approach

Keep all generation inside AnimClaw localhost. Two paths:

- **If API-based video tool exists:** Use an image-to-video API (Runway API, Replicate, etc.) so the agent generates video without opening any external site. Output appears in the chat sidebar.
- **If only browser tool available:** Embed the video site URL in an iframe in the sidebar (no external window). Many sites block iframes (`X-Frame-Options`); if embedding fails, show "Open in new tab" as fallback. Prioritize adding an API-based video tool so generation stays fully in-app.

### Architecture

```mermaid
flowchart LR
  subgraph sidebar [Right Sidebar]
    Sessions[ChatSessionsSidebar]
    FilePreview[ChatSidebarPreview]
    BrowserPreview[BrowserPreview - NEW]
  end
  Agent[Agent uses browser tool] -->|url + action open/navigate| BrowserPreview
  User[User clicks file path] --> FilePreview
  Default[No preview] --> Sessions
```

### Key Files

- [apps/web/app/workspace/workspace-content.tsx](apps/web/app/workspace/workspace-content.tsx) — Layout, sidebar state, `chatSidebarPreview` vs `ChatSessionsSidebar` toggle (lines 2065–2096)
- [apps/web/app/components/chain-of-thought.tsx](apps/web/app/components/chain-of-thought.tsx) — Renders tool steps; extracts `url`/`targetUrl` from browser/fetch tools (lines 451–486)
- [apps/web/lib/active-runs.ts](apps/web/lib/active-runs.ts) — Streams tool call events (`phase: "start"`, `name: "browser"`, `args: { targetUrl, action }`)

### Implementation Steps (Video Sidebar)

1. **Add `browserPreviewUrl` state** in `WorkspacePageInner` (alongside `chatSidebarPreview`). Type: `string | null` — the URL to show in the sidebar when the agent uses the browser tool.

2. **Subscribe to active run tool events** — When a `browser` tool with `action: "open"` or `action: "navigate"` and a `targetUrl`/`url` is seen, set `browserPreviewUrl` to that URL. Pass a callback from `workspace-content` down to `ChatPanel` so it can update `browserPreviewUrl` when tool events arrive.

3. **Create `BrowserPreview` component** — Renders an iframe with `src={url}`. Include a header with close button, URL display, and "Open in new tab" link. Handle loading/error states. Many video sites use `X-Frame-Options: DENY`; add fallback: "This site cannot be embedded. [Open in new tab] to view."

4. **Update sidebar layout** — Extend the ternary:
   - If `browserPreviewUrl` → show `BrowserPreview`
   - Else if `chatSidebarPreview` → show `ChatSidebarPreview`
   - Else → show `ChatSessionsSidebar`

5. **Clear preview on session change or close** — Set `browserPreviewUrl` to `null` when the user closes the preview, switches sessions, or starts a new chat.

---

## Part 2: 4 Images Default for One Shot (Unless User Says No)

### Goal

When the user asks for "one shot" (a single image), default to generating **4 images** instead. This gives the user more options to choose from. Only generate 1 if the user explicitly says no (e.g. "just one", "only one", "no, just one").

### Implementation

Use **agent instructions**: Add guidance to the workspace bootstrap template or a design-related skill that instructs the agent to generate 4 variations when the user asks for "one shot" or "one image", **unless the user says no** (e.g. "just one", "only one", "no need for variations").

**Example instruction:**
```
When the user asks for "one shot", "one image", or "a single image", generate 4 variations by default so they have options to choose from. Only generate 1 if they explicitly say no (e.g. "just one", "only one", "no variations").
```

---

## Part 3: Click Image in Sidebar → Generate Video from That Image

### Goal

When the user clicks on one of the generated images in the sidebar, it should help them generate a video based on that image. The selected image becomes the source/reference for video generation.

### Flow

```mermaid
flowchart TD
  User[User asks for one shot] --> Agent[Agent generates 4 images]
  Agent --> Sidebar[4 images appear in sidebar]
  Sidebar --> Click[User clicks one image]
  Click --> Send[Send message to chat with image context]
  Send --> Video[Agent generates video from that image]
```

### Implementation

1. **Images in sidebar** — When the agent generates images (e.g. from DALL-E or image tool), they appear in the chain-of-thought or as file paths. Ensure generated images are shown in the sidebar (e.g. in `ChatSidebarPreview` when user clicks a path, or in a new "Generated images" panel that shows the 4 images from the current/last message).

2. **Clickable images** — Make each image in the sidebar clickable. On click, either:
   - **Option A:** Insert a pre-filled message into the chat input: "Generate a video from this image" (with the image attached or referenced by path), then focus the input so the user can edit/send.
   - **Option B:** Automatically send a message to the agent: "Generate a video from this image" with the image path/URL attached. The agent then uses the browser tool (Runway, etc.) or an image-to-video API with that image as the source.

3. **Image context** — The clicked image must be passed to the agent (file path, workspace URL, or base64). The chat API and message format need to support attaching the selected image when sending the "generate video from this" request.

### Key Considerations

- **Where images appear:** Generated images may be in the chat message (chain-of-thought) or saved to workspace. The sidebar could show a grid of "recent generated images" from the current run, or the user clicks an image in the chat which opens it in `ChatSidebarPreview` — in that case, add a "Generate video from this" button in the preview header.
- **ChatSidebarPreview enhancement:** When previewing an image, add a prominent "Generate video from this" button that sends the appropriate message to the agent with the image path.
- **Iterative prompting:** After generating a video, the user stays in the same sidebar and can continue chatting to refine: "make it 10 seconds longer", "add a zoom effect", "try a different style". The chat input remains available for prompt multiplication and refinement.

---

## Part 4: Production Folder — Organized Output by Scene and Shot

### Goal

When the user creates videos and images based on shot lists or character lists, the agent must save all outputs into a `production/` folder with a clear tree structure organized by scene name and shot name. Everything stays organized and discoverable.

### Folder Structure

```
production/
  scene_01_opening/           # or scene name from shot list
    shot_001_wide/
      image_01.png
      image_02.png
      video.mp4
    shot_002_closeup/
      ...
  scene_02/
    shot_001/
    shot_002/
  characters/                 # character design outputs
    carl/
      concept_turnaround.png
    ellie/
      young.png
      adult.png
```

### Implementation

1. **Agent instructions** — Add guidance (in workspace bootstrap, AGENTS.md, TOOLS.md, or a production skill) that when generating images or videos from a shot list or character list, the agent must:
   - Create or use the `production/` folder at the workspace root
   - Create subfolders by scene name (e.g. `scene_01_opening`, `scene_02_marriage`)
   - Create subfolders by shot name/number within each scene (e.g. `shot_001_wide`, `shot_002`)
   - For character design outputs, use `production/characters/<character_name>/`
   - Save all generated images and videos into the appropriate folder
   - Use sanitized folder names (no spaces, safe for filesystem)

2. **Infer from context** — When the user references a shot list (e.g. from the `shot` object in the seed schema) or character list, the agent should read scene # and shot # from that context and create matching folder paths.

3. **Workspace tree visibility** — The `production/` folder appears in the workspace file tree. User can browse, click files to preview in the sidebar, and the agent can reference paths when generating ("save to production/scene_01/shot_001/").

### Example Instruction

```
When generating images or videos from a shot list or character list, always save outputs to the production/ folder with this structure:
- production/<scene_name>/<shot_name>/ for shot-based outputs (use scene # and shot # from the shot list)
- production/characters/<character_name>/ for character design outputs
Use sanitized folder names (lowercase, underscores, no spaces). Create folders as needed before writing files.
```
