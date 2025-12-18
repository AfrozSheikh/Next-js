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


## Incremental Static Regeneration (ISR)

- ISR = **Static + Dynamic ka mix**
- Ye **SSG ka extension** hai
- Page **build time pr generate hota hai**
- Lekin baad me **specific time interval ke baad regenerate** ho jata hai

- Pure site ko dubara build karne ki zarurat nahi hoti
- Sirf **updated pages hi regenerate** hote hai

- `revalidate` property ka use hota hai  
  (time in seconds)

- ISR use hota hai jab:
  - Data frequently change hota ho
  - Performance bhi chahiye
  - Fresh data bhi chahiye

## By default all components are server side components
 -  browser ki koi bhi cheeze use karne ke liye client component chahiye and wo banta "use client" se . 

 ## Next.js me Hydration kya hoti hai?

 - Next.js Server-Side Rendering (SSR) use karta hai. Iska matlab:

 - Server pe pehle HTML generate hota hai

 - Browser ko HTML milta hai (page turant dikh jata hai)

 - Phir JavaScript load hoti hai

  - React browser me us HTML ko “hydrate” karta hai
👉 yani HTML ko React components + event handlers se connect karta hai

## Hydration Error kya hota hai?

 - Jab server se aaya hua HTML aur browser me React ka render output match nahi karta, tab error aata hai:

 ## Client side me Async Await nahi hota ye sirf server side me rehta  

 ## Server side me data fetching using fetch hoti hai. And ye fetch() normal js wali fetch() nahi next ki apni khud ki hai

 ## Next JS me loading state handle karne ke Suspense component use karte means wo particular data load hone tk loading dikhate this is called as streaming in Next-js

 ## loading k liye direct loading.js file banane ki with rafc of loading (but in that folder chahiye near page.js)




