# Frontend Interview Questions and Answers

**For:** Backend/full-stack engineers preparing for frontend-focused interview rounds  
**Coverage:** HTML, CSS, JavaScript, TypeScript, React, Redux Toolkit, API integration, testing, accessibility, performance, security, and frontend design  
**Level:** Mid-level interview concepts, with answers intended to be spoken clearly in about 45–90 seconds

## How to use this guide

This is a broad interview checklist, not a claim that every company will ask every question. Practise the high-priority questions first and connect answers to code you have actually written.

For each question:

1. Hide the answer and explain the concept aloud.
2. Give a direct definition, explain the trade-off, and add a small example.
3. Mark it **Green** if you can answer and handle a follow-up, **Yellow** if you need a prompt, or **Red** if you need to review it.
4. Revisit Yellow and Red answers tomorrow, after three days, and after one week.

### Be accurate about your experience

You have about four years of backend experience. If your hands-on React experience is newer, say that directly. For example:

> “I have about four years of software engineering experience, primarily in backend development with Node.js, TypeScript, and AWS. I’m currently building practical React experience and can explain the components, state, API integration, and testing in the feature I’ve built.”

Do not describe four years as four years of React work unless that is true. A strong candidate can explain their actual depth and show how their backend experience helps them build reliable full-stack features.

---

## 1. HTML and browser fundamentals

### 1. What is semantic HTML, and why does it matter?

Semantic HTML uses elements according to their meaning, such as `<main>`, `<nav>`, `<button>`, and `<article>`, instead of using generic containers for everything. It improves the structure understood by browsers, assistive technology, and search engines. I use a real `<button>` for an action because it already supports keyboard interaction and expected behavior.

### 2. What is the difference between `<div>` and `<span>`?

Both are generic containers without built-in semantic meaning. A `<div>` is normally a block-level container, while a `<span>` is normally inline. I choose semantic elements when one applies; I use these generic elements for grouping or styling when no semantic element fits.

### 3. What is the DOM?

The DOM is the browser’s object representation of an HTML document. JavaScript can read and modify it, and the browser uses it together with CSS and layout rules to render the page. In React, I usually describe the desired UI in components and let React update the DOM rather than manually changing nodes.

### 4. What is the difference between `async` and `defer` on a script?

Both let the browser download a script without blocking HTML parsing during most of the download. `async` runs as soon as it is ready, so execution order is not guaranteed. `defer` runs after HTML parsing and preserves document order, which is usually more suitable for scripts that depend on the parsed document or one another.

### 5. How do HTML forms work?

A form groups user inputs and provides a submission mechanism. Each input should have an accessible label and an appropriate type; the submit handler should validate data and report errors clearly. Browser validation is useful for user experience, but the backend must validate again because client-side checks can be bypassed.

### 6. What is the difference between a button and a link?

A link navigates to a resource or location; a button performs an action on the current page, such as saving a form or opening a dialog. Using the correct element gives users and assistive technology the right behavior and keyboard interactions. I avoid styling a clickable `<div>` to act like either one unless there is a compelling reason and I implement the missing semantics correctly.

### 7. What are `localStorage`, `sessionStorage`, and cookies?

`localStorage` persists key-value data for an origin until cleared; `sessionStorage` is scoped to a browsing tab/session. Cookies are sent with matching HTTP requests and can be configured with attributes such as `HttpOnly`, `Secure`, and `SameSite`. I do not store sensitive credentials in browser storage without understanding the XSS risk; authentication design should consider both XSS and CSRF.

### 8. What is the difference between an HTML attribute and a DOM property?

An attribute is part of the markup or element configuration, while a DOM property is the current value exposed by the browser object. Some properties reflect attributes, but user interaction can change the live property without changing the original markup attribute. For example, an input’s current `.value` can differ from its initial `value` attribute.

### 9. What are `data-*` attributes used for?

They let HTML elements carry custom data such as `data-testid` or domain identifiers, accessible through the DOM’s `dataset` property. I use them selectively for integration with scripts or tests, not as a replacement for application state or semantic attributes. User-facing behavior should not depend on fragile test-only selectors when better queries are available.

### 10. How do you make an image accessible?

I provide meaningful alternative text when the image conveys content. For decorative images, I use an empty alt value so screen readers can skip them. I also consider intrinsic dimensions, responsive sizing, and loading behavior to avoid layout shifts and unnecessary downloads.

---

## 2. CSS and responsive layout

### 11. Explain the CSS box model.

