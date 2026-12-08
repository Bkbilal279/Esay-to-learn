ESAY TO LEARN — UPDATED PWA PACKAGE

UPLOAD
Upload every file and folder in this ZIP to your hosting account's htdocs directory. Keep the folder structure unchanged.

DICTIONARY WORD MODE
Enter one English word only (example: Beautiful). The app shows the Urdu translation, up to 4 dictionary meanings with Urdu translations, part of speech, pronunciation and examples. It does not open a long topic-definition section for a single word.

QUESTION MODE
In the Translator screen, enter a full question (example: What is photosynthesis? / Why is blood red? / Explain gravity.). The app recognizes question-style prompts and sends them to AI Teacher, which returns a student-friendly answer with an English definition when relevant and a clear Urdu explanation. The AI Teacher tab can also be used directly for any subject or task.

AI TEACHER KEY
Add your Gemini API key in the AI Teacher settings. The current frontend stores the key in this browser's LocalStorage, which is not secure for a public production website. Do not share your key. For a public site, use a server-side API proxy and secure admin settings. A previously exposed key should be revoked and replaced.

PWA
Serve the website over HTTPS. The install prompt appears automatically when the browser supports it and installability criteria are met. The service worker caches the app shell; dictionary/translation/AI features need internet.

ACCOUNT LIMITATION
This package retains the existing front-end demo login/account storage in browser LocalStorage. It is not secure multi-device authentication. The separate Database Backend ZIP is not integrated into this frontend package.

ADS
The requested third-party Adsterra script remains included and may show ads/popups according to the provider's behavior.
