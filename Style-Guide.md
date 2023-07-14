# 📄 Git
## Commits
Title of commits should be prefixed with one of the following:

| Prefix | Meaning |
| - | - |
| `feat` | Added a feature |
| `fix` | Fixed something |
| `chore` | Any other work e.g. refactoring |

If the commit requires it, add a body that provides a brief explanation. The more important and thought out descriptions should be written in PRs, as this will be the bit read in the most detail.

## Pull Requests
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
- Functions, not arrow functions unless throwaway

## 🏛️ Components
- Use proper HTML elements where applicable e.g. `<ul>` and `<li>` and `<dialog>`

components/
- navbar/
- route/
  - protectedroute.tsx
  - home/
  - files/
  - ...


## 🎨 CSS/Tailwind

# 🦀 Rust/Backend
- 1 file per endpoint (all types needed, endpoint functions e.g. GET/POST)
- Any shared types go in separate folder?
- `_GetReq`, `_GetResp`, `_PostReq`, `_PostResp`, ...
- If files get too big, we will split into folder with one file per endpoint
- Functions named `get_<endpoint>`, `post_<endpoint>`, ...
- Use HTTP functions - instead of `route/get_item`, `route/set_item`, use `GET`, `POST`, `PATCH`, `DELETE`
- All routes in `routes/`
