# AI Webcam Device Detection for Online Exams

This update adds browser-side AI object detection to the existing online exam flow.

## Behaviour
- A student must grant webcam permission before an online exam starts.
- The lightweight COCO-SSD Lite model is loaded in the student's browser.
- The camera preview and monitoring status are shown in the exam workspace.
- Detection runs locally on a reduced camera stream (ideal 640x480, approximately 4–5 checks/second); video frames are not uploaded to Flask or Cloudflare.
- A detected supported restricted class triggers one request to the existing violation endpoint. The server records the violation, saves the latest answer snapshot, grades the attempt and marks it submitted in the same request.
- Camera tracks stop after successful submission or when exam startup fails.

## Supported pretrained classes
`cell phone`, `laptop`, `tv`, `remote`, `keyboard`, `mouse`.

The stock COCO-SSD model does not have a dedicated `tablet` or generic "all electronics" class. It cannot reliably identify every electronic device, distinguish ownership/use, or prove that a student took a photo. New device categories require a separately trained model and validation dataset.

## Runtime requirements
- Serve the site over HTTPS (or localhost during development); browsers restrict webcam access on insecure origins.
- Students must allow camera access.
- The browser must be able to load TensorFlow.js and COCO-SSD from jsDelivr on first use. Model files are cached by the browser where supported.
- Detection performance depends on the student's device, browser, lighting, camera quality and network during initial model load. A sub-second response is a target, not a guarantee.

## Performance and privacy
Inference is performed on the student's device; no video frames are sent to the Flask server, D1 or R2. This avoids adding per-frame server/database traffic. Browser CPU/GPU use will increase while an exam is active. The model is intentionally lightweight and checks frames periodically rather than running a server-side video stream.

## Test before production
1. Use a test online exam and a separate student account.
2. Allow webcam access and verify the preview/status appears.
3. Test each supported device class in the camera view under normal room lighting.
4. Confirm the attempt becomes `submitted`, the score is calculated from the saved answers, and the admin violation list records `device_detected_<class>`.
5. Test denied camera permission, blocked CDN access, low-light conditions and slower devices.

This is a deterrence/monitoring aid, not tamper-proof proctoring. Students can use devices outside the camera's field of view, and object detectors can produce false positives or miss objects. Inform students about webcam monitoring and obtain consent before the exam.


## AI voice tracking
- The exam startup flow requests microphone permission before opening the attempt; the temporary permission stream is stopped immediately.
- During the exam, browser Web Speech Recognition listens locally and compares finalized speech against all questions in the active exam.
- Questions containing Devanagari script use `hi-IN`; other questions use `en-IN`. Recognition restarts after browser speech sessions end.
- A high question-word coverage match triggers `voice_question_match` through the existing violation endpoint. The Flask route records the violation, saves the current answer snapshot, grades the attempt and marks it submitted in the same request.
- Voice recognition depends on browser support, microphone permission, language/accent, network and browser speech services. Current Chrome/Chromium is recommended. It is not a custom-trained acoustic model and cannot guarantee detection of every paraphrase, noisy recording or language mix.
- The browser processes speech recognition; raw microphone audio is not uploaded by this feature. The browser's built-in speech recognition service may have its own privacy/data handling terms.
