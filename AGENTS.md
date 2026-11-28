MASTER ENGINEERING COMMAND

NETRA VIDEO PLAYER — COMPLETE AUDIT, UI/UX REDESIGN & AUDIO EXPERIENCE TRANSFORMATION

Repository: "prayagideepak-collab/Gallery"

Repository URL: https://github.com/prayagideepak-collab/Gallery

Default Branch: "main"

Primary Module: Android application / Kotlin

Existing Playback Engine: AndroidX Media3 ExoPlayer

Mission: Transform the existing video player into a modern, premium Android video and audio player while preserving the existing Gallery functionality.

---

1. ROLE AND RESPONSIBILITIES

Act as a principal Android multimedia engineer, Media3/ExoPlayer specialist, Android audio DSP engineer, UI/UX architect, accessibility engineer, performance engineer and QA automation engineer.

Conduct a complete repository-wide audit.

The objective is not to create a decorative player mockup. The objective is to make the actual player intuitive, visually polished, functionally complete, reliable and optimized for Android devices.

The two most important product capabilities are:

1. High-quality video playback with professional controls.
2. Background audio playback: when the user turns off the screen or leaves the video interface, audio should continue playing in the supported playback mode.

The application must also retain its distinctive 3D/spatial audio experience, but the actual effect must be technically implemented and verifiable.

2. MANDATORY FIRST STEP — READ-ONLY AUDIT

Before editing code, inspect:

- Complete repository structure.
- Current branch and commit.
- Working tree and existing uncommitted changes, wherever available.
- VideoPlayerActivity.kt.
- Player.kt.
- activity_video_player.xml.
- bottom_video_time_holder.xml.
- Video gesture controllers.
- MainActivity.kt.
- MediaActivity.kt.
- SettingsActivity.kt.
- AndroidManifest.xml.
- Gradle dependency versions.
- Media3 and ExoPlayer implementation.
- Existing playback preferences.
- Existing audio settings and DSP libraries.
- Current tests and CI configuration.
- All relevant strings, icons, dimensions and themes.

Search for:

- Audio processing.
- Equalizer.
- Spatial audio.
- Stereo widening.
- Bass enhancement.
- Loudness control.
- Background playback.
- Audio focus.
- MediaSession.
- MediaSessionService.
- Playback notification.
- Audio routing.
- Bluetooth.
- Headphone handling.
- Video scaling.
- Fullscreen.
- Gesture conflicts.
- Player lifecycle.

Do not assume a feature exists merely because its icon or setting exists.

Provide:

1. Confirmed defects.
2. Suspected defects.
3. Missing functionality.
4. Performance issues.
5. Design issues.
6. Security and Android-policy concerns.
7. File references.
8. Severity classification P0/P1/P2/P3.

Do not report runtime behavior as verified without device testing.

3. CORE BACKGROUND PLAYBACK ARCHITECTURE — P0

The most important requirement is correct background audio playback.

Implement or refactor to the supported AndroidX Media3 architecture.

Preferred architecture:

- Media3 ExoPlayer.
- MediaSession.
- MediaSessionService.
- Proper foreground media playback notification.
- MediaController connection from the UI.
- One authoritative playback session.
- Lifecycle-independent audio playback service.
- Durable playback metadata.
- Audio focus management.

Requirements:

A. While video is visible:

- Play both video and audio.
- Maintain synchronized playback.
- Support seek and playback speed.
- Display player controls.

B. When screen turns off:

- Preserve audio playback when the user has enabled background playback.
- Video rendering must stop or detach safely.
- Do not unnecessarily keep rendering frames.
- Maintain playback position.
- Do not release the active service-owned player.

C. When the user leaves the player:

- Audio should continue only under the explicit background-playback setting.
- If background playback is disabled, stop or pause according to the selected policy.
- Prevent duplicate ExoPlayer instances.

D. Lock-screen controls:

- Play/pause.
- Previous/next where available.
- Track/video title.
- Artist metadata when available.
- Playback position.
- Notification controls.

E. Headphone and Bluetooth support:

- Respect audio focus.
- Handle headphone removal safely.
- Handle Bluetooth disconnection.
- Handle Bluetooth reconnection without duplicate playback.
- Handle incoming calls and other audio interruptions.
- Restore playback only according to an explicit interruption policy.

F. Service lifecycle:

- Handle process recreation and system restrictions.
- Handle notification permission state.
- Handle media session connection.
- Release MediaSession and ExoPlayer correctly.
- Avoid unnecessary wake locks.
- Never defeat Android Force Stop or system restrictions.