An element’s box consists of content, padding, border, and margin. With the default `content-box`, declared width applies to content and padding/border add to its rendered size. `box-sizing: border-box` includes padding and border inside the declared width, which makes layout sizing easier to reason about.

### 12. What is CSS specificity?

Specificity is one factor the cascade uses to choose between competing selectors. Inline styles generally outrank ID selectors, which outrank class/attribute/pseudo-class selectors, which outrank element selectors; source order and cascade layers also matter. I avoid escalating specificity unnecessarily and prefer component-scoped, understandable styles over repeated `!important` rules.

### 13. What is the difference between `display: none`, `visibility: hidden`, and `opacity: 0`?

`display: none` removes the element from layout and usually from the accessibility tree. `visibility: hidden` keeps its layout space but hides it. `opacity: 0` makes it transparent while it can still occupy space and may remain interactive, so I also manage pointer and focus behavior when hiding content this way.

### 14. When would you use Flexbox versus CSS Grid?

Flexbox is well suited for arranging items primarily along one dimension, such as a row or column with alignment and spacing. Grid is designed for two-dimensional layouts with rows and columns. I choose the simplest layout model that matches the design; they can also be combined.

### 15. Explain `position: relative`, `absolute`, `fixed`, and `sticky`.

`relative` keeps the element in normal flow and allows offset positioning; it can also establish a containing block for an absolute child. `absolute` is removed from normal flow and positioned relative to a containing block. `fixed` is positioned relative to the viewport in common cases, while `sticky` behaves normally until a scroll threshold is reached within its scrolling context.

### 16. How do you build responsive layouts?

I start with flexible layout primitives and content that can grow or wrap, then add media queries where the layout needs a real change. I use relative units and constraints such as `min()`, `max()`, or `clamp()` when appropriate, and test actual narrow and wide viewports. Responsive design should include interaction and readability, not just shrinking the desktop layout.

### 17. What are media queries?

Media queries apply CSS conditionally based on characteristics such as viewport width, orientation, or user preferences. They are useful for layout breakpoints and preferences like reduced motion. I choose breakpoints based on when the content stops working well rather than targeting a specific phone model.

### 18. What is the difference between `px`, `em`, and `rem`?

CSS pixels are a reference unit, not necessarily one physical display pixel. `em` is relative to the relevant font size, often the current element’s inherited or computed font size, while `rem` is relative to the root element’s font size. Relative units can make scaling and typography more consistent, but I use them deliberately because nested `em` values can compound.

### 19. What is a stacking context and why can `z-index` appear not to work?

`z-index` is compared within stacking contexts, not as one universal page-wide number. Properties such as positioned elements with a non-auto `z-index`, transforms, and some opacity/filter settings can create new stacking contexts. When a layer appears behind another, I inspect the ancestor stacking contexts instead of only increasing the child’s `z-index`.

### 20. How do you organize CSS in a growing application?

I use clear component boundaries, consistent naming, and shared design tokens for colors, spacing, and typography. Depending on the project, CSS Modules, scoped styles, or a utility system can help avoid collisions; the key is consistency and maintainability. I avoid global selectors that unexpectedly affect unrelated features.

### 21. What is the difference between a pseudo-class and a pseudo-element?

A pseudo-class selects an element in a state or relationship, such as `:hover`, `:focus-visible`, or `:first-child`. A pseudo-element styles a particular part or generated content, such as `::before` or `::placeholder`. I do not rely on hover alone for essential actions because touch and keyboard users need equivalent access.

### 22. How do you make keyboard focus visible?

I preserve or provide a clear focus indicator for interactive elements, often using `:focus-visible` to show it for keyboard navigation without unnecessarily changing pointer styling. I test navigation with Tab, Shift+Tab, Enter, Space, and Escape where relevant. Removing outlines without a visible replacement makes the interface harder to use.

---

## 3. JavaScript and browser behavior

### 23. What is the difference between `var`, `let`, and `const`?

`var` is function-scoped and can be redeclared, which can create surprising behavior. `let` and `const` are block-scoped; `const` prevents reassignment of the binding, not mutation of an object it references. I use `const` by default and `let` when reassignment is necessary, and generally avoid `var` in modern code.

### 24. What is a closure?

A closure is a function together with access to variables from its surrounding lexical scope, even after that outer function has returned. Closures are useful for callbacks, event handlers, and encapsulating state. They can also keep references alive longer than expected, so I consider cleanup for long-lived listeners or subscriptions.

### 25. Explain hoisting and the temporal dead zone.

