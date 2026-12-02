---
name: code-conventions
description: Apply Jackson's modular TypeScript and React conventions.
---

# Code Conventions

Apply these conventions when designing, writing, reviewing, or refactoring application code. They set default architecture and style preferences; follow explicit project-local conventions when they conflict.

## When to Use

- Writing, editing, reviewing, or refactoring TypeScript or React code.
- Choosing module boundaries, file placement, component structure, or styling.
- Creating a project that does not supply more specific local conventions.

Do not use this to override an established repository's documented conventions without the user's direction.

## Procedure

1. Inspect local guidance before changing code.
   - Use `search_files` and `read_file` for `AGENTS.md`, `README.md`, contribution guides, formatter configuration, and nearby examples.
   - Completion: identify conflicts with these defaults before implementation.

2. Design the smallest useful boundary.
   - Keep state and dependencies explicit. Inject dependencies through constructors or function parameters; do not introduce global variables, module singletons, or ambient context for application state.
   - In React, context provided at the app root is how dependencies get injected (API client, query client, theme), so that's allowed. Don't use context as a dumping ground for application state that could be local or passed as props.
   - Give a module only its own domain vocabulary. Translate between domains at the calling boundary.
   - Prefer the simpler solution; add abstraction only when it makes a current change safer or clearer.
   - Apply SOLID pragmatically, not as ceremony.
   - Completion: a module can be understood, tested, and replaced without knowing unrelated domains.

3. Place code by domain.
   - Use screaming architecture: directories name the business/domain concern, not technical categories such as `components`, `hooks`, `utils`, `services`, or `models`. The one exception is a single top-level `components/` folder for general, app-wide components that have no domain of their own.
   - Domain folders contain the logic, types, and helpers for that domain together. Folders name what; files name their role.
   - Do not repeat the folder's domain in a child file name. Within `precon/`, use `tabs.tsx`, not `precon-tabs.tsx`.
   - Nest only for real containment. Use plural folders for collections and singular folders for a member.
   - Name actions by intent (`create`, `edit`, `list`), never widget or mechanism.
   - Completion: a reader can locate a concern from its domain and URL without searching multiple technical-layer folders.

4. Structure code into visual paragraphs.
   - Group declarations serving one purpose.
   - Separate declarations from their subsequent logic with a blank line.
   - Put a blank line before every `return`.
   - Put a blank line after multi-line statements and after completed control-flow blocks when the next code begins a new concern.
   - Isolate standalone I/O and mutation with blank lines unless it is part of one tight sequence.
   - Group semantically, not mechanically.
   - Completion: skimming blank lines reveals each function's sequence of concerns.

5. Write self-documenting code instead of comments.
   - Do not write comments. Explain intent through precise names, small functions, and clear structure instead.
   - When code seems to need a comment, rename, extract a well-named function or variable, or simplify until it no longer does.
   - The only exception is JSDoc on declarations, such as exported functions, types, and their parameters, and only when it says something the signature doesn't. Keep it brief.
   - Never leave commented-out code, section-divider comments, or comments that narrate what the next line does.
   - Completion: changed code contains no comments other than concise JSDoc.

6. Apply React and CSS conventions where relevant.
   - Use named function exports and function declarations, never default exports or component arrow functions.
   - Do not destructure props in the function signature; declare the props type inline at the parameter site.
   - Prefer stylesheet rules over CSS-in-JS. When JavaScript must influence CSS, set CSS variables and consume them in CSS.
   - Express conditional styling through `data-*` attributes rather than conditionally joined class names.
   - Pair `foo.tsx` only with `foo.module.css`. Do not share a CSS module across components.
   - If a component has a CSS module, keep the pair in a cosmetic role-named folder: `list/list.tsx` and `list/list.module.css`. A component with no stylesheet stays directly in its domain folder.
   - Completion: component structure and styling are local, named, and easy to move.

7. Use design tokens before literal themed values.
   - For spacing, typography, radius, colors, shadows, z-index, and breakpoints, use the design system's exact token or the nearest sensible token.
   - Use semantic color roles, never raw hue primitives.
   - A literal is permitted only when the system cannot model a genuine structural requirement, such as `0`, `auto`, percentages, an intrinsic asset size, a one-pixel hairline, or fixed chrome dimension. Prefer extending the system when the same missing value recurs.
   - Completion: hardcoded themed values are absent or explicitly justified in review.

## Example

```typescript
async function processOrder(request: Request) {
    const url = new URL(request.url);
    const orderId = url.searchParams.get("order_id");
    const userId = url.searchParams.get("user_id");

    if (orderId === null || userId === null) {
        return new Response("Missing required params.", { status: 400 });
    }

    const format = url.searchParams.get("format") ?? "json";

    const [order] = await db.query<[Order | undefined]>(`
        select * from order where id = $orderId and user = $userId
    `, { orderId, userId });

    if (order === undefined) {
        return new Response("Not found.", { status: 404 });
    }

    const total = calculateTotal(order.items);
    const tax = calculateTax(total, order.region);

    await db.query(`
        update order set calculated_total = $total where id = $orderId
    `, { total, orderId });

    logger.info("Order processed", { orderId, total });

    return formatResponse(order, { format, total, tax });
}
```

## Pitfalls

- Do not create generic top-level `features/` or `pages/` folders when a route tree already organizes the application; routes are the source of truth for page location.
- A component-and-stylesheet folder is a cosmetic bundle, not a domain layer. The repeated role name inside it is intentional.
- Do not treat every literal as forbidden. Structural one-offs are allowed; visual-system values are the values that must be tokenized.
- Do not make a module “generic” by hiding its real dependencies. Reusable code has explicit inputs and a coherent, domain-neutral API.
- Do not annotate code by habit. A comment that restates the code, or makes up for an unclear name, is noise. Fix the code instead.

## Verification

Before finishing a change:

- Confirm dependencies and state are explicit.
- Confirm each changed file belongs to a named domain and does not duplicate its path context.
- Read changed functions for semantic blank-line grouping and a blank line before each return.
- Search changed code for comments and remove any that aren't concise JSDoc.
- Confirm React exports, component declarations, props, CSS-module placement, and conditional styling follow the conventions above.
- Search changed styles for themed literals and replace unjustified ones with design tokens.