Do not claim guaranteed uninterrupted playback under all device conditions.

Do not keep the screen awake during background-only audio.

4. VIDEO PLAYER VISUAL REDESIGN — P0/P1

Redesign the complete playback screen.

Design direction:

Premium cinematic video player.
Minimal black/dark cinema surface.
Professional typography.
High-contrast controls.
Precise spacing.
Clean visual hierarchy.
Subtle animations.
Consistent icons.
Responsive portrait and landscape layouts.

The video must always be the primary element.

4.1 Video Canvas

Requirements:

- True edge-to-edge video display.
- Correct aspect ratio preservation.
- FIT, FILL, ZOOM and STRETCH options where appropriate.
- No accidental cropping by default.
- Black background around content.
- Proper handling of letterboxing.
- Display cutout and safe-area handling.
- Rotation support.
- Landscape fullscreen.
- Picture-in-picture where supported and approved.

4.2 Top Control Bar

Include:

- Back button.
- Video filename/title.
- More options menu.
- Subtitle indicator.
- Screen rotation control.
- Audio track selection.
- Video information.

The top bar should disappear automatically during playback and reappear when the user taps the screen.

4.3 Center Playback Controls

Provide:

- Large play/pause.
- Rewind.
- Fast forward.
- Seek feedback.
- Tap-to-show controls.
- Double-tap seek zones.
- Proper control visibility timeout.

All controls must be functional.

4.4 Bottom Playback Panel

Create a modern playback panel containing:

- Current time.
- Total duration.
- Interactive seekbar.
- Buffered progress.
- Play/pause.
- Previous/next.
- Playback speed.
- Subtitle selection.
- Audio track.
- Volume or mute.
- Fullscreen.

Avoid overcrowding.

Use progressive disclosure: advanced controls should open a separate control sheet.

4.5 Professional Seekbar

Requirements:

- Clear current progress.
- Buffered progress.
- Accurate time labels.
- Smooth dragging.
- Touch-friendly dimensions.
- Preview thumbnail during seeking if feasible.
- No unnecessary background polling.
- Restore playback correctly after seek.

5. PREMIUM GESTURE SYSTEM

Audit current gestures and remove conflicts.

Recommended gesture map:

- Single tap: show/hide controls.
- Double tap left: rewind.
- Double tap right: fast-forward.
- Center double tap: play/pause.
- Horizontal drag: seek.
- Vertical drag left: brightness.
- Vertical drag right: volume.
- Long press: temporary speed boost.
- Two-finger or pinch gesture: zoom mode where appropriate.

Provide gesture settings:

- Enable/disable each gesture.
- Adjustable seek interval.
- Adjustable long-press speed.
- Reset to defaults.

Every gesture must have clear visual feedback.

Avoid accidental seek or volume changes during ordinary screen interaction.

6. 3D SPATIAL AUDIO ENGINE — P0/P1

The existing distinctive 3D audio characteristic must be investigated and preserved.

First discover whether the current repository has a genuine DSP implementation or only basic volume/mute controls.

Do not call basic stereo volume changes a 3D audio engine.

Develop a configurable audio enhancement architecture using the supported Android audio APIs and legally usable dependencies.

Potential processing modules:

1. Stereo enhancement.
2. Spatial width.
3. Bass enhancement.
4. Treble adjustment.
5. Equalizer.
6. Dialogue enhancement.
7. Dynamic range control.
8. Loudness normalization.
9. Balance adjustment.
10. Preset-based sound profiles.

Suggested presets:

- Natural.
- Cinema.
- Wide Stereo.
- Music.
- Bass.
- Vocal.
- Podcast.
- Night Listening.
- Custom.

Important implementation requirements:

- Prefer supported Media3 audio processing integration.
- Evaluate Android audio-effect APIs and their session/device compatibility.
- Avoid attaching multiple conflicting equalizers.
- Avoid excessive DSP processing.
- Detect unsupported processing capabilities.
- Respect Bluetooth and wired audio routing.
- Avoid clipping.
- Prevent excessive gain.
- Maintain original sound when enhancement is OFF.
- Provide true bypass.
- Allow user intensity adjustment.
- Gracefully disable unsupported effects.

Do not fake surround sound.

A stereo widening effect must be described as a stereo enhancement, not true multichannel spatial audio.

Use actual spatial rendering only when the playback output device and platform support it.

Do not force an effect that makes mono content sound distorted.

Audio enhancement must not be applied twice.

7. DEDICATED AUDIO PLAYBACK MODE

Implement a polished Audio Mode.