JavaScript processes declarations before executing a scope, but the behavior depends on declaration type. Function declarations can be called before their textual position; `var` is hoisted and initialized to `undefined`; `let` and `const` are unavailable before initialization, in the temporal dead zone. I declare variables before use to keep code clear.

### 26. How does `this` work in JavaScript?

For regular functions, `this` is determined by how the function is called, not simply where it is defined. Arrow functions do not create their own `this`; they capture it lexically. I avoid relying on implicit binding when clarity matters and use an arrow function or explicit binding where appropriate.

### 27. What is the event loop?

JavaScript executes synchronous code on its current call stack. The event loop coordinates when queued callbacks and promise reactions can run after the stack is clear, while browser or runtime APIs handle many asynchronous operations. A long synchronous task still blocks that thread and delays rendering and input handling.

### 28. What is the difference between a Promise and `async/await`?

A Promise represents a result that may be available later; it can be chained with `.then()` and `.catch()`. `async/await` is syntax for writing Promise-based flows in a more sequential style. I use `try/catch` around awaited work when I need local error handling and ensure rejected Promises are handled.

### 29. Does `fetch()` reject when the server responds with 404 or 500?

Usually not. `fetch()` rejects for network-level failures or certain request problems, but an HTTP error status still resolves to a `Response`. I check `response.ok` or the status code and throw or return a typed error so callers can handle it consistently.

### 30. What is event bubbling and event delegation?

Many DOM events propagate from the target toward ancestors, known as bubbling. Event delegation attaches one listener to a stable parent and inspects the event target, which can be useful for many or dynamically created children. I check that the target matches the intended control and account for nested elements.

### 31. What is the difference between `==` and `===`?

`==` allows type coercion before comparison, while `===` compares without coercing types. I generally use strict equality to avoid implicit conversions and make intent easier to understand. There are a few deliberate cases where coercion is useful, but they should be explicit and consistent.

### 32. Compare `map`, `filter`, `find`, and `forEach`.

`map` transforms every item into a new array; `filter` returns items that meet a condition; `find` returns the first matching item or `undefined`; `forEach` performs a side effect for each item and returns no transformed array. I choose based on intent rather than using one method for everything.

### 33. What is debouncing versus throttling?

Debouncing waits until calls stop for a chosen interval before running once, which is useful for search input. Throttling limits how often a function can run during a continuous stream of events, which can be useful for scroll or resize handlers. I also cancel pending work when the associated component or feature is no longer active.

### 34. How do you avoid race conditions when search requests finish out of order?

I cancel stale requests with `AbortController` where supported, or track a request identifier and ignore results that are no longer current. I also make sure loading and error state correspond to the latest request. This prevents a slower response for an old query from replacing newer results.

### 35. What is the difference between `null` and `undefined`?

`undefined` commonly means a value was not provided or has not been assigned; `null` is an explicit representation of no value. In TypeScript, I model optional values and nullable values intentionally rather than treating them as interchangeable. At API boundaries, I validate the actual payload because JSON has no `undefined` value.

### 36. What is immutability, and why is it useful in UI code?

Immutability means treating existing data as unchanged and creating new values when updates are needed. In React, replacing arrays or objects makes state changes explicit and helps React and memoization logic detect changes by reference. I avoid mutating existing state directly, while recognizing that libraries such as Redux Toolkit can provide an immutable update interface through Immer.

### 37. What is the difference between shallow and deep copying?

A shallow copy duplicates only the top-level object or array; nested objects remain shared references. A deep copy recursively duplicates nested values, but can be expensive and has edge cases for special objects. For state updates, I usually copy only the path I’m changing or use an appropriate immutable update tool.

### 38. What are ES modules?

ES modules use `import` and `export` to define file-level dependencies and public values. They support static analysis and tree-shaking in build tools. I keep modules focused and avoid circular dependencies because they make initialization and ownership harder to reason about.

---

## 4. React fundamentals

### 39. What is React?

React is a JavaScript library for describing user interfaces as components. Components receive inputs such as props and state and return a description of what should appear; React coordinates updates to the DOM when that description changes. It encourages reusable UI and explicit data flow, but application architecture and data-fetching choices still need to be designed.

### 40. What is JSX?

JSX is syntax that lets JavaScript code describe UI using XML-like elements. A build step transforms it into JavaScript calls that React can use. JSX is not HTML: for example, attributes use JavaScript naming conventions such as `className`, and expressions go inside braces.

### 41. What is the difference between props and state?

Props are inputs supplied by a parent and should be treated as read-only by the child. State is data owned by a component or store that can change over time and trigger an update. If multiple components need to coordinate on the same value, I usually place that state at their closest common owner or use an appropriate shared-state tool.

