# front end

* React v18
* Typescript v5
* Next.js v14.2.5

## Next.js

_"...create high-quality web applications with the power of React components." -[Next.js](https://nextjs.org/)_

`/p1-frontend`
* top-level front end directory

`/p1-frontend/app/layout.tsx`
* top-level front end component

`layout.tsx`
* houses UIs to be shared between multiple pages

`page.tsx`
* a special Next.js file that exports a React component
* required for a given route to be accessible
* in other words, only the content inside page.tsx is publicly accessible

**how routes work with Next.js**
> Next.js uses file-system routing where folders are used to create nested routes. Each folder represents a route segment that maps to a URL segment.

![image](https://github.com/user-attachments/assets/30887b7c-4a42-4c61-b42d-90c245ce38eb)

> For example, `/app/page.tsx` would be the home page associated with the route `/`.

![image](https://github.com/user-attachments/assets/36337258-4edf-4bcb-9f76-1049b8faedfb)

## Tailwind
_"...a CSS framework that speeds up the development process by allowing you to quickly write [utility classes](https://tailwindcss.com/docs/utility-first) directly in your TSX markup." -[Tailwind](https://tailwindcss.com/)_