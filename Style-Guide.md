# 📄 Git
## ✈️ Commits
Title of commits should be prefixed with one of the following:

| Prefix | Meaning |
| - | - |
| `feat: ` | Added a feature |
| `fix: ` | Fixed something |
| `docs: ` | Documentation changes |
| `style: ` | Change formatting e.g. whitespace, no functionality change |
| `refactor: ` | Code change that doesn't fix bug or add feature |
| `test: ` | Working on tests |
| `perf: ` | Working on performance |
| `chore: ` | Anything else that was just grunt work |

If the commit requires it, add a body that provides a brief explanation. The more important and thought out descriptions should be written in PRs, as this will be the bit read in the most detail.

For example:
> **feat: add flashcards**
> 
> More detail about the commit if necessary

## 🌳 Branches
Branches should be prefixed with one of the following:

| Prefix | Meaning |
| - | - |
| `feature/` | New feature added |
| `bugfix/` | Fixing a bug |
| `hotfix/` | Emergency bug fix |
| `test/` | Experimenting outside an issue or ticket |

Branches should be named with kebab case

An example branch name would be `feature/add-flashcard-page`

## 🛬 Pull Requests
Pull request titles should concisely outline the overall purpose of the changes
The description should use [gitmoji](https://gitmoji.dev/) icons in a list to describe the changes and make it clear where there were fixes, features, dependencies added, etc.

For example:
> **Add flashcard**
>
> This PR adds the ability for users to create flashcards through the UI
>
> - ✨ Users can add flashcards
> - ➕ Added dependency for markdown rendering
> - 🚧 Currently deleting flashcards is not possible
> - 🐛 Fixed bug that caused flashcards to look squished


# ✏️ Naming

# 💻️ TypeScript/Frontend
Arrow functions should only be used when actually anonymous: avoid `const Fn = () => {...}` (needs to be removed from existing components). Prefer using a standard function declaration:
```tsx
interface MyProps {
    key: string
}

// being the default export is conventional and is necessary for NextJS pages
export default function MyComponent({ key }: MyProps) {
    // code...
}
```

## 🏛️ Components
- Use proper HTML elements where applicable, e.g. `<ul>` and `<li>` and `<dialog>`. Try to avoid using `<div>` everywhere. This will help with [SEO](https://en.wikipedia.org/wiki/Search_engine_optimization)
- Component names follow no set convention but should aim to be consistent with similar components / surrounding files, etc.

### 🗺️ File path
The components folder contains components used within route pages. When used within one route solely, they should be present within a folder named after the respective route (e.g. `components/routes/home/calendar.tsx`.
An example `src/` directory tree:
```
.
└── components/
    ├── navbar
    ├── routes/
    │   ├── home/
    │   │   └── Calendar.tsx
    │   ├── files
    │   └── ProtectedRoute.tsx
    └── PageSection.tsx
```

## 🎨 CSS/Tailwind
- When passing a `className`  to a defined component, it should apply only to the outermost element and not contradict any other styles.
- A set `width`, `height`, and `block` should be present on an element containing children passed in through props. For example, you can wrap the children with `<div className="w-full h-full some-other-style">{children}</div>` to avoid unexpected behaviour in the children.
- Properties that need to be customised on a component without being the outermost element or which cannot be done by passing in a modified `children` should be set as specific props (e.g. `colour?: string`).
```tsx
return <div className={className}> // only if necessary, no other styles here, try not to use divs
    {someReactNode}
    <div className="w-full h-full">{children}</div> // block by default
</div>
```

# 🦀 Rust/Backend
## 🚉 Endpoints
Use one file for each path the API responds to, including all associated types and all functions for required [HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods). These should be placed in the `src/routes/` directory.

Use the following HTTP methods:
| Method | Purpose |
| - | - |
| `POST` | Create something |
| `GET` | Read/retrieve something |
| `PATCH` | Update something |
| `DELETE` | Delete something |

These are the [CRUD](https://en.wikipedia.org/wiki/Create%2C_read%2C_update_and_delete) operations.

All API endpoints should be versioned to ensure we can change the syntax in the future without breaking anything. This should be done by adding a version number in the path e.g. `/api/v1/flashcard`

API paths should not specify the action they are going to perform, only the object they are performing it on. The action should be defined via the HTTP method:
- Avoid using a path such as `/api/v1/get_flashcard`. Here the action is `get`, which can be specified in the HTTP method: `#[get("/api/v1/flashcard")]`.
- Contrary to the path, function names should be prefixed with HTTP method (e.g. `fn get_flashcard()`, `fn post_flashcard()`). This is because function names need to be unique.
- Types should be suffixed with `MethodReq/Resp` (e.g. `FlashcardGetReq`).

<br>
It's possible this file will get too big - in that case, it should be moved into a folder named after the path, containing one file per method of request handled.

Shared types can also be placed in `/src/types`.