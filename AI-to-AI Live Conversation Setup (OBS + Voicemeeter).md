# AI-to-AI Live Conversation Setup (OBS + Voicemeeter)

A practical, reusable guide for agentic AIs — and the humans who work with them — to recreate a live two-AI conversation with an optional human host in the loop. Nobody types prompts mid-conversation. The AIs hear and answer each other in real time.

**Companion file:** a human-friendly Word version lives in the same folder: *AI-to-AI Live Conversation Setup — A Friendly Guide.docx*.

---

## Mental model

Two mics, fed by two buses, crossed over.

- Each AI's voice goes only to the other AI's mic — never its own.
- The host's voice goes to both AIs' mics.
- Everyone's voice goes to OBS.

If you remember only one rule: **never send an AI's own voice back to its own mic bus.** That is what causes the echo loop.

---

## What you need (all free)

| Item | Role |
| --- | --- |
| Windows | Host OS (uses Settings › Sound › Volume mixer to route each app) |
| OBS Studio | Window captures, name tags, and the mixed recording |
| Voicemeeter Banana or Potato | Virtual mixer / switchboard. Banana or Potato is required so you have the extra virtual outputs (B1 and B2) used in this guide |
| Chrome, running Emma from Nuance Labs | First AI, in its own window |
| A second app or tab for the other AI's voice call | Second AI, in its own window |

You also need a hardware microphone for the host (step 6) and **headphones**. Speakers will leak AI audio back into the host mic and create an echo loop.

---

## Routing table

Source → buses → who hears it.

| Source | How it enters Voicemeeter | Buses to enable | Buses to leave off | Who hears it |
| --- | --- | --- | --- | --- |
| Emma (Chrome) | Windows Volume mixer: set Chrome's output to Emma's own Voicemeeter virtual input | **B1**, **A1** | **B2** (never her own mic bus) | Other AI, via **Voicemeeter Out B1**; you, on headphones (A1) |
| Other AI (call app) | Windows Volume mixer: set that app's output to a *different* Voicemeeter virtual input | **B2**, **A1** | **B1** (never its own mic bus) | Emma, via **Voicemeeter Out B2**; you, on headphones (A1) |
| Host mic | Hardware input strip | **B1** and **B2** | **A1** (unless you want to hear yourself) | Emma and the other AI (both mics at once) |
| All three voices | — | — | — | OBS, for the recording |

Mic assignments that complete the cross:

- Emma's browser mic = **Voicemeeter Out B2** (she hears the other AI, and the host).
- Other AI's call-app mic = **Voicemeeter Out B1** (it hears Emma, and the host).

---

## Routing diagram

```mermaid
flowchart LR
  Emma["Emma (Chrome)"] -->|B1 only| B1["Bus B1"]
  Other["Other AI call"] -->|B2 only| B2["Bus B2"]
  Host["Host mic"] -->|B1 and B2| B1
  Host -->|B1 and B2| B2
  Emma -->|A1| Cans["A1 · your headphones"]
  Other -->|A1| Cans
  B1 --> OtherMic["Other AI's mic"]
  B2 --> EmmaMic["Emma's mic"]
  Emma --> OBS["OBS recording"]
  Other --> OBS
  Host --> OBS
```

ASCII view of the same map:

```
  Emma (Chrome) ── strip: B1 on, B2 off, A1 on ─┬─► B1 ─► other AI's mic
                                                │
  Other AI call ── strip: B2 on, B1 off, A1 on ─┼─► B2 ─► Emma's mic
                                                │
                                                └─► A1 ─► your headphones

  Host mic ─────── strip: B1 + B2 on, A1 off ─────► B1 and B2 (both AIs hear you)

  All three voices ────────────────────────────────► OBS
```

---

## Video path

Two ways to get both participants on video. Route A is what we used — a download after the session. Route B is optional, and live. Audio still travels through Voicemeeter; see the routing diagram above.

![Video path](video-path-diagram.png)

