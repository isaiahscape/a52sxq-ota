# 30-Dec-2026 (build 1831)

- Fixed black bars beside portrait-only apps, such as Messenger, in bubbles in landscape
- Moved charging control and charging speed higher up in Battery settings
- Settings search no longer lists tap and lift gestures the phone doesn't support
- Fixed a memory bug when reading NTFS drives

# 29-Dec-2026 (build 0843)

- Fixed a media service crash that stopped some video thumbnails from loading, mostly 4K ones
- Incremental updates now always include the ROM's kernel, so the phone still boots after updating from a custom kernel. Flash your custom kernel again after each update if you use one

# 29-Dec-2026 (build 0701)

**System**
- Initial PixelOS 17.2 build (Android 17 QPR2)
- December 2026 security patch
- Added NectarLink with its system service, so its elevated features work without ADB, Shizuku or root
- Added PixelOS System updates, using its own update list for this device

**Calls**
- Added an open source IMS stack for VoLTE, Wi-Fi calling and video calls
- Video calls are enabled for Smart, TNT, Globe and DITO
- The 4G Calling switch now shows on carriers that hide it
- Calls the network refuses over VoLTE now retry over 2G or 3G
- Vo5G is off by default and remembers your choice on both SIMs

**Audio**
- Switched to the open source audio HAL and speaker amplifier driver
- Fixed audio freezing for a few seconds when the speaker mutes
- Dropped Samsung Sound Booster, which made media too loud at the lowest volume

**Display**
- Reworked the brightness curve, up to 800 nits in high brightness mode
- Removed the time limit for high brightness mode and added thermal protection for it
- Added a black ring around the front camera to stop light reflections
- Adjusted status bar, quick settings and rounded corner sizes

**Device**
- Switched to the open source AIDL radio HAL
- Charging control now uses Samsung's slate mode
- Fixed Wi-Fi connection failures caused by choosing a security type the phone doesn't support
- Screen now turns off when closing a flip cover
- Dropped Samsung Doze gestures for now
- Updated device blobs from A528BXXSBGYI4 and common blobs from A736BXXSCGZH1
- Kernel 5.4.302, based on LineageOS, with newer BPF features backported for Android 17

**Known issues**
- Calls over VoLTE and video calls are experimental and depend on your carrier
- Video calls on Globe and DITO haven't been tested
- Some video thumbnails may not load