### 42. What causes a React component to render again?

A component may render when its state changes, its parent renders with new inputs, or a context value it consumes changes. A render is React calculating the next UI; it does not necessarily mean every DOM node is recreated. I profile before adding memoization because an extra render is not automatically a performance problem.

### 43. What is reconciliation?

Reconciliation is React’s process of comparing the new rendered element tree with the previous one to determine the updates needed. Element type, position, and keys influence whether React preserves or resets component state. Stable keys help React correctly track list items when the collection changes.

### 44. Why are keys important in React lists?

Keys give list children stable identities among siblings so React can match items across insertions, removals, and reordering. I use a stable ID from the data, not the array index when items may change order or be deleted. I avoid generating a new key on each render because that forces React to treat the item as new.

### 45. What is controlled versus uncontrolled input?

A controlled input gets its value from React state and reports edits through an event handler. An uncontrolled input keeps its current value in the DOM and can be accessed using a ref or form submission. Controlled inputs make validation and conditional UI straightforward; uncontrolled inputs can be useful for simpler forms or specialized integration.

### 46. What is lifting state up?

Lifting state up means moving shared state to the closest common ancestor of components that need to read or change it. The ancestor passes values and callbacks down as props, preserving a single source of truth. If this creates excessive prop passing or the state is broadly shared, I evaluate context or a state-management library.

### 47. What are Hooks?

Hooks are functions that let function components use React features such as state, effects, context, and refs. Hooks must be called at the top level of React function components or custom Hooks, not conditionally or inside loops, so React can preserve their call order. Custom Hooks let me share stateful logic without sharing component UI.

### 48. What does `useState` do?

`useState` gives a component a state value and a setter that schedules an update. The setter may be given a value or an updater function when the next value depends on the previous one. I update objects and arrays immutably and avoid treating the setter as an immediate synchronous assignment.

### 49. What does `useEffect` do, and when should you use it?

`useEffect` synchronizes a component with an external system, such as a subscription, timer, browser API, or network request. I do not use it for values that can be calculated during render or for work that belongs directly in an event handler. The dependency list should match the reactive values used by the effect, and cleanup should undo subscriptions or ignore/cancel stale work.

### 50. What does the dependency array in `useEffect` mean?

The dependency array tells React which reactive values the effect uses and when it needs to re-synchronize. Omitting it runs after every committed render; an empty array means the effect does not depend on changing component values, though development Strict Mode can still exercise setup and cleanup more than once. I do not suppress dependency warnings just to make an effect run less often; I restructure the code or dependencies correctly.

### 51. Why does React Strict Mode sometimes run an effect setup/cleanup cycle an extra time in development?

Strict Mode performs extra development checks to expose unsafe side effects and missing cleanup. It does not mean production necessarily runs the same extra cycle. I make effects safe to set up and clean up repeatedly, and I make server mutations idempotent rather than relying on a component effect to fire exactly once.

### 52. How do you prevent an async effect from updating state after cleanup?

I use `AbortController` if the operation supports cancellation, or a local active/cancelled flag to ignore results after cleanup. I guard every state update that depends on the async result, including loading and error state. This also helps prevent stale responses from overwriting the latest view.

### 53. What is a ref, and how is it different from state?

A ref stores a mutable value that persists across renders, and changing it does not trigger a render. I use refs for DOM access, timers, or values that should persist but are not themselves displayed. If a value changing should update the UI, it generally belongs in state instead.

### 54. What are `useMemo` and `useCallback`?

`useMemo` caches a calculated value, while `useCallback` caches a function reference between renders. They are performance tools, useful when avoiding an expensive calculation or preventing a meaningful memoized child from receiving a new reference each render. I measure or identify a clear reason before adding them because memoization adds complexity and has dependencies of its own.

### 55. What does `React.memo` do?

`React.memo` can skip rendering a component when its props compare equal by the configured comparison. It is useful when a component renders often with the same props and rendering is sufficiently expensive. It is not a guarantee against renders from the component’s own state or consumed context, and it is not a substitute for fixing data flow.

### 56. What is Context, and when would you use it?

Context lets values such as theme, locale, or authenticated user be made available to descendants without passing props through every intermediate component. It is useful for relatively broad shared values, but changes to a provider value can re-render its consumers. I avoid putting every frequently changing piece of application state into one large context.

### 57. What is an error boundary?

An error boundary catches certain errors thrown while rendering descendants and displays a fallback UI instead of letting the whole component tree fail. It does not catch every error, such as arbitrary asynchronous errors or event-handler errors, so those need their own handling. I place boundaries around useful recovery areas and log enough context to diagnose failures.

