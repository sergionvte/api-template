# Graph Report - api-template  (2026-12-12)

## Corpus Check
- 154 files · ~185,304 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 2362 nodes · 5505 edges · 131 communities (102 shown, 11 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 515 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `1476efdf`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- test_keep_alive.py
- command
- test_config.py
- rate_limit.py
- codegen.py
- test_generator.py
- task
- test_auth.py
- Send
- errors.py
- crud/base.py
- docs.py
- schemas/user.py
- users.py
- APIError
- test_users.py
- Round 3 security verification report
- 3. Hallazgos nuevos
- Round 1 security audit report
- create_user
- Round 1 user experience report
- main
- Worker
- ronda5_checks.py
- project.py
- run_loadtest.sh
- test_security.py
- Ronda 5: informe del usuario (revisión completa e integración con graphify)
- test_account.py
- generate
- main.py
- Security and usability review summary (4 rounds)
- resolve_db.py
- lab.sh
- Round 4 developer closing response
- session.py
- fase2_docker_e2e.py
- Round 3 user verification report (8.5/10)
- 3. Hallazgos nuevos
- ronda3_checks.py
- T2 10 s refresh reuse grace (409 refresh_token_rotated)
- helpers.py
- new_api.py
- Pagination
- lab_checks_2.py
- SEC-05 email enumeration at registration
- test_loadtest_db.py
- test_swagger_token_url_uses_active_version
- 3. Puntos nuevos
- refresh_race.py
- ronda3_lock_reset.py
- Settings
- cli.py
- test_new_api.py
- 3. Hallazgos nuevos
- endpoints/auth.py
- Ronda 7 – Informe de usuario (desarrollador que crea y entrega APIs a clientes)
- Job
- email_preview
- conftest.py
- Fase 2 — Plan técnico del desarrollador: correo, verificación de email y recuperación de contraseña
- ronda7_checks.py
- ready
- ronda7_docker_checks.py
- 2. Historias de usuario: CLIENTE / FRONTEND
- api-template
- _stale_race
- api-template
- test_email.py
- test_jobs.py
- endpoints/account.py
- EmailMessage
- TokenPurpose
- services/auth.py
- worker.py
- User
- mail.py
- Environment
- env.py
- utcnow
- Ronda 6 — Respuesta del desarrollador
- spec.py
- call
- Ronda 8 — Respuesta del desarrollador a la ronda 7
- logging.py
- 4. Requisitos
- Fase 2: correcciones de la validación (SEC-40..45, UX-67..80)
- config.py
- FakeSMTP
- security.py
- test_audit.py
- resources/__init__.py
- _TextExtractor
- add
- Fase 2: plan consolidado (recuperación de contraseña, verificación de email y correo por cliente)
- test_forgot_payload_is_strict
- Fase 2: implementación del desarrollador (correo, verificación de email y recuperación de contraseña)
- docs_accounts.py
- test_user_cannot_see_email_jobs
- test_crypto.py
- test_profile_updates_cannot_touch_email_fields
- test_rate_limit_on_forgot_is_audited
- _ChildError
- headers_for
- _environment
- types.py
- test_bad_tokens_get_the_same_400
- test_client_readme_documents_account_flows
- ResourceSpec
- test_500_keeps_security_headers_and_request_id
- apigen: a secure FastAPI generator, built with AI agents
- json_log
- Inventario de datos personales

## God Nodes (most connected - your core abstractions)
1. `utcnow()` - 91 edges
2. `User` - 89 edges
3. `ResourceSpec` - 68 edges
4. `task()` - 52 edges
5. `process_pending()` - 49 edges
6. `Job` - 48 edges
7. `Settings` - 47 edges
8. `create_user()` - 46 edges
9. `audit()` - 44 edges
10. `SpecError` - 36 edges

## Surprising Connections (you probably didn't know these)
- `bench_note (owned, write-heavy)` --semantically_similar_to--> `order resource (owned)`  [INFERRED] [semantically similar]
  loadtests/resources.loadtest.yaml → examples/shop.yaml
- `bench_product (read-heavy public catalog)` --semantically_similar_to--> `product resource (soft delete, rate limits)`  [INFERRED] [semantically similar]
  loadtests/resources.loadtest.yaml → examples/shop.yaml
- `_count_unverified()` --uses--> `User`  [INFERRED]
  apigen/cli.py → app/models/user.py
- `_revoke_sessions()` --uses--> `RefreshToken`  [INFERRED]
  apigen/cli.py → app/models/refresh_token.py
- `_revoke_sessions()` --uses--> `User`  [INFERRED]
  apigen/cli.py → app/models/user.py

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Four-round multi-agent security and usability review** — _claude_agents_security_expert_security_expert_agent, _claude_agents_developer_developer_agent, _claude_agents_user_user_agent, security_revision_seguridad_review_summary [EXTRACTED 1.00]
- **Client IP authenticity as a security control (proxy trust, lockout, rate limit)** — security_reports_ronda1_seguridad_sec_04, security_reports_ronda3_seguridad_sec_21, security_reports_ronda3_seguridad_sec_22, readme_trusted_proxies, docker_compose_backend_network, security_reports_ronda4_desarrollador_proxy_validation, security_reports_ronda2_desarrollador_t1_smart_lockout [INFERRED 0.85]
- **Concurrent refresh race: detection, grace period and client serialization** — security_reports_ronda1_seguridad_sec_01, security_reports_ronda1_usuario_ux_02, security_reports_ronda1_usuario_ux_19, security_reports_ronda2_desarrollador_t2_refresh_grace_period, guia_readme_refreshaccess, readme_refresh_token_rotation [INFERRED 0.85]

## Communities (131 total, 11 thin omitted)

### Community 0 - "test_keep_alive.py"
Cohesion: 0.14
Nodes (18): keep_alive_url(), _ping(), Task, Mantiene despierto el servicio en hostings que lo duermen sin tráfico (Render…, URL a la que hacer ping, o None si el keep-alive está desactivado., Bucle infinito: espera `interval` segundos y hace ping. Los fallos solo se…, Lanza el bucle en segundo plano si hay URL configurada., run() (+10 more)

### Community 1 - "command"
Cohesion: 0.10
Nodes (44): audit_verify(), lines(), createsuperuser(), _data_key(), db_migrate(), docs(), email_eject(), _fail() (+36 more)

### Community 2 - "test_config.py"
Cohesion: 0.06
Nodes (37): fake_project(), _prod(), fixture, parametrize, Configuración y CLI: el .env generado arranca, validaciones y utilidades., SEC-21: confiar en XFF de cualquiera permite falsificar la IP del cliente., SEC-24: un DATABASE_URL ausente no puede acabar en SQLite en silencio., UX-34: 50/hour fuera de producción (cuentas de prueba), 5/hour en producción. (+29 more)

### Community 3 - "rate_limit.py"
Cohesion: 0.13
Nodes (22): check_unrouted_limit(), enforce_rate_limits(), _evaluate_with_fallback(), ip_key(), _maybe_recover_backend(), Request, Response, Rate limiting con SlowAPI. - Clave por usuario autenticado (`user:<id>`) o, si… (+14 more)

### Community 4 - "codegen.py"
Cohesion: 0.11
Nodes (39): build_context(), build_test_context(), make_parent(), _check_router_symbols(), _classification_kwargs(), create_field(), _default_expr(), enum_class() (+31 more)

### Community 5 - "test_generator.py"
Cohesion: 0.06
Nodes (65): merge_inventory(), Sustituye el bloque generado y conserva lo que el responsable haya completado., parse_field_option(), Mini-DSL de la CLI: `nombre:tipo[:opción...]`. Ejemplos:…, _files(), _owned_private(), parametrize, Tests del generador: validación de specs y seguridad del código generado. (+57 more)

### Community 6 - "task"
Cohesion: 0.10
Nodes (35): echo(), prune(), Any, Tareas incluidas en la plantilla., Devuelve el payload recibido. Útil para comprobar que el worker funciona., Limpieza periódica: trabajos terminados antiguos., Any, BaseModel (+27 more)

### Community 7 - "test_auth.py"
Cohesion: 0.09
Nodes (27): _login(), Registro, login, bloqueo de cuenta, rotación y revocación de tokens., SEC-02: un anónimo que conoce el email ya no deja fuera al titular desde una IP…, Un refresh revocado por logout no es "reutilización": 401 sin tocar las demás…, UX-12: token caducado -> code token_expired (RFC 6750 error_description)., SEC-20: el login del titular desde su IP no levanta el bloqueo ni reinicia el…, Condición T1: tras cambiar la contraseña, las IPs de logins anteriores dejan de…, S-1/UX: la política se valida en el esquema, antes del límite de registro. (+19 more)

### Community 8 - "Send"
Cohesion: 0.11
Nodes (12): tracking_send(), BodyTooLarge, _HostRejectionSend, JSONTrustedHostMiddleware, HTTPException, `TrustedHostMiddleware` de Starlette con el 400 en JSON y con `code` (contrato…, `send` que convierte el 400 de texto plano de Starlette en JSON., send_wrapper() (+4 more)

### Community 9 - "errors.py"
Cohesion: 0.12
Nodes (31): _constraint_columns(), data_error_handler(), describe_integrity_error(), http_exception_handler(), integrity_handler(), internal_error_body(), log_unhandled(), Exception (+23 more)

### Community 10 - "crud/base.py"
Cohesion: 0.12
Nodes (28): apply_on_delete(), _commit(), ensure_reference(), escape_like(), Any, AsyncSession, BaseModel, datetime (+20 more)

### Community 11 - "docs.py"
Cohesion: 0.11
Nodes (30): _call_name(), custom_errors(), _example_value(), _examples(), _field_rules(), _field_type(), _literal_text(), Path (+22 more)

### Community 12 - "schemas/user.py"
Cohesion: 0.12
Nodes (23): _has_nul(), Message, Page, PartialUpdate, Any, BaseModel, field_validator, model_validator (+15 more)

### Community 13 - "users.py"
Cohesion: 0.10
Nodes (47): AdminPrincipal, _admin_count(), change_email(), change_password(), _counts_as_admin(), create_user(), delete_me(), delete_user() (+39 more)

### Community 14 - "APIError"
Cohesion: 0.10
Nodes (29): alias, cancel_job(), get_job(), _get_or_404(), list_jobs(), get, max_length, PaginationDep (+21 more)

### Community 15 - "test_users.py"
Cohesion: 0.10
Nodes (13): _only_one_active_admin(), Gestión de usuarios y control de acceso de administración., SEC-30: un admin desactivado no cuenta para el mínimo; se puede degradar y…, El último admin activo sigue protegido; el intento queda en app.audit., SEC-12: la salida no revalida el email; un dominio .test (alta por script) no…, UX-27: alta de usuarios por un admin (sirve con ALLOW_REGISTRATION=false)., test_admin_can_create_users(), test_admin_unlock_resets_lockout() (+5 more)

### Community 16 - "Round 3 security verification report"
Cohesion: 0.16
Nodes (19): api service (forced production, read-only, cap_drop ALL), backend network (fixed subnet 172.30.57.0/24), db service (PostgreSQL 17), redis service (Redis 7, rate-limit storage), Accepted and documented security risks, SEC-02 third-party account lockout DoS, SEC-03 compose could start in development, SEC-04 shared client IP behind proxy without TRUSTED_PROXIES (+11 more)

### Community 17 - "3. Hallazgos nuevos"
Cohesion: 0.13
Nodes (14): 1. Resumen ejecutivo, 2. Uso de graphify: consultas y qué revelaron, 3. Hallazgos nuevos, 4. Controles re-verificados en el laboratorio (ronda 5), 5. No verificado en esta ronda, 6. Veredicto actualizado, Detalles menores (Info, sin ID), Revisión de seguridad — Ronda 5 (revisión completa guiada por el grafo de graphify) (+6 more)

### Community 18 - "Round 1 security audit report"
Cohesion: 0.18
Nodes (15): OWASP ASVS Level 2, OWASP API Security Top 10 (2023), security-expert agent (defensive AppSec auditor), security/lab.sh local audit lab (127.0.0.1), user agent (first-time template developer), Field syntax name:type[:options] (13 field types), Permission levels (public / user / owner / admin), shared_read flag (--shared-read) (+7 more)

### Community 19 - "create_user"
Cohesion: 0.11
Nodes (33): AsyncClient, El worker ejecuta hasta JOBS_CONCURRENCY trabajos a la vez: el cupo (contar y…, Modo optional: alguien registra el email de la víctima con un full_name de…, Comprobaciones de seguridad de la fase 2 (validación independiente del…, Registro, verificación, reset, cambio de email y avisos con DEBUG en la raíz., Réplica pequeña de ST-03 (forgot) sin rate limit: la API solo encola., Sanidad: la BD de pruebas es accesible (evita falsos positivos por fixtures)., Una cuenta pide N cambios de email: la dirección ANTIGUA recibe N avisos… (+25 more)

### Community 20 - "Round 1 user experience report"
Cohesion: 0.20
Nodes (15): developer agent (senior backend developer), Resource spec YAML (resources/<name>.yaml source of truth), apigen CLI / CRUD code generator, Stable error `code` contract ({detail, code}), SEC-09 global uniqueness in owned resources (existence oracle), Round 1 user experience report, UX-01 generated .env does not start, UX-03 db migrate with no changes raises traceback (+7 more)

### Community 21 - "main"
Cohesion: 0.25
Nodes (11): b64(), bearer(), check(), login(), login_budget(), main(), Response, Verificación de controles de seguridad contra el laboratorio local (ronda 1).… (+3 more)

### Community 22 - "Worker"
Cohesion: 0.21
Nodes (8): heartbeat_path(), Escribe el latido sin seguir enlaces simbólicos (SEC-36): fichero temporal…, Fichero de latido que comprueba el healthcheck (JOBS_HEARTBEAT_FILE)., Worker, SEC-36: el latido sustituye el fichero; nunca escribe a través de un enlace., SEC-39: con la BD caída no hay latido (el healthcheck pasa a unhealthy) y la…, test_heartbeat_does_not_follow_symlinks(), test_worker_heartbeat_only_while_database_answers()

### Community 23 - "ronda5_checks.py"
Cohesion: 0.38
Nodes (5): bearer(), brief(), login(), Response, Ronda 5: re-verificación de extremo a extremo de los controles críticos y de…

### Community 24 - "project.py"
Cohesion: 0.11
Nodes (45): Lista las versiones existentes y su estado., version_list(), Rendered, add_version(), check_spec_sources(), default_version(), dependents(), deprecate_version() (+37 more)

### Community 25 - "run_loadtest.sh"
Cohesion: 0.15
Nodes (11): DATABASE_URL, DOCS_ENABLED, ENVIRONMENT, LOADTEST_PASSWORD, LOG_LEVEL, PASSWORD_HASH_CONCURRENCY, PYTHONPATH, SECRET_KEY (+3 more)

### Community 26 - "test_security.py"
Cohesion: 0.04
Nodes (41): check_json_size(), depth(), Validador para campos `json`: limita tamaño serializado y anidamiento (evita…, _claims(), _forge(), Defensas transversales: tokens, cabeceras, tamaño de body, errores y rate limit., Regresión: SlowAPIMiddleware no ve los routers incluidos en FastAPI >= 0.140., SEC-07: PostgreSQL rechaza \\x00 en texto; se corta en la validación. (+33 more)

### Community 27 - "Ronda 5: informe del usuario (revisión completa e integración con graphify)"
Cohesion: 0.29
Nodes (6): 1. Lo ya resuelto sigue bien, 2. Puntos nuevos, 3. Valoración específica de graphify, 4. Lo que me ha gustado, 5. Valoración global, Ronda 5: informe del usuario (revisión completa e integración con graphify)

### Community 28 - "test_account.py"
Cohesion: 0.07
Nodes (65): process_pending(), Procesa los trabajos listos y vuelve (útil en tests y en `apigen worker…, _login(), Flujos de cuenta: recuperación de contraseña, verificación y cambio de email.…, ST-17: el 422 de política no consume el enlace., ST-11: dos consumos a la vez → exactamente un 204., ST-14: dos resets pedidos, uno usado → el otro no vale; cambiar la contraseña…, ST-21/19 y D2: una cuenta bloqueada completa el reset y entra; la IP conocida… (+57 more)

### Community 29 - "generate"
Cohesion: 0.17
Nodes (16): generate(), _inventory(), _migrate(), migration_tables(), Path, Genera recursos a partir de especificaciones YAML., Tablas que toca el `upgrade()` de una migración autogenerada (UX-47)., `command.revision` devuelve None, un Script o (con skip_empty) una lista. (+8 more)

### Community 30 - "main.py"
Cohesion: 0.09
Nodes (24): APIVersion, Registro de versiones de la API. Cada versión se monta en…, BodySizeLimitMiddleware, NullByteGuardMiddleware, RateLimitHeadersMiddleware, Middlewares ASGI puros (más rápidos que BaseHTTPMiddleware)., Cabeceras de seguridad en todas las respuestas., Rechaza cuerpos mayores que MAX_BODY_SIZE (también con chunked encoding). (+16 more)

### Community 31 - "Security and usability review summary (4 rounds)"
Cohesion: 0.31
Nodes (9): category resource (public catalog), order resource (owned), product resource (soft delete, rate limits), bench_note (owned, write-heavy), bench_product (read-heavy public catalog), Locust load tests (throughput / ratelimit profiles), SEC-07 unbounded integers / NUL in generated code, 'database is locked' under load (transaction held during Argon2) (+1 more)

### Community 32 - "resolve_db.py"
Cohesion: 0.50
Nodes (4): main(), Elige la base de datos de la prueba de carga (SEC-29). Solo usa la biblioteca…, (url o None si se niega, mensajes para el usuario)., resolve()

### Community 33 - "lab.sh"
Cohesion: 0.20
Nodes (9): ALLOW_SQLITE_IN_PRODUCTION, ALLOWED_HOSTS, DATABASE_URL, ENVIRONMENT, LOG_JSON, LOG_LEVEL, PYTHONPATH, SECRET_KEY (+1 more)

### Community 34 - "Round 4 developer closing response"
Cohesion: 0.32
Nodes (8): app.audit structured audit log, Production deployment checklist, TRUSTED_PROXIES / X-Forwarded-For client IP, SEC-13 insufficient audit logging / log line injection, apigen db prune (refresh token / IP retention purge), make audit (pip-audit over uv export), TRUSTED_PROXIES production validation (_valid_proxies / _proxy_problems), Round 4 developer closing response

### Community 35 - "session.py"
Cohesion: 0.25
Nodes (7): create_engine(), _engine_kwargs(), get_session(), Any, AsyncSession, Motor async y sesiones. Cambiar de base de datos = cambiar DATABASE_URL., AsyncEngine

### Community 36 - "fase2_docker_e2e.py"
Cohesion: 0.19
Nodes (20): Client, compose(), drain(), login(), mails_to(), main(), mann_whitney_p(), message() (+12 more)

### Community 37 - "Round 3 user verification report (8.5/10)"
Cohesion: 0.32
Nodes (8): Rate limiting (SlowAPI, memory or Redis), SEC-11 rate limiting gaps, S-1 register rate limit counts rejected attempts, T4 password-policy 422s do not consume register quota, Round 3 user verification report (8.5/10), UX-29 password policy errors without field loc, UX-34 register limit annoying in development, Silent rate-limit disable (SlowAPIMiddleware vs FastAPI >= 0.140)

### Community 38 - "3. Hallazgos nuevos"
Cohesion: 0.11
Nodes (17): 1. Resumen ejecutivo, 2. Uso de graphify: consultas y qué revelaron, 3.10 Detalles menores (Info, sin ID), 3. Hallazgos nuevos, 4. Controles verificados, 5. No verificado en esta ronda, 6. Veredicto actualizado, Revisión de seguridad — Ronda 7 (cola de trabajos, acciones generadas y herramientas para clientes) (+9 more)

### Community 39 - "ronda3_checks.py"
Cohesion: 0.36
Nodes (5): ip(), login(), main(), Ronda 3: verificación de las correcciones del desarrollador. Lanzar el…, trial()

### Community 40 - "T2 10 s refresh reuse grace (409 refresh_token_rotated)"
Cohesion: 0.25
Nodes (8): api() fetch wrapper with token_expired retry (TypeScript), refreshAccess() client refresh serialization (TypeScript), Refresh token rotation with reuse detection, SEC-01 refresh rotation race (500, family not revoked), SEC-16 access token survives logout and reuse detection, UX-02 concurrent refresh returns 500, UX-19 legitimate concurrent refresh logs user out, T2 10 s refresh reuse grace (409 refresh_token_rotated)

### Community 41 - "helpers.py"
Cohesion: 0.20
Nodes (8): _future_date(), _future_datetime(), _like(), Utilidades para tests (también las usan los tests generados por apigen)., Valor aleatorio con la misma forma que `example` (a->letra, 9->dígito)., Fecha ISO dentro de un año (+offset días): válida para reglas tipo "no en el…, Fecha y hora ISO con zona, dentro de un año (+offset días), a las 10:00 UTC., _text()

### Community 42 - "new_api.py"
Cohesion: 0.12
Nodes (33): all_files(), check_clean(), claude_md(), configure_email(), default_title(), developer_docs(), dirty_files(), _env_value() (+25 more)

### Community 43 - "Pagination"
Cohesion: 0.40
Nodes (6): Pagination, Query, ge, le, MAX_OFFSET, PAGE_SIZE_MAX

### Community 44 - "lab_checks_2.py"
Cohesion: 0.47
Nodes (5): login(), Response, race(), Verificaciones dirigidas (ronda 1, segunda pasada) sobre un laboratorio NUEVO.…, show()

### Community 45 - "SEC-05 email enumeration at registration"
Cohesion: 0.50
Nodes (4): API versioning (routers versioned, models/schemas shared), SEC-05 email enumeration at registration, UX-09 versions share models and schemas, Deferred improvements (email verification, HIBP, per-version schemas)

### Community 47 - "test_swagger_token_url_uses_active_version"
Cohesion: 0.50
Nodes (4): _login_version(), Versión para el botón Authorize de Swagger: la más reciente no deprecada., UX-31: tokenUrl apunta a la versión activa más reciente; login documenta…, test_swagger_token_url_uses_active_version()

### Community 48 - "3. Puntos nuevos"
Cohesion: 0.09
Nodes (21): 1. Resumen, 2. MUST → cumplimiento, 3. Puntos nuevos, 4. Lo que me gustó, 5. Fricciones restantes (de mi plan, F-01..12), 6. Valoración para vender, Fase 2 · Validación del usuario (freelancer + cliente), UX-67 · Alta · El zip entregado no lleva la configuración de correo elegida (+13 more)

### Community 49 - "refresh_race.py"
Cohesion: 0.67
Nodes (3): main(), Carrera en /auth/refresh con DOS peticiones simultáneas (el caso realista: el…, trial()

### Community 53 - "Settings"
Cohesion: 0.07
Nodes (14): Any, field_validator, Backend efectivo: el configurado o el de por defecto del entorno., ¿Hay algún flujo de cuenta por correo? (habilita el cambio de email)., Contraseña SMTP (de la variable o de SMTP_PASSWORD_FILE, p. ej. Docker secrets)., Settings, BaseSettings, check() (+6 more)

### Community 54 - "cli.py"
Cohesion: 0.10
Nodes (30): check(), _clean(), _count_unverified(), db_prune(), _email_rows(), _load_app_settings(), _privacy_rows(), _prune() (+22 more)

### Community 55 - "test_new_api.py"
Cohesion: 0.22
Nodes (15): _git(), _load(), _new(), fixture, Path, scripts/new_api.py: solo copia lo versionado y no deja pasar secretos ni datos…, La plantilla versionada no debe disparar el escáner (falsos positivos)., UX-67: la configuración NO secreta de correo va también a `.env.example` (lo… (+7 more)

### Community 56 - "3. Hallazgos nuevos"
Cohesion: 0.12
Nodes (16): 0. Resumen, 1. Casos ST → estado → evidencia, 2. Requisitos MUST, 3. Hallazgos nuevos, 4. Veredicto, Controles verificados que funcionan (destacados), Cómo lo he verificado, Fase 2 – Validación de seguridad (correo, verificación de email y recuperación de contraseña) (+8 more)

### Community 57 - "endpoints/auth.py"
Cohesion: 0.10
Nodes (34): ErrorBody, BaseModel, Forma de las respuestas de error (para OpenAPI y clientes generados)., login(), logout(), logout_all(), BackgroundTasks, Depends (+26 more)

### Community 58 - "Ronda 7 – Informe de usuario (desarrollador que crea y entrega APIs a clientes)"
Cohesion: 0.22
Nodes (8): 0. Qué he hecho, 1. Puntos encontrados, 2. README para clientes (lo que recibe el cliente final), 3. Hooks y acciones: valoración, 4. Lo que me ha gustado, 5. Valoración, Mejoras concretas, Ronda 7 – Informe de usuario (desarrollador que crea y entrega APIs a clientes)

### Community 59 - "Job"
Cohesion: 0.12
Nodes (28): HookContext, Any, UUID, Hooks de lógica personalizada para los recursos generados. Cada recurso tiene…, Lo que recibe cada hook: sesión de BD y quién hace la petición., Encola una tarea pesada para el worker (no bloquea la petición)., Job, backoff_seconds() (+20 more)

### Community 60 - "email_preview"
Cohesion: 0.19
Nodes (13): _alembic_config(), db_current(), db_downgrade(), db_history(), db_upgrade(), email_preview(), Genera el HTML y el texto de las plantillas con datos de ejemplo., Aplica migraciones (por defecto hasta la última). (+5 more)

### Community 61 - "conftest.py"
Cohesion: 0.24
Nodes (16): admin(), admin_headers(), client(), _database(), db(), mail(), other_headers(), other_user() (+8 more)

### Community 62 - "Fase 2 — Plan técnico del desarrollador: correo, verificación de email y recuperación de contraseña"
Cohesion: 0.06
Nodes (35): 0. Principios que condicionan el diseño, 1.1 Decisión: tabla de tokens de un solo uso (y no campos en `users`), 1.2 `app/models/account_token.py`, 1.3 Cambios en `users`, 1.4 Migración, 1.5 Limpieza, 1. Modelo de datos, 2.1 Tabla (+27 more)

### Community 63 - "ronda7_checks.py"
Cohesion: 0.33
Nodes (3): brief(), Response, Ronda 7: cola de trabajos, acciones generadas y NullByteGuard por HTTP.…

### Community 64 - "ready"
Cohesion: 0.21
Nodes (11): HealthStatus, live(), BaseModel, get, Request, Response, SessionDep, El proceso está vivo (para liveness probes). No toca la base de datos. (+3 more)

### Community 66 - "2. Historias de usuario: CLIENTE / FRONTEND"
Cohesion: 0.06
Nodes (32): 0. Lo que hay hoy y condiciona el diseño, 1. Historias de usuario: FREELANCER, 2. Historias de usuario: CLIENTE / FRONTEND, 3.1 Variables sugeridas (bloque nuevo en `.env.example`), 3.2 Proveedores: qué merece la pena, 3.3 Plantillas de email, 3.4 Envío y robustez (lo que el cliente nota), 3.5 Integración con `apigen` (+24 more)

### Community 81 - "_stale_race"
Cohesion: 0.22
Nodes (9): HTTPException, Reproduce de forma determinista la carrera de SEC-01: el "perdedor" leyó la…, SEC-01: el perdedor de la carrera recibe 401 (no 500) y la familia se revoca., UX-19: dos pestañas del mismo cliente -> 409 sin revocar; el token del ganador…, Condición T2: tras un 409 refresh_token_rotated, si el cliente no tiene un…, _stale_race(), test_logout_after_409_revokes_the_whole_family(), test_refresh_race_loser_revokes_family_without_grace() (+1 more)

### Community 82 - "api-template"
Cohesion: 0.50
Nodes (3): api-template, Cómo trabajar aquí, graphify

### Community 83 - "test_email.py"
Cohesion: 0.06
Nodes (56): _email_hint(), email_test(), Envía YA un correo de prueba (sin la cola) con la configuración actual., environment(), get_backend(), reset_backend(), build_link(), Enlaces de los correos: SOLO desde FRONTEND_URL + EMAIL_LINK_* (REQ-L01/L02).… (+48 more)

### Community 84 - "test_jobs.py"
Cohesion: 0.16
Nodes (29): JobStatus, StrEnum, claim(), prune_jobs(), Reclama hasta `limit` trabajos listos y los marca como `running`. Con `job_id`,…, Borra trabajos terminados más antiguos que la retención configurada., _enqueue(), _job() (+21 more)

### Community 85 - "endpoints/account.py"
Cohesion: 0.07
Nodes (54): _already_done(), features(), forgot_password(), BackgroundTasks, get, limit, post, Request (+46 more)

### Community 86 - "EmailMessage"
Cohesion: 0.07
Nodes (44): DisabledBackend, EmailBackend, EmailError, PermanentEmailError, Exception, Interfaz de los backends de correo y sus errores. Los mensajes de error son…, Fallo pasajero (red, timeout, SMTP 4xx): se reintenta con el backoff de la cola., Fallo definitivo (SMTP 5xx, autenticación, destinatario rechazado): no se… (+36 more)

### Community 87 - "TokenPurpose"
Cohesion: 0.15
Nodes (30): mask_email(), n***@dominio.com: para mostrar en avisos sin exponer la dirección completa., StrEnum, TokenPurpose, issue(), Crea un token (sin commit) y devuelve (token_en_claro, fila)., ttl(), account_exists() (+22 more)

### Community 88 - "services/auth.py"
Cohesion: 0.12
Nodes (39): generate_refresh_token(), hash_token(), looks_like_refresh_token(), Devuelve (token_en_claro, hash). El token solo se entrega al cliente., Refresh token opaco. Solo se guarda su hash SHA-256. Todos los tokens de una…, RefreshToken, BaseModel, TokenPair (+31 more)

### Community 89 - "worker.py"
Cohesion: 0.14
Nodes (21): decorator(), TaskDef, _child_main(), _execute(), main(), _main(), _mp_context(), _process_slots() (+13 more)

### Community 90 - "User"
Cohesion: 0.08
Nodes (42): current_user(), error_responses(), get_principal(), Principal, Any, Depends, HTTPException, Request (+34 more)

### Community 91 - "mail.py"
Cohesion: 0.11
Nodes (28): Registro de tareas en segundo plano. Importar este paquete registra todas las…, _circuit_open(), _count_since(), EmailChangePayload, EmailPayload, _gate(), _limits(), _lock_account() (+20 more)

### Community 92 - "Environment"
Cohesion: 0.33
Nodes (6): Environment, StrEnum, UX-17: en desarrollo, sin CORS_ORIGINS, se admite cualquier localhost., Ronda 7: el 422 del NUL iba por fuera de CORS (el navegador veía un error de…, test_dev_cors_allows_localhost_frontends(), test_nul_422_has_cors_headers_and_right_loc()

### Community 93 - "env.py"
Cohesion: 0.39
Nodes (7): _configure(), do_run_migrations(), Entorno de Alembic (async). La URL sale de DATABASE_URL, nunca de alembic.ini., run_async_migrations(), run_migrations_offline(), _skip_empty(), Connection

### Community 94 - "utcnow"
Cohesion: 0.12
Nodes (25): _revoke_sessions(), utcnow(), consume(), invalidate(), prune(), AsyncSession, timedelta, UUID (+17 more)

### Community 95 - "Ronda 6 — Respuesta del desarrollador"
Cohesion: 0.25
Nodes (7): 1. Tabla de decisiones, 2. UX-40: decisión sobre soft delete con hijos, 3. SEC-25 / UX-39: recomendación técnica (sin tocar `.claude/`), 4. Observaciones nuevas y pendientes, 5. Ficheros modificados, Estado final, Ronda 6 — Respuesta del desarrollador

### Community 96 - "spec.py"
Cohesion: 0.08
Nodes (26): pluralize(), Utilidades de nombres (singular/plural, snake_case/PascalCase)., ActionSpec, coerce_value(), format_errors(), load_specs(), load_specs_with_sources(), Any (+18 more)

### Community 97 - "call"
Cohesion: 0.11
Nodes (12): add_listener, FastHttpUser, Attacker, call(), _load_products(), Member, Pruebas de estrés con Locust. Usuarios virtuales (el peso indica la…, Tráfico hostil: aquí la respuesta "esperada" es un rechazo. (+4 more)

### Community 98 - "Ronda 8 — Respuesta del desarrollador a la ronda 7"
Cohesion: 0.25
Nodes (7): 1. Seguridad, 2. Usabilidad, 3. README para clientes (sección 2 del informe del usuario), 4. Pospuesto o rechazado (resumen), 5. Ficheros modificados, 6. Notas para la siguiente ronda, Ronda 8 — Respuesta del desarrollador a la ronda 7

### Community 99 - "logging.py"
Cohesion: 0.18
Nodes (10): _escape(), JSONFormatter, Logging estructurado con request-id propagado mediante contextvars., Escapa caracteres de control (CR/LF...): impide falsificar líneas de log con…, Formato legible para desarrollo: una línea por evento, con los campos `extra`…, _RequestIdFilter, TextFormatter, LogRecord (+2 more)

### Community 100 - "4. Requisitos"
Cohesion: 0.11
Nodes (18): 0. Punto de partida (lo que ya existe y condiciona el diseño), 1. Superficie nueva de referencia, 2. Modelo de amenazas, 3. Decisiones de diseño recomendadas (resumen argumentado), 4.10 Registros y auditoría (G), 4.1 Tokens (T), 4.2 Enumeración y respuesta uniforme (E), 4.3 Flujos (F) (+10 more)

### Community 101 - "Fase 2: correcciones de la validación (SEC-40..45, UX-67..80)"
Cohesion: 0.25
Nodes (7): 1. Seguridad, 2. Usuario, 3. Verificación, 4. Cambios de comportamiento a tener en cuenta, 5. Pendiente o justificado, 6. Ficheros tocados en esta ronda, Fase 2: correcciones de la validación (SEC-40..45, UX-67..80)

### Community 102 - "config.py"
Cohesion: 0.14
Nodes (18): _address_problem(), _data_key_problems(), _email_problems(), get_settings(), _has_control(), _is_local_host(), _link_problem(), _proxy_problems() (+10 more)

### Community 104 - "security.py"
Cohesion: 0.18
Nodes (13): AccessToken, _build_keyring(), create_access_token(), _is_sequence(), _KeyRing, _kid(), _limiter(), password_problems() (+5 more)

### Community 105 - "test_audit.py"
Cohesion: 0.14
Nodes (22): _canonical(), _digest(), _key(), Any, Registro de auditoría: eventos de seguridad estructurados en el logger…, Comprueba la cadena de los eventos de auditoría de un log JSON (una línea por…, verify_lines(), VerifyReport (+14 more)

### Community 108 - "add"
Cohesion: 0.50
Nodes (5): add(), Crea un recurso CRUD completo desde la línea de comandos., Permissions, BaseModel, RateLimits

### Community 109 - "Fase 2: plan consolidado (recuperación de contraseña, verificación de email y correo por cliente)"
Cohesion: 0.22
Nodes (8): 1. Arquitectura acordada (los tres coinciden), 2. Endpoints, 3. Decisiones sobre los puntos en desacuerdo, 4. Configuración por cliente (resumen de variables), 5. Herramientas y entrega, 6. Orden de implementación, 7. Validación final, Fase 2: plan consolidado (recuperación de contraseña, verificación de email y correo por cliente)

### Community 111 - "Fase 2: implementación del desarrollador (correo, verificación de email y recuperación de contraseña)"
Cohesion: 0.22
Nodes (8): 1. Pasos del plan (§6): cambio → ficheros → tests, 2. Requisitos MUST de seguridad (`fase2-plan-seguridad.md` §4), 3. MUST del usuario (`fase2-plan-usuario.md` §6), 4. Desviaciones del plan y motivo, 5. Instrucciones para la validación, 6. Pendiente o para decidir, 7. Ficheros, Fase 2: implementación del desarrollador (correo, verificación de email y recuperación de contraseña)

### Community 112 - "docs_accounts.py"
Cohesion: 0.23
Nodes (12): account_section(), account_settings(), mismatches(), modes(), Path, Sección del README del cliente sobre los flujos de cuenta por correo (en/es).…, Sección "Correos de cuenta" (vacía si no hay flujos activos)., `.env.example` + `.env` + variables de entorno (UX-79), solo para las claves de… (+4 more)

### Community 114 - "test_crypto.py"
Cohesion: 0.18
Nodes (22): check_keys(), decrypt(), encrypt(), EncryptedText, EncryptionError, key_id(), _keys(), parse_key() (+14 more)

### Community 117 - "_ChildError"
Cohesion: 0.40
Nodes (3): _ChildError, Exception, Excepción no controlada dentro del proceso de la tarea.

### Community 118 - "headers_for"
Cohesion: 0.15
Nodes (21): headers_for(), EMAIL_DELIVERY=inline (desarrollo): el correo sale sin worker., test_inline_delivery_runs_the_job_after_the_response(), _add_note(), _note_exists(), _notes_table(), fixture, UUID (+13 more)

### Community 119 - "_environment"
Cohesion: 0.83
Nodes (4): _environment(), Path, templates_dir(), SandboxedEnvironment

### Community 120 - "types.py"
Cohesion: 0.11
Nodes (31): datetime, UUID, Tipos de columna y generadores de IDs., UUID v7 (RFC 9562): ordenado en el tiempo, así los índices B-tree se mantienen…, DateTime siempre en UTC y con tzinfo, también en SQLite (que no guarda zona)., UTCDateTime, uuid7(), AccountToken (+23 more)

### Community 122 - "test_bad_tokens_get_the_same_400"
Cohesion: 0.67
Nodes (3): parametrize, ST-13/16: forma inválida, otro propósito o tamaño enorme → mismo 400, sin 500., test_bad_tokens_get_the_same_400()

### Community 125 - "test_client_readme_documents_account_flows"
Cohesion: 0.25
Nodes (7): parametrize, ST-32: el idioma nunca se concatena a una ruta., ST-34/35/31: la app no arranca, con un mensaje que dice qué variable cambiar., apigen docs: la sección de cuentas sale solo con los flujos activos., test_client_readme_documents_account_flows(), test_language_is_whitelisted(), test_production_mail_misconfiguration_refuses_to_start()

### Community 126 - "ResourceSpec"
Cohesion: 0.09
Nodes (30): ensure_user_module(), hooks_module(), Path, Crea el módulo si no existe o añade al final las funciones que falten. Devuelve…, render_resource(), tasks_module(), _defaults(), Any (+22 more)

### Community 127 - "test_500_keeps_security_headers_and_request_id"
Cohesion: 0.67
Nodes (3): SEC-06: el 500 se genera dentro de la pila de middlewares., test_500_keeps_security_headers_and_request_id(), boom()

### Community 129 - "apigen: a secure FastAPI generator, built with AI agents"
Cohesion: 0.10
Nodes (20): 1. Controles añadidos en este hardening, 2. Procedimientos operativos, 3. Riesgos residuales y decisiones, 4. Responsabilidad del operador (fuera del código), Controles que ya existían (relación con los criterios), Hardening SOC 2 e ISO/IEC 27701: controles, evidencias y responsabilidades, Personal guide for using the API generator, API Template (FastAPI + apigen generator) (+12 more)

### Community 130 - "json_log"
Cohesion: 0.40
Nodes (4): _Chain, json_log(), fixture, Captura los eventos de `app.audit` tal como saldrían en el log JSON.

### Community 132 - "Inventario de datos personales"
Cohesion: 0.33
Nodes (5): A completar por el responsable (fuera de los marcadores: apigen no lo toca), Derechos de los interesados, Inventario de datos personales, Recursos generados (`resources/*.yaml`), Tablas del núcleo (plantilla)

## Knowledge Gaps
- **220 isolated node(s):** `run_loadtest.sh script`, `PYTHONPATH`, `ENVIRONMENT`, `DOCS_ENABLED`, `LOG_LEVEL` (+215 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 975 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `User` connect `User` to `command`, `test_security.py`, `test_auth.py`, `mail.py`, `users.py`, `APIError`, `create_user`, `endpoints/account.py`, `cli.py`, `TokenPurpose`, `types.py`, `endpoints/auth.py`, `headers_for`, `services/auth.py`, `test_account.py`, `conftest.py`, `utcnow`?**
  _High betweenness centrality (0.070) - this node is a cross-community bridge._
- **Why does `utcnow()` connect `utcnow` to `command`, `Job`, `crud/base.py`, `mail.py`, `users.py`, `test_account.py`, `test_email.py`, `test_jobs.py`, `endpoints/account.py`, `cli.py`, `EmailMessage`, `types.py`, `TokenPurpose`, `User`, `services/auth.py`, `create_user`, `headers_for`?**
  _High betweenness centrality (0.066) - this node is a cross-community bridge._
- **Why does `task()` connect `task` to `spec.py`, `call`, `TokenPurpose`, `worker.py`, `mail.py`?**
  _High betweenness centrality (0.034) - this node is a cross-community bridge._
- **Are the 60 inferred relationships involving `User` (e.g. with `_count_unverified()` and `_revoke_sessions()`) actually correct?**
  _`User` has 60 INFERRED edges - model-reasoned connections that need verification._
- **Are the 45 inferred relationships involving `ResourceSpec` (e.g. with `_warn_specs()` and `build_context()`) actually correct?**
  _`ResourceSpec` has 45 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `task()` (e.g. with `decorator()` and `ValueError`) actually correct?**
  _`task()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `run_loadtest.sh script`, `PYTHONPATH`, `ENVIRONMENT` to the rest of the system?**
  _220 weakly-connected nodes found - possible documentation gaps or missing edges._