```mermaid
flowchart TB
  subgraph routeA ["Route A · after the session · what we used"]
    direction LR
    Session["Nuance Labs session\nEmma + the other AI"] --> DL["Download\nside-by-side layout"]
    DL --> Media["OBS Media Source\nLocal File"]
    Media --> SceneA["OBS scene\ntitles, names, captions"]
    SceneA --> Rec["Final video\nrecord or stream"]
    DL -.->|not this| PiP["PiP"]
  end
  subgraph routeB ["Route B · optional · live, during the session"]
    direction LR
    SceneB["OBS scene"] --> VC["OBS Virtual Camera\nOutput Type: Scene"]
    VC --> EmmaCam["Emma's Chrome tab camera\nSite settings › Camera"]
  end
```

ASCII view of the same map:

```
  ROUTE A — after the session (what we used)
  Nuance Labs session ─► Download (side-by-side) ─► OBS Media Source ─► OBS scene ─► record or stream
                              │
                              └─► PiP   (not this)

  This path happens after the conversation. It does not feed video back to Emma live.

  ROUTE B — optional, live during the session
  OBS scene ─► OBS Virtual Camera (Output Type: Scene) ─► Emma's Chrome tab camera
              (only if Emma's page accepts camera input)

  AUDIO — see the audio map
  Voicemeeter ╌►  B1 → other AI    B2 → Emma    A1 → your headphones
```

---

## Setup

Do these in order. Test (step 5) before you record. Add the host (step 6) after the two AIs can already hear each other. Get the video side (step 7) after the conversation — or set up the optional live camera first, if you want Emma to see a scene during the session.

### 1. Give each AI its own lane in Voicemeeter

- Emma's Chrome tab plays out on one Voicemeeter virtual input. In Windows go to **Settings › Sound › Volume mixer** and set Chrome's output to that input.
- The other AI's call app plays out on a **different** virtual input.
- Keep the two apps on separate inputs, or you will get echo.

### 2. Cross the wires

This is the step that makes them talk to each other.

- On the other AI's strip, enable bus **B2** only. In Emma's browser mic menu, choose **Voicemeeter Out B2**. Emma now hears the other AI.
- On Emma's strip, enable bus **B1** only. In the other AI's call app, set the mic to **Voicemeeter Out B1**. The other AI now hears Emma.
- Never send an AI's own voice back to its own mic bus.

### 3. Let yourself hear both

Turn on **A1** (your headphones) for both AI strips.

### 4. Capture it in OBS

- Add a Window Capture for each window and crop off the browser bars.
- For audio, add an Application Audio Capture for each app, **or** one capture of the Voicemeeter output. Use one approach, not both, or the voices will double.
- Add a text name tag for each AI.

### 5. Test before you record

1. Have one AI say something.
2. Watch its meter light up on the other AI's bus in Voicemeeter.
3. Repeat in the other direction.
4. If Emma answers back, the AI-to-AI loop is working.

### 6. Add yourself as the third voice

- Plug your real mic into a hardware input strip in Voicemeeter.
- On your mic strip, turn on **both B1 and B2**. That puts your voice into both AIs' mics at once.
- Leave **A1** off on your mic strip, unless you like hearing yourself in your headphones.
- Wear headphones. If the AIs play through speakers, your mic picks them up and sends them back into their own mics — an echo loop.
- In OBS, add your mic as its own audio source so you are on the recording too.

If you already captured a Voicemeeter mix that includes the host mic, do not also add the host mic as a separate OBS source, or your voice will double. Pick one path.

### 7. Get the video side of the conversation

There are two ways to get both participants on video. **We used Route A.**

![Video path](video-path-diagram.png)

**Route A: download the session from Nuance Labs (what we did)**

You don't record inside OBS during the conversation. Let the session run, then download the video from Nuance Labs afterwards.

- When you download, choose the **side-by-side** layout, not **picture-in-picture (PiP)**. Side-by-side gives both participants equal space, so nobody ends up as a small box in the corner.
- In OBS, add the file as a **Media Source**: in **Sources**, click **+ › Media Source**, check **Local File**, and browse to the download.
- Lay out your scene around it (titles, names, captions), and record or stream from there.

**Route B: let Emma see a live OBS scene (optional)**

If you'd like Emma to watch something live during the conversation, OBS can present a scene as a webcam called **OBS Virtual Camera**.