### 58. What is code splitting in React?

Code splitting divides the JavaScript bundle so the browser can load some code only when needed. Dynamic imports and lazy-loading patterns can split routes or large features. It can reduce initial download and parsing work, but I also provide a useful loading state and avoid creating too many tiny chunks.

### 59. What is the difference between client-side rendering and server-side rendering?

With client-side rendering, the browser downloads JavaScript and builds much of the UI there. Server-side rendering sends HTML produced on the server for the initial request, after which client JavaScript can hydrate it. SSR can improve initial content delivery and some SEO scenarios, but adds server complexity and requires care around browser-only APIs and hydration consistency.

---

## 5. React with TypeScript

### 60. How do you type React component props?

I define a `type` or `interface` describing the props and use it in the component parameter. I make optional properties optional only when the component can genuinely work without them, and I model finite choices as union types. This makes component contracts clearer and catches mistakes during development.

```tsx
type DeviceStatus = "online" | "offline";

type DeviceCardProps = {
  name: string;
  status: DeviceStatus;
  onSelect: (deviceName: string) => void;
};

function DeviceCard({ name, status, onSelect }: DeviceCardProps) {
  return (
    <button onClick={() => onSelect(name)}>
      {name}: {status}
    </button>
  );
}
```

### 61. How do you type state that starts empty?

I provide a type argument when TypeScript cannot infer the intended state type from the initial value. For example, `useState<Device[]>([])` tells TypeScript this is a list of devices, not just an arbitrary empty array. For data that may be absent, I model that explicitly, such as `Device | null`.

### 62. How do you type form events?

I use React’s event types, such as `ChangeEvent<HTMLInputElement>` for an input change or `FormEvent<HTMLFormElement>` for form submission. I can also let TypeScript infer the type from an inline handler. The important part is that the event target is represented accurately rather than using `any`.

### 63. Should the frontend trust a TypeScript type for an API response?

No. TypeScript types are removed at runtime, so they cannot validate an actual HTTP payload. I define the expected response type for compile-time help and validate untrusted data at runtime when correctness or security requires it, using explicit checks or a schema validation library.

---

## 6. Calling backend APIs from the frontend

### 64. How do you structure API calls in a React application?

I keep HTTP details in an API/service layer and let components or a data-fetching hook call that layer. The service handles the base URL, headers, response parsing, and consistent errors; the UI handles loading, success, empty, and error presentation. This separation makes the UI easier to test and lets the backend contract change in one place.

### 65. How do you handle loading, success, empty, and error states?

I model the request lifecycle explicitly so the UI has a clear state for each outcome. A successful request with zero records is different from a failed request; loading should not accidentally show an empty state. I also provide retry or recovery where appropriate and announce important status changes accessibly.

### 66. How do you handle errors from `fetch`?

I catch network or parsing failures and also check `response.ok`, because HTTP statuses such as 404 do not ordinarily cause `fetch` to reject. I convert the response into a predictable application error and show a safe, useful message to the user while logging diagnostic details without exposing sensitive data. I avoid swallowing errors silently.

### 67. How do you submit a form safely to a backend?

I validate required fields for user feedback, submit the data using the intended HTTP method, show a pending state to prevent accidental duplicate clicks, and handle success and failure. The server remains authoritative: it must validate, authorize, and safely process the request. For retryable mutations, I consider idempotency at the backend rather than relying only on the UI button state.

### 68. What is CORS?

CORS is a browser-enforced mechanism in which a server indicates which origins may read a cross-origin response. The browser may send a preflight request for certain methods or headers; the server must respond with the required policy. CORS is not authentication and does not replace backend authorization. Setting `mode: "no-cors"` is not a general fix because it produces an opaque response that JavaScript cannot read.

### 69. How do authentication and authorization differ in a frontend app?

Authentication establishes who the user is; authorization determines whether that user may perform a specific action or access a resource. The frontend can hide or disable controls for user experience, but the backend must enforce authorization because client code can be modified. I handle expired sessions and unauthorized responses consistently.

### 70. Where should authentication tokens be stored in a browser?

There is no one storage choice that removes all risks. JavaScript-readable storage such as local storage is exposed if an XSS vulnerability can run script; cookies can reduce JavaScript access with `HttpOnly` but require CSRF-aware configuration and server behavior. I follow the application’s threat model and established backend design, using `Secure`, `HttpOnly`, and suitable `SameSite` settings for cookies where appropriate, and never place long-lived secrets in source code.

### 71. How do you handle pagination?

