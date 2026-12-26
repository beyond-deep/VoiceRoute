# VoiceRoute Software Introduction

**VoiceRoute** is an audio routing and virtual microphone tool running on Android phones. It can disguise the sound of specified apps or local audio files as microphone input for other apps, and supports mixing in real microphone voice.

> Current version: 2.0  
> Package name: `com.zhuansheng.app`  
> System requirements: Android 12 and above (minSdk 31)

---

## 1. What the Software Does

Many apps only accept microphone input, such as voice calls, online meetings, recording, live streaming, or in-game voice chat. VoiceRoute's approach is to create a system-visible virtual microphone channel:

1. Capture sound from a specified app or audio file;
2. Process the audio according to the target virtual microphone format;
3. Write the sound into the virtual microphone;
4. When other apps open the microphone, they receive the audio routed by VoiceRoute.

This enables you to:

- Send local music, recordings, or video audio into the microphone;
- Send audio played by an app into a voice call or recording;
- Mix real microphone voice into app audio;
- Monitor the original audio through the phone speaker at the same time;
- Perform software-level audio routing on phones without a physical sound card or audio cable.

---

## 2. Main Features

### 1. Audio Source Selection

- **App audio**: Select an installed app on the phone, capture the sound it plays, and route it to the virtual microphone.
- **File audio**: Select local audio files, supports playlists, and synthesizes virtual microphone input from file content.

### 2. Virtual Microphone and Audio Processing

- Supports matching settings for microphone sample rate and channel count.
- Supports different target formats such as mono/stereo.
- Supports PCM16 and floating-point PCM mixing processing.
- When playing files, writes to the virtual microphone in real time through the Media3 audio processing chain.
- App audio mode writes to the virtual microphone through a PCM transfer thread.

### 3. Microphone Voice Capture

You can enable **Microphone Voice Capture** in "Settings → Playback":

- Uses the phone's real microphone to capture the user's voice;
- Mixes the voice with app audio before sending it to the virtual microphone;
- Requests the `RECORD_AUDIO` recording permission;
- Supports the microphone foreground service type required for continued capture after the app goes to the background;
- Supports mono microphone capture, compatible with devices that do not support stereo MIC.

When enabled, apps receiving the virtual microphone will hear "source audio + your voice" at the same time.

### 4. Speaker Monitoring

You can enable **Simultaneous Speaker Playback**:

- The original audio continues to be sent to the virtual microphone;
- A copy of the original audio is also played through the phone speaker;
- Makes it easy to confirm the content currently being routed.

### 5. Permission Providers

VoiceRoute requires elevated permissions to create virtual audio routing, and supports multiple authorization methods:

| Method | Description |
|---|---|
| Shizuku | Authorize through an installed Shizuku |
| ADB Wireless Debugging | Pair and connect using Android wireless debugging |
| System/other authorized environment | Available when audio routing capability has already been obtained through the system or an existing authorized environment |

### 6. Wireless Debugging Advanced Options

The "Advanced Options" in the wireless debugging card support manual fallback:

- **Pairing port**: Enter the port shown in the system's "Pair device with pairing code" dialog;
- **6-digit pairing code**: Enter the 6-digit pairing code shown by the system;
- **Pair and connect**: Use the pairing port and pairing code to complete native SPAKE2 pairing, then continue connecting;
- **Connection port**: Enter the connection port shown on the system wireless debugging details page;
- **Connect using connection port**: Skip mDNS auto-discovery and establish an ADB TLS connection directly with the specified connection port.

Advanced options are only recommended when auto-discovery fails; when pairing manually, please display the system settings and this page in split screen, and keep the system pairing dialog open.

### 7. Notification Customization

- Supports custom notification title, artist, and notification content fields;
- Supports adjusting the notification display style to better match personal preferences for audio playback status.

### 8. Interface Settings

- **Language**: Chinese / English switch.
- **Appearance**: Light / Dark switch, light by default.
- The dark theme uses a low-contrast, eye-friendly dark gray palette:
  - Background base color `#121418`, not pure black;
  - Primary text `#E6E8EC`;
  - Secondary text `#A6ADB8`;
  - Accent color `#8AB4F8`;
  - Surface levels transition progressively from `#121418` to `#252931`;
  - Cards use a subtle 1px border to distinguish levels.

---

## 3. Basic Usage Flow

