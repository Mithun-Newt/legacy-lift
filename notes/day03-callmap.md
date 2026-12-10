# Day 3 — Manual Call Map (Cartographer Exercise)

Target repo: `gothinkster/flask-realworld-example-app`

---

## Endpoint 1: Register User (`POST /api/users`)

* **File & Function:** `conduit/user/views.py` -> `register_user(username, password, email, **kwargs)`
* **Decorators (Implicit Entry/Exit Logic):**
  * `@blueprint.route('/api/users', methods=('POST',))`
  * `@use_kwargs(user_schema)` — parses and validates incoming JSON body
  * `@marshal_with(user_schema)` — serializes returned `User` object to JSON
* **Call Order:**
  1. `User(username, email, password=password, **kwargs)` (`conduit/user/models.py`)
     * Calls `db.Model.__init__(...)`
     * Calls `self.set_password(password)` -> `bcrypt.generate_password_hash(password)`
  2. `.save()` on `User` (`CRUDMixin.save` in `conduit/database.py`) -> runs `db.session.add(self)` and `db.session.commit()`
  3. `UserProfile(...)` (`conduit/profile/models.py`) -> wraps the newly created `User` instance
  4. `.save()` on `UserProfile` -> commits profile row
  5. `create_access_token(identity=userprofile.user)` (`flask_jwt_extended`) -> generates JWT and assigns it to `userprofile.user.token`
  6. **Error path:** If `IntegrityError` is raised (duplicate username/email), calls `db.session.rollback()` and raises `InvalidUsage.user_already_registered()`
  7. Returns `userprofile.user`
* **Database Tables Touched:**
  * `users` (WRITE — `INSERT`)
  * `userprofile` (WRITE — `INSERT`)

---

## Endpoint 2: List Articles (`GET /api/articles`)

* **File & Function:** `conduit/article/views.py` -> `get_articles(tag=None, author=None, favorited=None, limit=20, offset=0)`
* **Decorators (Implicit Entry/Exit Logic):**
  * `@blueprint.route('/api/articles', methods=('GET',))`
  * `@jwt_optional` — checks optional `Authorization` header to set `current_user`
  * `@use_kwargs(...)` — parses query parameters (`tag`, `author`, `favorited`, `limit`, `offset`)
  * `@marshal_with(articles_schema)` — serializes list of `Article` objects and triggers `@property` fields
* **Call Order:**
  1. `Article.query` (`conduit/article/models.py`) -> starts base SQLAlchemy query
  2. Optional filter (`if tag:`): `res.filter(Article.tagList.any(Tags.tagname == tag))`
  3. Optional filter (`if author:`): `res.join(Article.author).join(User).filter(User.username == author)`
  4. Optional filter (`if favorited:`): `res.join(Article.favoriters).filter(User.username == favorited)`
  5. `res.offset(offset).limit(limit).all()` -> executes paginated `SELECT` query
  6. **Serialization side-effects (`@marshal_with`):** Evaluates `Article.favoritesCount` (`self.favoriters.all()`) and `Article.favorited` (`current_user.profile` check against `favoriter_assoc`)
* **Database Tables Touched:**
  * `article` (READ — `SELECT`)
  * `tags` & `tag_assoc` (READ — when filtering by `tag` or loading `tagList`)
  * `userprofile` & `users` (READ — when filtering by `author`/`favorited` or loading `Article.author`)
  * `favoriter_assoc` (READ — when filtering by `favorited` or computing `favoritesCount` / `favorited`)

---

## Things I Couldn't Figure Out (Static Tracing Blind Spots)

1. **Dynamic Mixin Methods (`.save()`):** Pressing `F12` in VS Code could not jump to `.save()` because `CRUDMixin` (`conduit/database.py`) is attached dynamically to `db.Model` at runtime, and local Windows Python doesn't have the app's environment installed.
2. **Hidden Decorator & Schema Side-Effects:** `@use_kwargs` and `@marshal_with` run validation and trigger ORM `@property` queries (`favoritesCount`, `favorited`) outside the visible `def` body—an AST-only parser wouldn't see those DB reads unless it also inspects Marshmallow schemas and model properties.
3. **Implicit ORM Backrefs (`userprofile.user`):** `UserProfile(User(...))` sets up `.user` via a SQLAlchemy `relationship(..., backref=...)` rather than a plain Python attribute assignment.