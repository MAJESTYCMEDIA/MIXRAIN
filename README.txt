MIXRAIN 3.0 — Mobile Recording Studio

This build expands the original single-file MIXRAIN app.

Included: redesigned responsive interface; input device refresh and active-track diagnostics; AudioWorklet capture in stereo where the browser supplies stereo; multi-track clips; separate take library; track volume/pan/mute/solo; count-in; beat import; functional Web Audio high-pass, tone EQ, gate, compressor, de-esser approximation, waveshaper saturation, chorus, delay, convolution reverb and output limiter; starter chains; offline WAV mix and track exports; local IndexedDB persistence; JSON backup and restore; offline service worker.

INSTALL
1. Back up your current GitHub repository.
2. Replace index.html and sw.js in the repository root with these files.
3. Commit changes and allow GitHub Pages to publish.
4. On iPhone, open the site in Safari, refresh the page, and if necessary remove the old Home Screen shortcut and add it again.
5. Connect the USB mic, tap Refresh, choose the input, Connect input, and verify the meter and diagnostics.

IMPORTANT LIMITATIONS
- iOS Safari controls USB audio routing. The app can request and report the active browser input, but cannot force iOS to route a USB mic if the operating system does not expose it. A powered Lightning-to-USB 3 Camera Adapter or powered hub may be required with iPhone 13 Pro Max.
- Browser-based processing is not a substitute for native low-latency audio hardware or a full commercial DAW. Keep the page open during recording. Long sessions may be memory-intensive.
- Pitch correction, time stretching, advanced spectral noise removal, automation lanes, clip split/move UI, true-peak oversampled limiting, ZIP packaging of stems, and collaborative/cloud sync are not implemented in this build. Controls are not shown for these unfinished features.
- The de-esser here is a high-shelf reduction approximation, not a dedicated split-band dynamic de-esser. The gate uses a dynamics-compressor expander-like setting.
- Offline rendering uses a Web Audio compressor as a safety limiter approximation; it is not an oversampled true-peak limiter.
- Browser export of stems downloads separate synchronized WAV files; it does not yet create a ZIP archive.

TESTING
Run on HTTPS in current Safari or Chrome. Test a short recording first, then playback, save/reload, and exports. Check that the input meter responds to the intended USB mic. If Voice Memos also fails to receive the mic, troubleshoot the adapter/power/iOS route before attributing it to MIXRAIN.
