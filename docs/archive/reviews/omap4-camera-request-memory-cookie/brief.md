# Brief: android_hardware_ti_omap4 pull request 12 at c28bb46160645258697113de021ecbc90005107c

Read first: the workspace AGENTS.md, then the sections "Comments, commits and pull-request detail" and "Reviews and merges detail" of workspace/reference.md, then any AGENTS.md in the repository. Work read-only: change no file except your report; never commit, push, stash, fetch, or touch a device; spawn no subagents; use no MCP tools. You may run git, grep, rg, and compilers for a syntax check in a scratch directory outside every repository. Keep each command under 5 minutes.

Material:
- The working directory is a checkout of the pull request head c28bb46160645258697113de021ecbc90005107c (branch fix/omap4-camera-request-memory-cookie).
- The exact pull request diff is pr.diff (from gh pr diff); read it first, since the local base ref may be stale. Read surrounding code in the checkout.
- The pull request body is pr-body.md.

## Claims under review (each is a claim, not a fact; justify or falsify it)

1. Every mRequestMemory() call in camera/AppCallbackNotifier.cpp passes mCallbackCookie, the cookie the HIDL device 1.0 wrapper registers in set_callbacks(); the old NULL made sGetMemory dereference NULL+0x8c. Status: measured tombstone plus source. Falsifier: a remaining NULL-cookie call or a callback path that runs before the cookie is set.
2. The recording handle, JPEG encoder buffers and EXIF table each have one owner that frees them, under the notifier lock where the callback thread can race. Falsifier: a double free, use after free or leak on an error path or on stopPreview/release ordering.
3. DCC_Init (domx/omx_proxy_component/omx_camera/src/omx_proxy_camera.c) reuses the component's open ION client (opens one only when nMemmgrClientDesc == 0), DCC_DeInit frees the buffer with its bufferFd, mapping flag and allocated size, and MemPlugin_ION_Free (domx/domx/plugins/memplugin_ion.c) closes only a descriptor >= 0; every handle-only free sets bufferFd = -1. Status: source plus measured (idle descriptors flat at 23 over cycles; before, +2 per cycle). Falsifier: any MemPlugin_Free caller left with an uninitialized bufferFd (grep all callers, including proxy_camera_android_glue.c and paths DOMX_TUNA compiles out), a client closed while still shared, or a static size that is wrong when two DCC buffers coexist.
4. 12 open/close cycles streamed with 0 provider crashes; back camera with a lit scene not run. Status: measured. Falsifier: a reason the cycle test misses a path the back camera uses.
5. queueBuffer -38 and connectHelper -38 are harmless (teardown EPIPE and the HAL1 rotate-and-crop probe). Status: measured logs plus inference.

## Questions to answer

- Defects: code, comments and commit messages, with file:line. Check comments against the workspace comment rules (no provenance, no stock-vendor product names as reasons, evidence class marked).
- Missing cases: error paths, concurrency, ownership and cleanup the change does not cover.
- Conjecture: a related defect the same mechanism predicts elsewhere in the tree, with its falsifier and cheapest test.

Report ranked by consequence, every finding tied to a file:line or a command with its output, each marked proved, computed, measured or hypothesis. Print the report as your answer, under 150 lines.
