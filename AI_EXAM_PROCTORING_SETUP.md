# TTIS Online Exam Proctoring — Current Implementation

## Added behaviour
- The exam requests webcam and microphone permissions before starting.
- The exam workspace must enter browser fullscreen; if fullscreen cannot be entered, the exam will not start.
- COCO-SSD Lite runs locally in the browser and checks visible frames approximately every 100 ms when inference is ready.
- The detector checks the supported COCO classes: `cell phone`, `laptop`, `tv`, `remote`, `keyboard`, and `mouse`.
- Browser Speech Recognition (where supported) listens for finalized speech in alternating `en-IN` and `hi-IN` recognition sessions. If the transcript substantially matches any exam question, the attempt is submitted.
- Device and matching-question voice events are sent to Flask. Flask records the violation, saves the current answer snapshot, grades the attempt and marks it submitted in one database request.
- Camera and recognition resources are stopped when the exam ends.

## Important model limitations
This is a stronger browser-side monitoring implementation, **not a newly trained custom AI model**. The bundled COCO-SSD model was pretrained on COCO and has no dedicated classes for earbuds, earphones, headphones or cameras. It therefore cannot reliably detect those objects. A laptop/cell phone may also be missed because of angle, occlusion, lighting, image quality or device performance.

Reliable detection of earbuds, earphones and specific camera devices requires a custom object-detection model trained and validated on a properly licensed dataset containing those objects, plus deployment of that model with the application. No such trained model or dataset was included in the uploaded project, so it would be misleading to claim those devices are now reliably recognized.

Browser Speech Recognition is not available in every browser/device and its accuracy depends on language, microphone, noise and browser service. It may miss speech or produce false matches. Audio is not saved by this code, but the browser's speech-recognition implementation may use the browser vendor's speech service; disclose this to students and obtain consent.

## Runtime requirements
- HTTPS is required (localhost is suitable for development).
- Students must allow webcam and microphone permissions.
- TensorFlow.js and COCO-SSD load from jsDelivr on first use.
- Fullscreen is controlled by the browser. Students can still use browser/OS controls to leave fullscreen; the page records and submits on detected exits, but browsers do not provide an unbreakable kiosk lock.

## Before production
Test with a test exam and student account on the exact target browsers/devices. Verify camera permission, microphone permission, fullscreen, supported device detections, spoken-question matching, answer persistence, automatic grading and violation records. Do not use this alone as proof of misconduct; review false positives and provide an appeal process.
