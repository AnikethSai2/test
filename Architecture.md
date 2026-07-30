# Architecture

**Project:** FairShare
**Status:** Active
**Phase:** Architecture
**Last Updated:** 2026-07-30

---

# Architectural Principles

These principles guide every technical decision.

- Offline-first
- Feature-First Clean Architecture
- Progressive Disclosure
- Long-term maintainability over short-term convenience
- Business logic remains independent of Flutter
- Business logic remains independent of the database
- The database is an implementation detail
- The UI reacts to state rather than controlling business logic
- Prefer explicitness over magic
- Minimize unnecessary code generation

---

# 1. Overall Architecture

**Decision:** Feature-First Clean Architecture

**Status:** Frozen ✅

## Layers

Presentation
↓
Domain
↓
Data

### Presentation

Responsible for:

- Screens
- Widgets
- Navigation
- Riverpod Providers
- UI State

Contains **no business logic**.

---

### Domain

Responsible for:

- Entities
- Business Rules
- Use Cases
- Repository Interfaces

The Domain layer is pure Dart.

It must never depend on:

- Flutter
- Riverpod
- Drift
- SQLite
- go_router

---

### Data

Responsible for:

- Drift
- DAOs
- Repository Implementations
- Local Storage
- Future Sync Infrastructure

This is the only layer that knows persistence exists.

---

# 2. Storage

**Decision:** Drift

**Status:** Frozen ✅

## Reason

Chosen because it provides:

- Relational modeling
- SQLite foundation
- Excellent migrations
- Active maintenance
- Strong future sync compatibility

Drift remains an implementation detail.

---

# 3. Repository Pattern

**Status:** Frozen ✅

Dependency flow:

Presentation
↓
Use Cases
↓
Repository Interfaces
↓
Repository Implementations
↓
DAO
↓
Drift

Presentation never communicates directly with Drift.

---

# 4. State Management

**Decision:** Riverpod

**Status:** Frozen ✅

## Reason

Chosen because:

- Excellent fit for Clean Architecture
- Feature scalability
- Compile-time safety
- Strong reactive composition
- Minimal boilerplate

## Architectural Rules

### Rule 1

Presentation Providers may depend only on Use Cases.

They must never directly access Repositories or DAOs.

---

### Rule 2

Riverpod manages UI state only.

Business rules belong exclusively inside the Domain layer.

---

### Rule 3

Drift is the single source of truth.

Riverpod observes data but never replaces persistence.

---

### Rule 4

Prefer manual Riverpod providers.

Avoid annotation/code generation unless it provides clear value.

---

### Rule 5

Feature-scoped `.family` providers should default to `autoDispose`.

Use `keepAlive` only intentionally.

---

# 5. Navigation

**Decision:** go_router

**Status:** Frozen ✅

## Reason

Chosen because:

- Official Flutter routing solution
- Excellent Riverpod compatibility
- Strong deep linking support
- Minimal boilerplate
- No mandatory code generation
- Suitable for future expansion

## Architectural Rules

### Rule 1

Navigation belongs exclusively to the Presentation layer.

---

### Rule 2

Business logic never performs navigation.

Navigation occurs only as a reaction to UI state.

---

### Rule 3

Router redirects must be decomposed into independent guard functions.

Example:

AuthGuard

↓

OnboardingGuard

↓

SyncGuard

↓

null

Avoid a monolithic redirect function.

---

### Rule 4

Maintain exactly one Riverpod → go_router bridge.

The rest of the application remains unaware of this integration.

---

### Rule 5

Avoid raw route strings.

Use centralized typed route helpers.

---

### Rule 6

Each feature owns its own route definitions.

Example:

features/

groups/

presentation/routes.dart

expenses/

presentation/routes.dart

settings/

presentation/routes.dart

The application router composes them.

---

### Rule 7

Every deep-linkable route must gracefully handle missing local data.

Never assume requested entities already exist in Drift.

---

# Frozen Decisions

| Decision | Status |
|----------|--------|
| Feature-First Clean Architecture | ✅ |
| Drift | ✅ |
| Repository Pattern | ✅ |
| Riverpod | ✅ |
| go_router | ✅ |
| Folder Structure | ✅ |
| Dependency Injection | ✅ |

---


---

# 6. Folder Structure

**Status:** Frozen ✅

## Project Structure

```text
lib/

app/

core/
    domain/
    infrastructure/

features/
    onboarding/
    groups/
    expenses/
    settlements/
    settings/

main.dart

test/
    integration/
```

## Shared Domain

`core/domain` contains only concepts genuinely shared across multiple features.

Examples include:

- Shared domain entities
- Shared value objects
- Shared domain services (e.g. BalanceCalculator, DebtSimplifier)

Feature-specific business rules remain inside their respective features.

Move code into `core/domain` only after it has proven to be shared by multiple features.

---

## Shared Infrastructure

`core/infrastructure` contains technical concerns shared by the application.

Examples include:

- Drift database
- Routing
- Logging
- Theme
- Error handling
- Constants
- Utility classes

Business rules never belong in `core/infrastructure`.

---

## Feature Structure

Every feature follows the same structure.

```text
feature/

    data/

    domain/

    presentation/
        screens/
        widgets/
        providers/
        routes.dart

    di.dart
```

---

# 7. Dependency Injection

**Status:** Frozen ✅

Each feature owns its own dependency registration.

Example:

```text
expenses/
    di.dart

groups/
    di.dart

settings/
    di.dart
```

Each feature registers:

- repositories
- use cases
- providers

The application bootstrap assembles these registrations.

Avoid a monolithic global dependency registration file.

---

# 8. Shared Domain Services

Cross-feature business logic belongs in shared domain services.

Examples:

- Balance calculation
- Debt simplification

These services:

- contain pure business logic
- contain no Flutter
- contain no Riverpod
- contain no Drift
- contain no repository implementations
