# Front end

* React v18
* Typescript v5
* Next.js v14.2.5

## [Next.js](https://nextjs.org/)

`/p1-frontend`
* The top-level front end directory

`/p1-frontend/app/layout.tsx`
* The top-level front end component

`layout.tsx`
* Special Next.js files that house UIs to be shared between multiple pages
* Supports partial rendering, meaning that only the route segments that changed on navigation would re-render on the client while any shared segments are preserved. _In other words, improved performance by only re-rendering what has changed._

`page.tsx`
* Special Next.js files that export a React component
* Required for a given route to be accessible. _In other words, only the content inside a page.tsx is publicly accessible._

`/public`
* The directory that houses static assets to be served, such as images.

`<Image> Component`
* An extension of the HTML <img> tag
* Enables [automatic image optimization](https://nextjs.org/learn/dashboard-app/optimizing-fonts-images#the-image-component)

**How do I set up nested routes?**
> Next.js uses file-system routing where folders are used to create nested routes. Each folder represents a route segment that maps to a URL segment.

![image](https://github.com/user-attachments/assets/30887b7c-4a42-4c61-b42d-90c245ce38eb)

> For example, `/app/page.tsx` would be the home page associated with the route `/`.

![image](https://github.com/user-attachments/assets/36337258-4edf-4bcb-9f76-1049b8faedfb)

## [Tailwind](https://tailwindcss.com/)
_"...a CSS framework that speeds up the development process by allowing you to quickly write [utility classes](https://tailwindcss.com/docs/utility-first) directly in your TSX markup." -Tailwind docs_