I keep the current page or cursor and page size in state or the URL, request only the needed records, and provide clear navigation or infinite-scroll behavior. Cursor pagination is often more stable for changing large datasets, while offset pagination can be simpler for small or page-number-based results. I follow the backend contract and avoid downloading an unbounded dataset to the browser.

### 72. When do you cancel an API request?

I cancel or ignore a request when the view that initiated it is gone, a newer query supersedes it, or a user action makes the result irrelevant. `AbortController` works with `fetch`; other clients may provide their own cancellation mechanism. Cancellation should not be presented as a server-side rollback—the server may already have received the request.

### 73. How do you handle optimistic UI updates?

An optimistic update changes the UI before the server confirms, making an interaction feel faster. I use it when the action is likely to succeed and I can roll back or reconcile if it fails. For high-impact actions such as payment or destructive changes, I’m more cautious and may wait for server confirmation.

### 74. How do you manage API base URLs and environment configuration?

I use the build or framework’s environment configuration for public, non-secret values such as an API base URL. Anything bundled into browser JavaScript should be treated as visible to users, so frontend environment variables must not contain secrets. I keep environments consistent and validate configuration at startup or build time where possible.

---

## 7. Redux and state management

### 75. What problem does Redux solve?

Redux provides a predictable, centralized way to manage shared client state with explicit state transitions. It can help when many parts of an application need the same state or when update flows are complex and need debugging. It is not required for every React app; local state and context are often enough for smaller, localized state.

### 76. What is the Redux data flow?

A component dispatches an action describing an event. A reducer calculates the next state from the previous state and action, and subscribed components read the updated state through selectors. The one-way flow makes state changes easier to inspect and test.

### 77. What is Redux Toolkit?

Redux Toolkit is the recommended toolset for writing Redux logic with less boilerplate. It provides APIs such as `configureStore` and `createSlice`, sensible defaults, and immutable update handling through Immer. I use it instead of writing repetitive Redux setup manually.

### 78. What is a slice?

A slice groups a feature’s initial state, reducer logic, and generated action creators. For example, a `devices` slice might manage selected device or a locally maintained filter. I keep slices organized around domain or feature boundaries rather than building one giant file for the entire application.

### 79. What is the difference between client state and server state?

Client state is owned by the interface, such as whether a modal is open or which tab is selected. Server state is fetched from and ultimately owned by a backend, with concerns such as caching, refetching, staleness, and mutations. I avoid copying server data into multiple state stores without a reason; a server-state tool or RTK Query can manage much of that lifecycle.

### 80. What is RTK Query?

RTK Query is Redux Toolkit’s data-fetching and caching solution. It can define endpoints, generate query/mutation hooks, manage request status, and cache results according to its configuration. I would use it when the app already uses Redux Toolkit and wants a consistent server-data layer; I would still design cache invalidation and API boundaries carefully.

### 81. What is `createAsyncThunk` used for?

`createAsyncThunk` helps represent an asynchronous operation as pending, fulfilled, or rejected actions that reducers can handle. It is useful for custom async workflows that do not fit a query/cache abstraction. For common server fetching and caching, I compare it with RTK Query rather than automatically using thunks for everything.

### 82. What is a selector?

A selector reads or derives data from the store. It keeps components from depending on the full store shape and can centralize transformations. Memoized selectors can avoid recalculating expensive derived data when their inputs have not changed, but simple selectors do not need memoization.

### 83. How do you decide whether to use local state, Context, or Redux?

I keep state local when one component or a small subtree owns it. I use Context for cross-cutting values that need broad access but have a manageable update pattern. I consider Redux when shared state and transitions are complex enough to benefit from centralized, inspectable updates; server cache needs should also be considered separately.

---

## 8. Testing, accessibility, and quality

### 84. What are unit, integration, and end-to-end tests?

Unit tests check a small unit of logic in isolation. Integration tests verify that multiple parts work together, such as a form component calling an API service. End-to-end tests exercise a real user flow through a running application. I use a balanced set: fast tests for logic, component-level tests for behavior, and a smaller number of critical end-to-end journeys.

### 85. What should you test in a React component?

I test observable behavior: what the user sees, can enter, clicks, and receives after success or failure. For example, I test that validation appears for invalid input and that a successful API response updates the list. I avoid tests that assert internal state or exact component implementation unless there is a strong reason.

### 86. What is React Testing Library’s main testing principle?

Tests should resemble how users interact with the UI. I query by accessible role, label, or visible text where possible, then perform interactions and assert the resulting behavior. This tends to make tests more resilient to refactoring than tests coupled to internal component details.

