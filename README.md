# Minecraft AI Trainer

An Android prototype for an AI agent that learns to build in Minecraft Bedrock.

## Current milestone: screen observation

Version 0.1 provides:
- A native Android app shell.
- An explicit Android screen-capture consent prompt.
- A foreground MediaProjection service.
- A low-rate screenshot preview in the app.

This first milestone only observes the screen. It does not yet control Minecraft, place blocks, or train an AI model.

## Build

Every push to `main` starts the GitHub Actions workflow. You can also run it manually from the **Actions** tab using **Build Minecraft AI Trainer APK**.

Download the `minecraft-ai-trainer-debug` artifact from a successful workflow run.

## Test

1. Install the debug APK on your Android phone.
2. Open Minecraft AI Trainer and tap **Start screen capture**.
3. Approve Android's screen-capture prompt.
4. Switch to Minecraft Bedrock and enter a test world.
5. Return to Minecraft AI Trainer to inspect the latest captured frame.
6. Tap **Stop capture** when finished.

Android displays an ongoing notification while screen observation is active. Capture starts only after the user approves it.

## Next milestones

1. Verify screen capture on the target phone.
2. Add a user-controlled movement test interface.
3. Build a Minecraft scene-observation layer.
4. Add a blueprint planner and a local experience database.
5. Add feedback-based learning for building tasks.
