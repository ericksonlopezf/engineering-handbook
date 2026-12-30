# HB-ADR-003: Angular Signals over NgRx for State Management

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-003). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-07-15

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson Lopez |
| **Repos** | `angular-enterprise-app` |

---

## Context

`angular-enterprise-app` is an enterprise SPA that manages authentication state, product catalog, and UI state (loading, toasts, pagination). State management libraries in Angular range from zero (local component state) to full Redux (NgRx Store).

The question: **what is the right level of state management for a SPA consuming a REST API?**

---

## Decision

Use **Angular 22 Signals** (`signal`, `computed`, `effect`) as the primary state management mechanism. No NgRx.

---

## Reasoning

### 1. Signals replace the need for NgRx for most use cases

NgRx was necessary before Signals because Angular's change detection (Zone.js) required observables to trigger updates. Angular 22's Signal-based change detection is granular by default:

```typescript
// NgRx — required 5 files: action, reducer, effect, selector, facade
// For: "load products and track loading state"

// Signals — same behavior in one service
@Injectable({ providedIn: 'root' })
export class ProductService {
  readonly isLoading = signal(false);
  readonly products  = signal<Product[]>([]);

  load(): void {
    this.isLoading.set(true);
    this.http.get<Product[]>('/api/products').subscribe({
      next: data => { this.products.set(data); this.isLoading.set(false); },
      error: ()   => this.isLoading.set(false)
    });
  }
}
```

### 2. Derived state with `computed` replaces selectors

NgRx selectors are memoized derivations of store state. `computed()` provides the same:

```typescript
// NgRx selector
const selectIsAdmin = createSelector(
  selectUser,
  (user) => user?.roles.includes('Admin') ?? false
);

// Signals computed (same memoization behavior)
readonly isAdmin = computed(() => this._user()?.roles.includes('Admin') ?? false);
```

### 3. Complexity budget

NgRx is the right tool when:
- Multiple components need to share state across non-related parts of the tree
- Time-travel debugging is needed (Redux DevTools)
- The team > 5 developers with distinct domains of ownership
- State mutations need explicit audit trails

`angular-enterprise-app` has 5 routes and a single feature domain (products + auth). NgRx would add 200+ lines of boilerplate for marginal benefit.

### 4. Bundle size

NgRx adds ~45KB (gzipped) to the initial bundle. Angular Signals are built into `@angular/core` — zero additional bundle.

---

## Architecture

```
AuthService         → signal<UserInfo | null>
                      computed: isAuthenticated, isAdmin, displayName

ToastService        → signal<Toast[]>
                      methods: success(), error(), warning() add/remove

ProductService      → signal<boolean> isLoading, isSaving
                      (data lives in component signals for page isolation)

Component state     → signal<PagedList<Product> | null> data
                      signal<boolean> showModal
                      computed: pages (pagination range)
```

### What stays in RxJS

HTTP requests remain Observable-based (Angular's `HttpClient` returns Observables). The pattern is:
- **Observables** for async HTTP operations (one-shot, no shared state)
- **Signals** for reactive state that the template reads

```typescript
// Observable for HTTP, Signal for state
this.productService.getAll(params).subscribe({
  next: data => this.data.set(data),   // Observable → Signal
  error: err => this.toast.error(...)
});
```

---

## Consequences

### Positive
- 60% less boilerplate than NgRx for the same functionality
- Template reads are auto-tracked — no `async` pipe, no `| push`
- `computed()` is lazy and memoized — only recomputes when dependencies change
- Built-in, no extra dependency
- Easier to unit test (set signal values directly in tests)

### Negative
- No Redux DevTools — harder to debug state transitions in complex scenarios
- No time-travel debugging
- If the app grows to need cross-module state sharing, migrating to NgRx Signal Store is required (though the API is similar)

### Migration path

If complexity grows: Angular's **NgRx Signal Store** (`@ngrx/signals`) uses the same Signal API surface and can be adopted incrementally without rewriting.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| NgRx Store (full) | Excessive boilerplate for single-domain SPA; 45KB bundle cost |
| NgRx Signal Store | Appropriate for multi-team projects; overkill here |
| Akita / Elf | Third-party, less maintained than NgRx |
| BehaviorSubject only | Signals provide better ergonomics and template integration |
| Component-only state | Auth state needs to be shared — requires a service layer |

---

## References

- Implementation: [`angular-enterprise-app/src/app/core/auth/auth.service.ts`](https://github.com/ericksonlopezf/angular-enterprise-app)
- Angular Signals official docs: https://angular.dev/guide/signals
- NgRx Signal Store: https://ngrx.io/guide/signals
