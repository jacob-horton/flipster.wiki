# 📄 Git
## ✈️ Commits
Title of commits should be prefixed with one of the following:

| Prefix | Meaning |
| - | - |
| `feat` | Added a feature |
| `fix` | Fixed something |
| `chore` | Any other work e.g. refactoring |

If the commit requires it, add a body that provides a brief explanation. The more important and thought out descriptions should be written in PRs, as this will be the bit read in the most detail.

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
- Arrow functions should only be used when actually anonymous: avoid `const Fn = () => {...}` (needs to be removed from existing components)

## 🏛️ Components
- Use proper HTML elements where applicable, e.g. `<ul>` and `<li>` and `<dialog>`.
- Components names follow no set convention but should aim to be consistent with similar components / surrounding files, etc.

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
- A set `width`, `height`, and `display: block` should be present on an element containing children passed in through props - this means children can be laid out by replacing the children passed with a <div className="w-full h-full some-other-style"> without resulting in unexpected behaviour, say from using a flexbox or lack of.
- Properties that need to be customised on a component without being the outermost element or which cannot be done by passing in a modified `children` should be set as specific props (e.g. `colour?: string`). 
```tsx
return <div className={className}> // only if necessary, no other styles here, try not to use divs
    {someReactNode}
    <div className="w-full h-full">{children}</div> // block by default
</div>
```

# 🦀 Rust/Backend
## 🚉 Endpoints
Use one file for each path the api responds to, including all associated types and any required HTTP method functions. These should be placed in the `src/routes/` directory. 
A path used to send requests to should not include reference to the method (e.g. ~``/api/get_flashcard``~) instead leaving this to the api functions.
- Types should be suffixed with MethodReq/Resp (e.g. `FlashcardGetReq`).
- Functions should be prefixed with method (e.g. get_flashcard).
<br/>
It's possible this file will get too big - in that case, it should be moved into a folder named after the path, containing one file per method of request handled.
Shared types can also be placed in `src/types`.

Documentation should try and refer to CRUD types instead of specific HTTP methods when describing functionality.