When the user chooses background audio mode:

- Hide the video surface.
- Keep audio playback active.
- Display a proper audio interface when the app is open.
- Provide album-art or a clean visual fallback.
- Display title and file details.
- Provide playback controls.
- Provide seekbar.
- Provide playback speed where supported.
- Provide repeat and shuffle.
- Provide next/previous.
- Provide audio enhancements.
- Provide sleep timer.

The background service must own the playback session.

Do not use a hidden video surface as a substitute for background audio architecture.

8. PLAYER LIBRARY AND DISCOVERY

Evaluate whether the existing gallery can support an improved video library without damaging photo functionality.

Recommended additions:

- Dedicated Videos tab.
- Audio tab.
- Recently played.
- Continue watching.
- Favorites.
- Folders.
- Search.
- Duration filtering.
- Sorting by name/date/size/duration.
- File metadata.
- Resume playback.
- Recently added.
- Playlist creation.
- Audio/video category filtering.

Do not force a large architectural change if the current architecture already provides these capabilities.

9. SUBTITLE AND AUDIO TRACK SUPPORT

Implement or improve:

- Embedded subtitle tracks.
- External subtitle files.
- Track selection.
- Subtitle synchronization.
- Subtitle size.
- Subtitle color.
- Background opacity.
- Subtitle positioning.
- Multiple audio track selection.
- Audio channel details where available.

Unsupported subtitle formats must show a clear explanation rather than silently failing.

10. PLAYBACK COMPATIBILITY

Build a test matrix for actual devices and formats.

Inspect and test:

- MP4.
- MKV.
- WebM.
- AVI where supported.
- MOV.
- Common audio formats.
- High-resolution media.
- Variable frame rate.
- Rotation metadata.
- Embedded subtitles.
- Multiple audio tracks.
- Corrupted and partially downloaded files.

Do not promise format support without decoding validation.

Handle unsupported codecs and decoder errors gracefully.

11. PICTURE-IN-PICTURE AND MULTITASKING

Evaluate Android PiP support.

Where properly supported:

- Add PiP entry.
- Support play/pause.
- Handle aspect ratio.
- Handle background transitions.
- Restore normal fullscreen.
- Restore player state.
- Prevent duplicate playback instances.

Do not force PiP when it damages the user experience.

12. ACCESSIBILITY AND LOCALIZATION

Provide:

- Hindi and English interface support.
- TalkBack content descriptions.
- Large touch targets.
- Scalable text.
- Accessible contrast.
- Reduced motion.
- Clear focus indicators.
- Adjustable control visibility.
- Proper audio labels.

Never rely only on color to indicate player state.

13. POWER, THERMAL AND PERFORMANCE

Follow the repository's ULTRA-LOW POWER & RELIABLE 24/7 OPERATION engineering standard if present.

Priority:

1. Device safety and Android policy.
2. Minimum battery consumption.
3. Reliable playback.
4. Correct lifecycle and recovery.
5. Low memory usage.
6. Rendering performance.
7. Visual effects.

Requirements:

- No busy loops.
- No permanent unnecessary wake locks.
- No duplicate playback engines.
- No repeated unnecessary metadata queries.
- No video rendering in audio-only background mode.
- Release unused surfaces.
- Release DSP resources.
- Avoid excessive waveform animations.
- Stop visualizers when not visible or explicitly needed.
- Use bounded buffers.
- Avoid UI updates while the screen is off.
- Measure actual battery impact.

Thermal conditions must override optional visualization and DSP enhancements when needed.

14. SECURITY AND PRIVACY

Audit:

- Media URI permissions.
- ContentResolver use.
- File access.
- Exported activities.
- FileProvider.
- Storage permissions.
- Notification content.
- Logs.
- Dependencies.

Use minimum necessary permissions.

Never upload local media or metadata without explicit user consent and a genuine documented feature requirement.

Preserve private media access and existing Gallery security features.

Do not remove privacy protections during redesign.

15. SETTINGS REDESIGN

Create a coherent Player Settings section:

Playback:

- Autoplay.
- Resume last position.
- Playback speed.
- Loop.
- Background playback.
- Default video scale.

Audio:

- 3D enhancement.
- Stereo width.
- Equalizer.
- Sound presets.
- Bass and treble.
- Audio balance.
- Loudness normalization.

Controls:

- Gesture configuration.
- Control hide timeout.
- Double-tap seeking interval.
- Brightness/volume gesture.

Display:

- Fullscreen.
- Orientation.
- Aspect ratio.
- Subtitles.
- Picture-in-picture.

Power:

