# Video Template Extractor App

## Big Picture

Social Media content generation acceleration Web app that runs locally, User Provides fully edited video file (such as an MP4 or MOV) and this tool will analyze its structure, timing, graphics, and overlays to create a fully editable template project automatically.

## Detailed Description

We want to create a very practical tool — a web app platform that runs locally for simplicity — that can take a final, fully edited video file (such as an MP4 or MOV) and analyze its structure, timing, graphics, and overlays to create a fully editable template project automatically. This template would reconstruct the sequence and motion design of the original video so that:

1. Each clip, transition, and edit is logically extracted — rather than just taking the final rendered pixels, the system would understand:

    - where cuts occur,
    - how long each segment lasts,
    - where text or graphical elements appear,

The app should detect all clips present in the provided video, and should reverse engineer the video into an editable project.

The output would be a real, editable project, similar to CapCut, Final cut pro, Davinci Resolve. But much more simple, i just need a minimal online editor for video that allows me to do the following:

1. Replace the clips extracted for my own,
2. Modify any text overlays detected from the original provided video. e.g if text is present in the original video i should be able to change that text to whatever i want. i should be able to move the text around, ajust size, and rotation.

The app should be smart enough to detect all text elements present in the original clip and to preserve styling as much as possible.

From that reconstructed template, creators could:

Replace the original clips with their own footage, automatically preserving timing and transitions. If the original clip was horizontal, the new clip should be horizontal as well. If the original clip was vertical, the new clip should be vertical as well. If you are trying to replace a clip, and that clip last for example 5 seconds, and the clip you are trying to replace it with is only 3 seconds long, the app should not allow you to replace it. If you instead want to try to replace it with a clip that is 8 seconds long, you should be able to do so, and at any time you should be able to easily adjust the range of the clip you are trying to replace it with. e,g you can show from seconds 0 to 5 seconds, or from 3 to 8 seconds. sliding window type of selection. in which you have to select a range that matches the duration of the clip you are trying to replace it with.`

Edit and customize the text overlays that appear on top of clips,

Export new versions in high quality for social platforms like Instagram Reels, TikTok, YouTube Shorts. In my case i just need to be able to download the final video in a format like .mov or .mp4

The workflow would be:

Upload finished video (MP4/MOV).

WebApp analyzes structure, identifying sequences, text, motion graphics, and transitions, all video clips. (there could be different video clips playing at the same time in a given frame, for example there could be 3 separate horizontal video clips playing at the same time within a single vertical frame). The webapp should consider all these edge case scenarios. It should detect all video clips and do reverse engineering.  

The system generates an editable template file/project.

Creator swaps in new clips, edits text, tweaks graphics.

Export the updated reel in any video format needed.

This tool would dramatically accelerate social video production by saving editors from manual timeline rebuilding, rebuilding text timing, and guessing placements — effectively turning a flat final video into a live, configurable template without having to manually recreate it from scratch.

This app can be sumarized as a video template extractor tool / reverse engineering tool for video files.

This app should be kept simple and easy to use, it should focus on practicality and ease of use, it should not be a complex tool that requires a lot of knowledge to use. Let's avoid unnecessary features, no color filters, no color grading. no audio editing features.

The app is essentially a minimal video editor, with a smart reverse engineering feature to accelerate video production.

The main challenge of this app is to reverse engineer a final edited video file to create an editable template project. We might need some sort of computer vision algorithms, maybe even machine learning or IA implementation.

Howeer... i strongly believe that keeping the code solution as simple as possible is the best way to go. i am positive we can create a simple and effective solution for this problem. let's avoid unnecessary complexity.

Perhaps there are already tools out there that we can integrate into this project that will facilitate the reverse engineering process.

Let's break this problem into small digestible chunks and solve it step by step. For example... we may focus on simply detecting the video clips present in the provided video file first, start and end times only of each clip. and adding this to a timeline.
