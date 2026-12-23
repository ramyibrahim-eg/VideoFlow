# VideoFlow

**A bilingual video-learning production and social publishing platform.**

[![Live Preview](https://img.shields.io/badge/Live_Preview-video--flow.xcodes.website-0d6efd?style=for-the-badge)](https://video-flow.xcodes.website)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)

VideoFlow combines a Laravel web application with two Python tools: an automated video-processing engine and a bilingual video-prompt generator. It takes source footage and learning content through transcription, editing, subtitling and quiz generation, then manages the finished assets and their publishing lifecycle.

## What the platform does

### Video production

- Accepts uploaded MP4s and video URLs, with optional sentence discovery through the CinePhrase integration.
- Transcribes speech with Faster-Whisper and aligns requested phrases to word-level timestamps.
- Produces sentence-based clips with natural and slower playback, or processes full videos with subtitles; can also export SRT subtitles.
- Renders portrait `9:16` and landscape `16:9` outputs with bilingual English/Arabic subtitles, synchronized karaoke highlighting, optional branding, and Arabic subtitle controls.
- Creates standalone masked-word quizzes, multiple-choice questions, and optional quiz outros, including an option to reserve a unique sentence for the outro.

### Video-prompt studio

- Builds ordered English and Arabic prompts in single-speaker or two-speaker dialogue mode.
- Offers realistic and 3D-cartoon styles, seasonal choices, configurable repetition and speaking pace, pauses, and reproducible random seeds.
- Shows speaker reference images with preview and download support.

### Dashboard and publishing

- Provides user dashboards for task tracking, generated-video previews, results, and publishing status.
- Generates optional titles and descriptions for completed clips and creates video thumbnails for social posts.
- Supports manual publishing records and scheduled social publishing through connected PostOrbit accounts. The scheduler selects completed videos by aspect ratio, submits them for publishing, syncs post status and social URLs, and removes local media after successful publication.
- Keeps raw uploads, working files, and generated results in separate storage areas, with cleanup as tasks move through the processing and publishing lifecycle.

## How it works

1. A verified user submits a video task from the Laravel dashboard.
2. Laravel validates the input, records the task, and passes its configuration to the Python processing engine.
3. The Python worker transcribes and matches speech, renders the requested clips, subtitles, or quizzes, and reports results through a JSON status file.
4. Laravel stores result records, moves completed assets into application storage, and updates task status.
5. Scheduled commands process pending work, publish eligible videos through PostOrbit, and reconcile publishing results.

The media worker is deliberately limited to one active task at a time. Scheduled commands run every five minutes without overlapping, and the task processor includes recovery and retry handling for interrupted or failed work.

## Engineering

- **Separation of responsibilities:** Laravel controllers, form requests, services, actions, Eloquent models, and middleware coordinate the web application; Python modules separate transcription, matching, media rendering, subtitles, quizzes, and storage.
- **Access control:** Authentication, verified-email checks, and role-based middleware restrict video processing and prompt-generation features to authorized administrators and editors.
- **Localized interface:** Arabic RTL and English LTR, with responsive Bootstrap-based views and theme controls.
- **Automated checks:** PHPUnit unit, feature, and integration tests cover authentication, authorization, task workflows, services, models, and scheduled processing.

## Technology

| Area | Technologies |
| --- | --- |
| Web application | Laravel 13, PHP 8.3 |
| Video and speech processing | Python 3.12, Faster-Whisper, CTranslate2, FFmpeg, yt-dlp |
| Video overlays | ASS subtitles, SVG overlays, Pillow |
| Prompt generation | Python CLI, structured JSON assets and prompt templates |
| Interface | Laravel Blade, Bootstrap 5.3, jQuery, Bootstrap Icons |
| Frontend tooling | Vite and Tailwind CSS are present in the project; the current Blade layout loads Bootstrap and application assets directly rather than using the Vite/Tailwind bundle. |
| Data and testing | Laravel database layer (SQLite by default; MySQL and PostgreSQL drivers configured), PHPUnit |
| Scheduled publishing | Laravel Scheduler, PostOrbit integration |

## Screenshots

![VideoFlow home page](screenshots/home.png)

![Video task creation](screenshots/video-tasks-create.png)

![Dashboard](screenshots/dashboard.png)

![Video prompt generator](screenshots/video-prompt-generator.png)