1. Install and open VoiceRoute.
2. On the start page, select a permission provider:
   - If Shizuku is already available: select Shizuku and authorize;
   - Wireless debugging: tap "Connect and Continue", enable wireless debugging on the system wireless debugging page and complete pairing;
   - After pairing succeeds, return to VoiceRoute and tap "Connect and Continue" again to complete the connection.
3. Select the audio source:
   - Select "App", then choose the app whose sound you want to capture;
   - Or select "File", then choose a local audio file.
4. Adjust as needed in "Settings":
   - Match sample rate;
   - Match channels;
   - Output format;
   - Simultaneous speaker playback;
   - Microphone voice capture;
   - Theme and language.
5. After tapping Start, open the target app that needs to use the microphone and set its microphone input to the system microphone (VoiceRoute's virtual microphone channel).

> Recording policies vary across phone systems and target apps; if the target app does not recognize the virtual microphone, first confirm that the permission provider has been successfully activated, then check the target app's recording source settings.

---

## 4. Main Permissions

| Permission | Purpose |
|---|---|
| `RECORD_AUDIO` | Microphone voice capture |
| `CAPTURE_AUDIO_OUTPUT` | Capture app/system audio |
| `MODIFY_AUDIO_ROUTING` | Audio routing and virtual microphone-related processing |
| `FOREGROUND_SERVICE` | Keep audio playback and routing running in the foreground |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Media playback foreground service |
| `FOREGROUND_SERVICE_MICROPHONE` | Background voice capture foreground service |
| `POST_NOTIFICATIONS` | Display playback/pairing notifications |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Wireless debugging and local ADB connection |
| `QUERY_ALL_PACKAGES` | Display the list of selectable audio source apps |
| `moe.shizuku.manager.permission.API_V23` | Communicate with Shizuku |

---

## 5. Privacy and Usage Boundaries

- Audio capture, mixing, and virtual microphone writing are all performed locally on the device and do not rely on cloud audio services.
- The app has no account system, and audio is not actively uploaded to remote servers.
- Network permissions are mainly used for wireless debugging pairing and local ADB connections.
- Please use the audio routing feature only on devices, apps, and audio content that you own or are authorized to use.
- Please comply with local laws and regulations as well as the terms of service of target apps, and do not use this tool for unauthorized recording, impersonation, or other illegal purposes.

---

## 6. FAQ

### Q1: Why doesn't it connect automatically after wireless debugging pairing succeeds?

VoiceRoute's pairing and connection are two separate steps: after pairing succeeds, you need to return to the app and tap "Connect and Continue" again. The app will then separately discover the wireless debugging connection port and establish a TLS connection. This way, the pairing phase is only responsible for pairing and will not accidentally trigger the system device picker.

### Q2: Why are two ports required in Advanced Options?

The system wireless debugging page shows two different ports:

- **Pairing port**: Shown in the "Pair device with pairing code" dialog, used for SPAKE2 pairing;
- **Connection port**: Shown on the wireless debugging details page, used for ADB TLS connection.

You do not need to fill them in when auto-discovery works normally; you only need to fill them in manually when mDNS is unavailable or auto-discovery fails.

### Q3: Why can't I hear my own voice after enabling Microphone Voice Capture?

Please confirm:

1. VoiceRoute has been granted recording permission;
2. The "Microphone Voice Capture" switch in Settings is turned on;
3. The app's foreground service has started properly;
4. The target app is using VoiceRoute's virtual microphone rather than another built-in microphone device.

If the problem persists, you can check logs related to `AudioEnhancer` and `PcmTransferJob` via system logs; background microphone and concurrent recording restrictions vary across phone brands.

### Q4: Why isn't Dark Mode pure black?

The dark theme uses near-black dark gray `#121418`, softened gray-white text, and progressively brighter surface colors to reduce visual fatigue caused by a pure black background with high-contrast text, while ensuring text readability.

### Q5: Can voice/recording apps use it?

It depends on the recording source used by the target app and the system audio policy. VoiceRoute creates a virtual microphone channel, but some apps may force the use of a specific microphone or enable hardware audio processing; in such cases, you need to adjust the recording source in the target app or system settings.

---

## 7. Version Information

- Software name: VoiceRoute
- Current version: 2.0
- App package name: `com.zhuansheng.app`
- Minimum system: Android 12 (API 31)
- Target SDK: 36
- Main technologies: Kotlin / Jetpack Compose, Android Media3 (ExoPlayer), AudioRecord / AudioTrack, ADB protocol, Shizuku, SPAKE2 native pairing library
