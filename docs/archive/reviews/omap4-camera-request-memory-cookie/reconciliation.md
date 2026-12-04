# Reconciliation: hardware_ti_omap4 #12, round 1

Head read: c28bb46. Reviewers: codex, agy, grok (grok's first two launches failed: --add-dir unsupported, then an empty exit; the third read the inlined brief). Fix commit: 5e81171.

| # | Finding (reviewers) | Disposition | Evidence |
|---|---|---|---|
| 1 | bufferFd is OMX_U32, so the >= 0 guard is always true (all three) | Fixed in 5e81171: signed read | memplugin.h:96; host -Wtype-limits reproduces |
| 2 | MemPlugin_ION_Open accepts a negative ion_open() result as a client (codex, agy) | Fixed in 5e81171: memClient <= 0 rejected, 0 kept as the no-client value | memplugin_ion.c |
| 3 | DCC_Init leaks the buffer when the second read_DCCdir fails (all three) | Fixed in 5e81171 | omx_proxy_camera.c |
| 4 | Glue double-closes the descriptor on SetParameter failure (codex, agy, grok) | Fixed in 5e81171; the path is compiled out on tuna (DOMX_TUNA), so jobs 752 and 754 never compiled it | proxy_camera_android_glue.c:78-128 |
| 5 | releaseRecordingFrame races stopRecording on the metadata maps and pHandle (all three) | Open. 5e81171 took mRecordingLock in the release path; the Advisor pointed out that the notifier holds that lock across mDataCbTimestamp(), so a timestamp callback that returns only after the release deadlocks. Reverted in 474de1b; recorded in residual risk | AppCallbackNotifier.cpp:1185-1272 |
| 6 | Late release after stop drops the clone (CameraHal mRecordingEnabled gate) (codex, agy) | Boundary: pre-existing CameraHal gate; recording path not exercised on device (no recording test); recorded in residual risk | CameraHal.cpp:2994-2997 |
| 7 | JPEG cancel does not join the encoder; canceled capture frame not returned; encoder flags unsynchronized (codex, agy, grok) | Boundary: pre-existing encoder threading design; still capture not exercised by the probe; narrowed the PR claim and recorded in residual risk | AppCallbackNotifier.cpp:2017-2043, 160-161 |
| 8 | -38 labeled EPIPE (all three) | Fixed in PR body: -38 is INVALID_OPERATION (ENOSYS value); the departed-consumer EPIPE (-32) surfaces as -38 through the HAL status mapping | errno table; libtiutils Status.h |
| 9 | OMAP_ENHANCEMENT_CPCAM metadata allocator passes NULL cookie (codex, agy, grok) | Refuted for tuna: no tuna makefile defines OMAP_ENHANCEMENT_CPCAM (grep of device/, hardware/ti/omap4, vendor/); compiled out | camera/Android.mk:212 |
| 10 | Process-global DCC state; second sensor skips DCC (agy, grok conjecture) | Open hypothesis, outside this PR's mechanism: cheapest test is front then back camera in one provider process with DCC_Init logging | omx_proxy_camera.c:82-90, 333-353 |
| 11 | Uninitialized AppCallbackNotifier callbacks before set_callbacks (agy) | Refuted: CameraHal.cpp:4243 uses new AppCallbackNotifier(), and the class declares no constructor (only ~AppCallbackNotifier, CameraHal.h:682), so value-initialization zero-initializes the callback members | CameraHal.cpp:4243, CameraHal.h:682 |
| 12 | c28bb46 body unwrapped (all) | Force-push boundary | git log |

Device check of 5e81171 (job 752 merge onto d3a1b39, camera.omap4 00b857d5, libdomx 98b7897b, camera proxy 49e556d4): camera-fd-cycles.sh 6 cycles, 6 of 6 streamed, 0 fatal, idle descriptors 23 flat: PASS.

Head after the round: 474de1b (job 754 merge 08a85bd: camera.omap4 2c793f65, byte-identical to the earlier device-tested build; libdomx 98b7897b; camera proxy 49e556d4): camera-fd-cycles.sh 4 cycles on the job 753 kernel, 4 of 4 streamed, 0 fatal, 23 flat: PASS.

Advisor (round 1): items 1-3, 8, 9 confirmed; item 5 reverted as above; item 11 checked against the source. Fixes landed while grok's third launch was still reading the c28bb46 checkout; grok's line numbers refer to c28bb46.

Follow-up: rows 2-4 are error paths no run reaches (implemented, unverified on device; row 1 is reached by every handle-only free). Row 8's -32 to -38 mapping is marked hypothesis in the PR body: the retained logs hold no line showing it.