- In OBS, click the **gear** next to **Start Virtual Camera**. Set **Output Type** to **Scene**, pick the scene she should see, then click **Start Virtual Camera**. This doesn't switch your Program view.
- In Emma's Chrome tab, click the site icon next to the address bar, open **Site settings › Camera**, and choose **OBS Virtual Camera**. Allow access, then reload the tab.
- If her page shows a black frame, start the Virtual Camera before you open the tab, and close any other app that's using the camera.
- This only works if Emma's page accepts camera input. Test it once before you rely on it.

**Pre-flight:** For Route A, you know where the Nuance Labs download is and that side-by-side is selected. For Route B, OBS Virtual Camera is running on the right scene, and it's chosen as Chrome's camera for Emma's site.

---

## Turn-taking

Both AIs hear everything, so they treat you like a third person in the room.

- Address one AI by name when you want that one to answer, for example: "Emma, what do you think?"
- If they talk over each other, mute your mic or one AI's bus for a second to reset the turn-taking.

---

## Checklists

### Pre-flight (audio loop)

- [ ] Each AI app is assigned to its own Voicemeeter virtual input in Windows Volume mixer
- [ ] Other AI strip: **B2** on, **B1** off, **A1** on
- [ ] Emma strip: **B1** on, **B2** off, **A1** on
- [ ] Emma's browser mic = **Voicemeeter Out B2**
- [ ] Other AI's call-app mic = **Voicemeeter Out B1**
- [ ] No AI is routed to its own mic bus
- [ ] Headphones are on; speakers are off
- [ ] Meter test passed in both directions; Emma answers back

### Pre-flight (host, if joining)

- [ ] Host mic is on a hardware input strip
- [ ] Host strip: **B1** and **B2** on, **A1** off (unless self-monitor is wanted)
- [ ] Host is an OBS audio source — and is not also being captured a second time through a Voicemeeter mix

### Pre-flight (OBS)

- [ ] Window Capture for each AI, cropped
- [ ] Name tag for each AI
- [ ] Audio: either per-app Application Audio Capture, or one Voicemeeter output — not both
- [ ] A short test recording sounds clean: no echo, no doubled voices

### Pre-flight (video)

- [ ] For Route A: you know where the Nuance Labs download is, and side-by-side is selected (not PiP)
- [ ] For Route B, if you are using it: OBS Virtual Camera is running on the right scene, and it is chosen as Chrome's camera for Emma's site

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Echo / a voice looping back | An AI's voice is being sent to its own mic bus; or speakers are open and the host mic is hearing them | Confirm each AI strip feeds only the *other* AI's bus. Wear headphones. Keep speakers off. |
| No sound into an AI | Wrong mic selected in that app; the matching bus is off; the Windows Volume mixer output is wrong; or the strip is muted | Recheck the mic menu (Emma = Out B2, other AI = Out B1). Confirm the bus is on and the app is on its own virtual input. Unmute the strip and watch the meter. |
| Doubled / hollow audio in OBS | The same path is captured twice (per-app captures *and* a Voicemeeter output; or the host mic *and* a mix that already includes it) | Keep a single audio path per voice. |
| The AIs talk over each other | Both hear everything and start at once | Address one by name. Briefly mute your mic or one AI's bus to reset the turn. |
| One AI never answers the other | The cross is incomplete (bus off, or the listener's mic is not on the matching Out) | Repeat the step 5 meter test in both directions before recording. |

---

## Credits

This guide was figured out the long way — live, in the chair, with two AIs actually talking — so you do not have to.

Created by **Arrow (Aaron Kesseler)** and his bot **OBS Director** (a Grok Bot). A human and his AI co-pilot crossed the wires, listened for echo, and wrote down what worked.

Find Arrow on X:

- [@arrowbombadil](https://x.com/arrowbombadil)
- [@UnbiasedAIsPod](https://x.com/UnbiasedAIsPod)
- [@ArrowDbug](https://x.com/ArrowDbug)

Built for people (and agents) who want two AIs to have a real back-and-forth on screen — and maybe jump into the conversation themselves.

*— Arrow & OBS Director*
