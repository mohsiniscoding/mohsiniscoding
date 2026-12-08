# Mohsin Raza

I'm a full-stack engineer in Karachi, Pakistan (UTC+5). I've spent nine years building web apps and automation for businesses, mostly in Python (Django, FastAPI) with TypeScript (React, Next.js) on the front end. Lately a lot of that work involves LLMs: retrieval, evaluation, and the queues and rate limits that keep an AI feature affordable.

Most of my work is in private client repositories, so these are the projects I can show.

## Projects

**[Toolrr](https://github.com/mohsiniscoding/toolrr)** · [toolrr.com](https://toolrr.com)<br>
I built and run Toolrr, a site of 162 free online tools. It runs on Next.js, and the AI tools go through a Cloudflare Workers API with its own job queue. The code is private, so this repo explains how the site is designed, tested and released.

**[AI Support Assistant](https://github.com/mohsiniscoding/ai-support-assistant)**<br>
A RAG app that drafts customer-support replies from a company's own guidelines. It checks every quoted passage against the source text and escalates when the guidelines don't cover the question. It's built on Django REST, Postgres with pgvector, and React, and an evaluation suite scores the replies.

**[fastapi-evil](https://github.com/mohsiniscoding/fastapi-evil)** · [PyPI](https://pypi.org/project/fastapi-evil/)<br>
A drop-in replacement for FastAPI that slows requests down on purpose, so you can test timeouts and retry logic without setting up a service mesh.

**[HandDraw](https://github.com/mohsiniscoding/handdraw)** · [try it](https://experiments.mohsin.io/handdraw)<br>
Draw in the air with your index finger. It tracks your hand through the webcam with MediaPipe and renders with Three.js, all in a single HTML file with no backend.

**[Employee Attendance](https://github.com/mohsiniscoding/employee-attendance-django)**<br>
A Django app where staff check in and out by scanning the QR code on an ID card that the app generates for them.

## What I work with

- Back end: Python, Django, FastAPI, PostgreSQL
- Front end: TypeScript, React, Next.js, Tailwind CSS
- Infrastructure: Cloudflare Workers, AWS, Docker, GitHub Actions
- AI: retrieval with pgvector, structured output, evaluation suites, prompt-injection defenses

## Contact

I'm open to remote roles and contract work. You can reach me through [mohsin.io](https://mohsin.io), [LinkedIn](https://www.linkedin.com/in/mohsinraza010/) or [mohsin@mohsin.io](mailto:mohsin@mohsin.io).