### 87. How do you test API error states?

I mock the API boundary to return a rejected request or an HTTP error response, render the component, and assert that a useful error message and recovery action appear. I separately test a successful empty response so it is not confused with an error. I also test that loading state ends after either outcome.

### 88. What is accessibility in frontend development?

Accessibility means people with different abilities can perceive, understand, navigate, and interact with the interface. I use semantic HTML, labels, keyboard support, visible focus, sufficient contrast, and appropriate announcements for dynamic changes. I include accessibility in design and testing rather than adding it only at the end.

### 89. How do you make a modal accessible?

A modal should have an accessible name, move focus into the dialog when opened, keep keyboard focus within it while modal, close appropriately (often Escape), and return focus to the opener when closed. Background content should not remain interactable as if the dialog were non-modal. I prefer a tested dialog primitive when the project supports one.

### 90. What is ARIA, and when should you use it?

ARIA adds accessibility semantics when native HTML does not express the needed role, name, state, or relationship. It should not replace correct semantic HTML when a native element already provides the behavior. Incorrect ARIA can make an interface less accessible, so I use it only with a clear need and test it with keyboard and assistive technology where possible.

### 91. How do you ensure a form is accessible?

I associate every input with a visible label, identify required fields and validation errors in text, and connect errors to the relevant input. I make the full flow keyboard accessible and move focus or announce errors appropriately after failed submission. Color alone should not communicate validity.

---

## 9. Performance and frontend security

### 92. How do you investigate a slow React page?

I reproduce the issue and determine whether it is network, JavaScript, rendering, layout, or asset related. I use browser performance tools and React profiling to locate expensive work, then optimize the measured bottleneck—such as reducing bundle size, splitting code, limiting unnecessary renders, or improving data loading. I compare before and after results on a realistic device or network.

### 93. What is lazy loading?

Lazy loading delays loading a resource or feature until it is needed, such as a route component or below-the-fold image. It can reduce initial work but may add latency when the user first opens that feature. I use it where it improves the initial experience and provide sensible loading behavior.

### 94. What is a bundle, and how would you reduce its size?

A JavaScript bundle is the code packaged for the browser. I inspect bundle analysis, remove unused dependencies, use tree-shakeable imports, split large routes or features, and avoid shipping server-only code. I verify the production build because development bundle behavior can differ.

### 95. What is XSS, and how do you reduce the risk in React?

Cross-site scripting occurs when attacker-controlled content is executed as script in a user’s browser. React escapes text interpolation by default, but unsafe HTML insertion, unsafe URL handling, or vulnerable dependencies can reintroduce risk. I avoid injecting raw HTML unless necessary and sanitized, validate untrusted data, and use appropriate content security controls.

### 96. What is CSRF, and how is it different from XSS?

CSRF tricks a browser into sending an authenticated request to a site where the user is already signed in; it often relates to automatically attached cookies. XSS runs attacker-controlled script in the trusted site’s origin and can access or act as the user. Controls differ: CSRF defenses include SameSite cookies and anti-CSRF mechanisms, while XSS defenses include safe rendering, sanitization where needed, and content security policy.

### 97. What is Content Security Policy?

Content Security Policy is a browser-enforced policy delivered by the server that restricts where scripts and other resources may load from and can reduce the impact of some injection attacks. I treat it as defense in depth, not a substitute for safe coding. A policy should be tested because a strict policy can also block legitimate application resources.

### 98. Is frontend validation enough to secure an API?

No. Frontend validation improves feedback and avoids unnecessary requests, but a user can bypass or alter client code. The backend must validate all inputs, authenticate and authorize requests, and enforce business rules. The frontend should handle server validation errors clearly.

---

## 10. Frontend design and full-stack scenarios

### 99. How do you decide component boundaries?

I split components around clear UI responsibilities, reuse, and state ownership rather than making every small markup block a component. A component should have a clear contract and be understandable in context. If a component has too many unrelated responsibilities or props, I consider separating it or moving state closer to where it is used.

### 100. How would you organize a React application?

I organize around features or routes, with components, hooks, API calls, and types placed where their ownership is clear. Shared UI and utilities live in shared areas only when they are genuinely reused. The structure should make a feature easy to find and test, not impose layers that add indirection without benefit.

### 101. How do you handle state in the URL?

I put shareable or navigational state—such as search terms, filters, sort order, or pagination—in the URL when users should be able to refresh, bookmark, or share it. Transient presentation state, such as whether a small tooltip is open, usually stays local. I parse and validate URL parameters because they are external input.

