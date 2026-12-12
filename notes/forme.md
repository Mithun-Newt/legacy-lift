1. You captured the "golden baseline" for parity testing: Later, when your multi-agent system migrates this legacy Flask app to a modern stack, how will your verification agent know the migrated app didn't break anything? It sends these exact same HTTP requests (POST /api/users, GET /api/articles) and compares the JSON shape, status codes (200 OK), and headers against what you just recorded.

You experienced real-world "dependency rot" firsthand: Old repos rarely run out of the box—their requirements.txt files often leave versions unpinned (Flask), so installing them years later pulls breaking modern libraries (_app_ctx_stack removed in Flask 3.0) or hits missing OS packages (libpq-dev). Your automated migration pipeline will need an environment/dependency resolver agent to inspect lockfiles (Pipfile.lock) and system dependencies just like you did manually.

Isolation with Docker kept your Windows PC clean: Instead of polluting your local Python 3.14 setup with 2018 packages, you mounted your code into a disposable Linux container, ran it, and can throw the container away cleanly.








