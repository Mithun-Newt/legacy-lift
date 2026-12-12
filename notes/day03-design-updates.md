Static analysis alone isn't enough. CRUDMixin attached to db.Model and queries hidden in @property methods are both things an AST can't resolve. The Cartographer becomes hybrid:
It uses static analysis first.
It lists every call it can't resolve as an "unresolved edge" and tracks the percentage resolved as a metric.
It fills the gaps with runtime tracing.
It captures every SQL query each request fires, using SQLAlchemy's before_cursor_execute event. That catches the queries hidden in favoritesCount and favorited, which also makes them part of the behavior we must preserve.
Environment Reconstructor. A new first stage reads lockfiles and requirements to rebuild the legacy sandbox: Python version, system libraries like libpq-dev, and pinned packages. Unpinned dependencies, like the unpinned Flask you hit, show up in the Assess report as a reproducibility risk.