### 102. What is hydration?

Hydration is the process of attaching client-side behavior to HTML that was rendered on the server. The initial client render needs to match the server output; differences can produce hydration warnings or visual changes. I avoid relying on browser-only values during the server render and handle client-specific behavior after mounting where appropriate.

### 103. How would you build a dashboard page backed by an API?

I would identify the data and user actions, define the API contract, and build the page from semantic components with explicit loading, empty, error, and success states. I would keep API calls outside presentational components, validate and type the response, and design pagination or filtering for large data. Then I’d test the main user flows, keyboard access, responsive layout, and failure cases.

### 104. How should a frontend coordinate with a backend team?

I agree on request and response schemas, authentication, error format, pagination, and compatibility expectations early. I use generated or shared types where the toolchain supports them, but still validate runtime data because static types do not validate network responses. I communicate breaking changes and test both success and failure contracts.

### 105. How would you explain a React feature in an interview?

Use this structure:

> “The user needed to **[goal]**. I built **[page/component]** using **[React and TypeScript concepts]**. The frontend calls **[API/service]**, and the UI handles **[loading, validation, success, and failure]**. I tested **[specific user flows]** and would improve **[honest next step]**. My contribution was **[what you personally implemented]**.”

If the feature is a practice project, call it a practice project. Explain what you built and learned without presenting it as production work.

### 106. What do you do when a frontend bug only happens in production?

I capture the browser, route, user action, request IDs, console/network errors, and release version while avoiding sensitive data. I compare production configuration and built assets with local behavior, then reproduce with realistic data or a staging environment. I determine whether the issue is client code, API contract, caching, permissions, or deployment, and verify the fix with a regression check.

### 107. How do you prioritize frontend quality under a deadline?

I first protect correctness and essential user flows, then ensure clear loading/error behavior, basic responsive support, and keyboard usability. I communicate trade-offs and defer low-risk visual polish rather than silently skipping validation or security. I leave a concrete follow-up list and test the most consequential paths before release.

---

## 11. Practical coding prompts

Practise implementing these without copying a tutorial:

1. A typed reusable button with `variant`, `disabled`, and click callback props.
2. A device list rendered from an array with stable keys, status badges, and an empty state.
3. A controlled form with required-field validation, submitting state, success, and server error handling.
4. A debounced search input that cancels or ignores stale API responses.
5. A paginated table whose page and filter are reflected in URL query parameters.
6. A Redux Toolkit slice for a small client-owned UI state.
7. An RTK Query endpoint for fetching and updating one resource, including cache invalidation.
8. A component test that submits the form and asserts what the user sees after success and failure.
9. A responsive card layout using CSS Grid or Flexbox.
10. An accessible modal with keyboard behavior and focus restoration.

For each prompt, explain the requirements, edge cases, and trade-offs before coding. Then describe how you would test it.

---

## 12. Final revision checklist

### Must be able to explain

- [ ] Semantic HTML, labels, buttons versus links, and keyboard access.
- [ ] Box model, specificity, Flexbox versus Grid, responsive layout, and stacking contexts.
- [ ] Closures, event loop, Promises, `fetch`, event bubbling, and immutable updates.
- [ ] React props versus state, rendering, keys, controlled inputs, and lifting state.
- [ ] `useEffect` dependencies and cleanup; when not to use an effect.
- [ ] React + TypeScript props, state, event types, and runtime API validation.
- [ ] API loading/success/empty/error flows, CORS, cancellation, authentication, and pagination.
- [ ] Redux Toolkit, slices, selectors, RTK Query, and local versus server state.
- [ ] Component testing, accessibility, performance measurement, XSS, and CSRF.
- [ ] A frontend feature you built and your exact contribution.

### Your experience framing

- [ ] State your total software engineering experience accurately.
- [ ] State your actual hands-on React duration accurately.
- [ ] Demo a personal project as a personal project, not company production work.
- [ ] Connect backend strengths—API design, validation, security, reliability, and data modeling—to full-stack work.
- [ ] When you do not know something, say what you know and how you would verify it.

## Official references

- [MDN: HTML accessibility and semantics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML)
- [MDN: CSS box model](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Box_model)
- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [React: Learn React](https://react.dev/learn)
- [React: `useEffect`](https://react.dev/reference/react/useEffect)
- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React: Rendering Lists and Keys](https://react.dev/learn/rendering-lists)
- [TypeScript: React](https://www.typescriptlang.org/docs/handbook/react.html)
- [Redux Toolkit: Official documentation](https://redux-toolkit.js.org/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