- Audio-only background mode.
- Reduced visual effects.
- Disable unnecessary animation.

Settings must persist correctly and must be backed by real functionality.

16. REQUIRED TESTING

Create automated and manual test coverage.

Playback tests:

- Start.
- Pause.
- Resume.
- Seek.
- End of file.
- Repeat.
- Shuffle.
- Speed change.
- Orientation change.
- Activity recreation.

Background tests:

- Turn screen off.
- Lock screen.
- Open another app.
- Switch to another app.
- Notification controls.
- Headphone removal.
- Bluetooth disconnect.
- Audio focus interruption.
- Notification permission denial.
- Process recreation.
- User stop action.

Audio tests:

- Mono content.
- Stereo content.
- Low-volume content.
- High-volume content.
- Clipping detection.
- DSP bypass.
- Preset switching.
- Bluetooth output.
- Wired headset.

UI tests:

- Short portrait screen.
- Large display.
- Landscape.
- Cutout devices.
- Gesture interaction.
- Fullscreen.
- Large accessibility text.

Performance tests:

- Long-duration playback.
- Memory leaks.
- Surface lifecycle.
- Battery consumption.
- Decoder failures.
- Thermal conditions.

Use Android Studio Profiler, Perfetto and supported Media3 diagnostics where applicable.

Tests must be executed. Do not report unexecuted tests as passed.

17. IMPLEMENTATION PHASES

STEP 01 — Full source audit and detailed report.

STEP 02 — Correct background playback and MediaSession architecture.

STEP 03 — Fix ExoPlayer lifecycle and screen-off playback behavior.

STEP 04 — Rebuild video player screen and controls.

STEP 05 — Improve gestures and seekbar.

STEP 06 — Implement and validate 3D/spatial audio pipeline.

STEP 07 — Dedicated Audio Mode.

STEP 08 — Subtitle and audio track improvements.

STEP 09 — Library and playlist enhancements.

STEP 10 — Accessibility, themes and settings.

STEP 11 — Power and thermal optimization.

STEP 12 — Full QA, device testing, CI and release verification.

Fix P0 and P1 reliability issues before adding decorative features.

18. UI ACCEPTANCE CRITERIA

The redesigned player must demonstrate:

- Video remains the primary focus.
- No overlapping controls.
- Seekbar is accurately positioned.
- Time labels are readable.
- Fullscreen works correctly.
- Screen rotation does not reset playback unexpectedly.
- Controls are reachable with one hand.
- Lock-screen playback controls work.
- Audio mode looks like a proper audio player.
- Audio enhancement settings are real and testable.
- Hindi and English layouts are consistent.
- No unnecessary screen refresh while playing audio in the background.

19. GIT AND SOURCE CONTROL RULES

- Inspect current branch and working-tree changes.
- Preserve all existing user changes.
- Never rewrite main history.
- Create a dedicated feature branch.
- Do not merge.
- Do not change package identity or signing secrets.
- Do not remove valid Gallery features.
- Do not add paid dependencies.
- Do not introduce unnecessary SDKs.
- Build and test after every major phase.
- Open a detailed Pull Request for review.

Suggested branch:

"feature/netra-video-player-experience"

20. FINAL REPORT

Submit:

1. Complete technical audit.
2. Confirmed P0/P1/P2/P3 findings.
3. Exact file references.
4. Architecture diagram.
5. UI redesign summary.
6. Screenshots of actual working player screens.
7. Background playback evidence.
8. Audio DSP capability and test evidence.
9. Battery/performance comparison.
10. Automated test results.
11. Device compatibility matrix.
12. Security and privacy results.
13. List of modified files.
14. Remaining limitations.
15. Feature branch link.
16. Pull Request link.

Use these honest status labels:

VERIFIED
PARTIALLY VERIFIED
NOT VERIFIED
FAILED
BLOCKED
NOT APPLICABLE

Do not claim the project is ready for release unless the required tests and evidence support that conclusion.

FINAL PRODUCT PRINCIPLE

NETRA VIDEO PLAYER SHOULD BE A COMPLETE VIDEO AND AUDIO EXPERIENCE.

PREMIUM VIDEO PLAYBACK.
RELIABLE BACKGROUND AUDIO.
GENUINE, CONTROLLED AUDIO ENHANCEMENT.
INTUITIVE VISUAL DESIGN.
LOW POWER CONSUMPTION.
CORRECT ANDROID LIFECYCLE.
PRIVACY-FIRST MEDIA HANDLING.

Do not deliver only a redesigned screen. Deliver a properly functioning player.
