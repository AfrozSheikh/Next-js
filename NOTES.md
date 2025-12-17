# File-Based Routing Notes (Next.js)

## Folder Naming Conventions

- `[folder name]` = for dynamic routing – also called as **slug**
- `(folder name)` = **route groups**
- `_folder name` = **private folders for components**  
  (if you want components in app folder instead components app folder ke bahar rakhna)

## Routing Basics

- File based Routing hai  
- `page.js` is main file  
- Also for every folder `layout.js` rehta jisme hum layout decide kar skte

## Babel & Webpack

- **Babel** is a compiler which converts modern JavaScript into old JavaScript that is used in React.

- **Webpack** is a bundler  
  Webpack is a powerful static module bundler that takes all your project's various files (JavaScript, JSX, CSS, images, etc.), processes them, and combines them into optimized static assets (typically a single or a few bundled files) that a browser can efficiently load and run.

## Static Site Generation (SSG)

- Static site generation – **SSR ka part he**
- Jo **build time pr hota hai**
- Dynamically generated pages ko **build time pr create or render karna**
