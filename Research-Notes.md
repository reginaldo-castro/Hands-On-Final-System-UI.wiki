# # RotationPolicy
frameworks/base/core/java/com/android/internal/view/RotationPolicy.java provides helper functions for configuring the Android display rotation policy. It determines whether rotation is locked using Settings.System.ACCELEROMETER_ROTATION and communicates with the WindowManager service through IWindowManager.freezeRotation() and thawRotation(). The class does not directly handle sensor orientation or media playback, suggesting that the context-aware video condition should be integrated at a deeper rotation-decision point rather than directly into RotationPolicy.

# # PhoneWindowManager:
frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java is involved in the system's rotation update flow, but in this AOSP version it does not contain the main rotation-decision logic. Instead, it maintains a reference to DisplayRotation through mDefaultDisplayRotation and delegates rotation updates through updateRotation(). This indicates that the context-aware rotation condition should be investigated further within DisplayRotation rather than implemented directly in PhoneWindowManager.

**DisplayContent:** 
frameworks/base/services/core/java/com/android/server/wm/DisplayContent.java determines the orientation requested by the current application/window through getOrientation(). The resulting orientation is passed to DisplayRotation.updateOrientation(). In particular, SCREEN_ORIENTATION_UNSPECIFIED allows the display to respect sensor-based rotation. Therefore, DisplayContent determines the application's orientation request, while the actual decision about whether sensor rotation should be applied is handled deeper in DisplayRotation.

**DisplayRotation:** 
frameworks/base/services/core/java/com/android/server/wm/DisplayRotation.java is the main component responsible for determining the display's rotation. Its updateOrientation() method updates the current application orientation and ultimately invokes rotationForOrientation(), which calculates the appropriate display rotation based on application orientation, user rotation settings, docking state, sensor input, and other system policies.

**Orientation sensor activation:** DisplayRotation.needSensorRunning() determines whether the orientation sensor should be enabled. It considers factors including fixed user rotation, foldable-device restrictions, application sensor orientation modes, dock state, rotation lock, and whether auto-rotation is supported. This provides a second possible integration point for the context-aware rotation requirement: the sensor could potentially be enabled only when video playback is active. However, disabling the sensor entirely may interfere with other existing rotation behaviors, so this approach requires further investigation.

**Current research direction:** The investigation therefore moves from the general rotation policy toward the media playback subsystem. The remaining question is how the system can reliably determine that a **video is actively playing,** rather than merely detecting that some media (such as music or audio) is playing. Android's media/session and playback-state mechanisms will therefore be investigated before selecting the final integration point.

**MediaSession and PlaybackState**

The investigation first examined Android's media session framework, including MediaSessionRecord, MediaController, MediaSessionManager, and MediaMetadata. MediaSessionRecord maintains playback states such as STATE_PLAYING, but these states represent general media playback and do not distinguish video playback from audio playback. MediaMetadata provides information such as title, artist, and duration, but no direct video-content indicator was identified in this AOSP version. Therefore, MediaSession and PlaybackState alone cannot reliably determine whether a video is actively playing.

**MediaSession experiment**

A video playback test was performed using the AOSP emulator and the Gallery application (com.android.gallery3d). The video was copied to the emulator and played while monitoring adb shell dumpsys media_session. During playback, Gallery appeared under the "Audio playback" section, but no corresponding MediaSession was present in the session stack. After pausing the video, Gallery remained listed under audio playback. This indicates that MediaSession does not provide a reliable system-wide indication of active video playback in the tested AOSP environment.

**MediaPlayer and NuPlayer**

The investigation was then extended to the lower-level media playback framework. The playback path was traced from MediaPlayer through NuPlayerDriver to NuPlayer and its media sources. MediaPlayer.TrackInfo defines MEDIA_TRACK_TYPE_VIDEO, showing that the media framework can distinguish video tracks internally. However, the existence of a selected video track does not necessarily mean that the video is currently playing, so this information alone is insufficient for the rotation condition.

**NuPlayer playback state**

NuPlayer maintains internal playback information such as mStarted, mPaused, and mPausedForBuffering. In addition, NuPlayerDriver::isPlaying() returns true when mState == STATE_RUNNING && !mAtEOS. This provides a more direct indication of whether a media player is actively playing.

Video rendering surface

MediaPlayerService::Client also maintains mConnectedWindow, which is associated with the video output surface through setVideoSurfaceTexture(). This suggests that combining an active playback state with the presence of a connected video surface could provide a stronger indication of active video playback than MediaSession alone. However, this approach still requires further investigation to determine how the information can be exposed system-wide and associated with the application currently in focus.

**MediaPlayerService**

MediaPlayerService maintains a collection of media player clients through mClients, and each client contains information about its media player and connected video window. However, the existing client enumeration identified during the investigation is primarily used by the service's dump() functionality. The current IMediaPlayerService Binder interface also does not provide a direct method such as isVideoPlaying() or getActiveVideoPlayers(). Therefore, further investigation is required to determine whether an appropriate bridge between the media subsystem and WindowManager can be implemented.

MediaPlayerService::Client stores an AttributionSourceState in mAttributionSource. The AttributionSourceState contains the application's packageName, uid, and pid. When a new media player client is created, MediaPlayerService verifies the caller's PID and UID using IPCThreadState::self()->getCallingPid() and getCallingUid() before creating the Client. This indicates that the media subsystem already maintains information that can be used to associate a media player with its originating application. The remaining investigation is to verify whether packageName is consistently populated and determine how this information could be exposed to WindowManager for comparison with the currently focused application.

**Battery video tracking**

The investigation also examined kBatteryDataTrackVideo in IMediaPlayerService.h. The flag is used by MediaPlayerService::BatteryTracker to maintain video usage time through videoLastTime and videoTotalTime. However, the explicit uses found in the current AOSP tree are associated with StagefrightRecorder, and the mechanism is intended for media usage/battery accounting rather than providing a live system-wide video playback state. Therefore, it is not currently considered a suitable primary mechanism for context-aware rotation.

**Current research direction**

The investigation currently points toward the MediaPlayer/NuPlayer subsystem as the most promising source of video playback information. The framework provides access to video track information, player playback state, the video rendering surface, and the originating application's identity. The remaining challenge is to determine how to reliably associate an active video player with its owning application and connect this information to the currently focused application in WindowManager/DisplayRotation without relying on application-specific hardcoding.