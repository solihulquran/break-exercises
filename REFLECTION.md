IOTBTECH 2026 — Eid Break Assignment
Part 1: Reflection Journal

Class 01 — The 2026 Web Ecosystem
Q1. How a browser turns HTML into what you see on screen
When you open a webpage, the browser first reads the HTML and creates a DOM Tree, which is like a map showing how all the elements on the page are connected. This DOM Tree helps the browser understand the structure of the webpage, including headings, paragraphs, images, and buttons. You can think of it as a family tree of HTML tags that allows the browser to know where every element belongs on the page. After building the DOM and CSSOM, the browser combines them to create a Render Tree, which contains only the elements that will actually be displayed on the screen. It then performs Layout, where it calculates the size and exact position of each visible element, before moving to Paint, where the browser draws the pixels that make up the webpage. Understanding this process helps developers build faster and more efficient websites, as poor code or frequent layout changes can slow down rendering and affect the user experience.

Q2. HTTP/3 uses QUIC instead of TCP — what problem does QUIC solve?
Traditional TCP connections can get delayed when a single packet is lost because the remaining data has to wait until the missing packet is received, a problem known as head-of-line blocking. QUIC solves this issue by allowing other data to continue flowing even when some packets are lost, while also reducing the number of connection handshakes required before data can be sent. This results in faster page loading times, especially on unstable or mobile networks, which is why many major websites such as Google and YouTube already use HTTP/3.

Q3. A website that does not use semantic HTML properly
One good example people often mention is older versions of the JAMB result checking portal. When you inspect the structure, you'll notice that most of the layout is built using generic <div> elements instead of proper semantic tags like <header>, <nav>, or <main>. Another clue is that the headings are not well organized, so the page structure doesn't clearly show what is a main title, section, or subsection. This makes it harder for screen readers and also reduces how well search engines understand the page content.

Q4. How semantic HTML helps a chef's blog rank better
Semantic HTML helps a chef's blog rank better because it clearly shows search engines how the content is structured, not just what words are on the page. Tags like <article> tell Google that a full recipe or blog post is a complete, meaningful piece of content, while <header> highlights the title and introduction. The <main> tag shows where the most important content lives, and <aside> separates extras like cooking tips or ads so they don't get mixed with the core recipe. This clear structure makes it easier for search engines to understand the page, which can improve rankings, featured snippets, and overall traffic.

Q5. Edge computing benefits for a real-time multiplayer game
Edge computing is crucial in real-time multiplayer games because it brings processing closer to the player, which significantly reduces latency. In fast-paced games, even a 200ms delay can make the difference between winning and losing, so every millisecond matters. By handling game logic on nearby edge servers instead of a distant central server, the game responds much faster to player actions. It also helps balance the load across multiple servers, ensuring players in places like Lagos or Ilorin can enjoy the same smooth experience as someone in London.

Q6. Response to "I just use divs everywhere, it works fine"
I disagree with that statement, even though using only <div> elements might still make the page look correct visually. The problem is that it ignores the real structure and meaning of the content, which leads to issues beyond just appearance. For accessibility, screen readers rely on semantic tags to help users navigate the page, so a site built entirely with <div>s can become confusing or even unusable for visually impaired users. From an SEO perspective, search engines also struggle to understand what is a heading, main content, or navigation, which can negatively affect rankings. It also creates maintainability problems, because coming back to a messy "div soup" after a few months makes the code harder to read and update. Finally, it slows down teamwork since other developers cannot quickly understand the intended structure of the page. Semantic HTML costs nothing extra, but it adds clarity, accessibility, and long-term value.

Class 02 — Typography & Information Hierarchy
Q7. Difference between <em> and <i>
The <em> tag is used for emphasis and it actually changes the meaning or stress of a sentence, so screen readers will pronounce that word with emphasis. You would use it when a specific word is important to the meaning, like in the sentence "I never said she stole it," where stressing "she" changes the interpretation. On the other hand, <i> is only for italic styling and carries no special meaning for accessibility or search engines. It is best used for things like foreign words, technical terms, or transliterated Arabic words like tajweed, where you just want the visual style without adding emphasis.

Q8. Three HTML elements with special screen reader behaviour
Elements like <button>, <a>, and <img> have special behavior in screen readers because they carry built-in meaning beyond just visual appearance. A <button> is announced as a button, so users immediately know it is interactive and can be pressed or activated. An <a> tag is recognized as a link, and screen readers can even provide a list of all links on a page to help users navigate quickly. An <img> element with a proper alt attribute is read aloud using that description, allowing visually impaired users to understand what the image represents instead of skipping it entirely.

Q9. When to use aria-label vs fixing your HTML
You should use aria-label when an element has no visible text to describe its purpose, such as an icon-only search button. For example, <button aria-label="Search">🔍</button> allows screen readers to announce the button correctly even though only an icon is visible. However, if a button already contains text or a form input already has a proper <label> element, adding aria-label is usually unnecessary and you should rely on correct HTML instead. As a rule of thumb, aria-label should supplement semantic HTML, not be used to fix poor markup such as turning a <div> into something that should have been a <button> in the first place.

Q10. Testing a website's accessibility
I tested a website such as the WAEC portal using keyboard navigation. I was able to move through some parts of the site using the Tab key, but navigation was not always smooth. Some form fields had visible labels, which helps users understand what information is required. However, certain buttons and links did not display clear focus indicators, making it difficult for keyboard-only users to know their current position on the page. Improving focus states and ensuring all form controls have proper labels would make the site more accessible.

Q11. API documentation information hierarchy
A well-structured API documentation should follow a clear heading hierarchy. The <h1> heading contains the API name. Main sections such as Authentication, Endpoints, and Error Codes should use <h2> headings. Individual endpoints should be placed under <h3> headings, while parameters, request examples, and response examples should use <h4> headings. This structure improves readability and navigation for developers.

Class 03 — Modern Assets & Linking
Q12. Optimizing a 5MB PNG hero image
To optimize a 5MB PNG hero image, I would first convert it to WebP format because WebP provides better compression while maintaining quality. I would resize the image to match its actual display dimensions instead of serving an unnecessarily large file. Next, I would compress the image further using image optimization tools. Finally, I would deliver it through a CDN and use lazy loading where appropriate to improve page performance.

Q13. Explaining srcset and when it helps mobile users
The srcset attribute allows a browser to choose from multiple image sizes depending on the user's screen size and resolution. Mobile devices can receive smaller image files while desktop users receive larger, higher-quality versions. This reduces unnecessary data usage and speeds up page loading on mobile networks. As a result, users enjoy a faster and more efficient browsing experience.

Q14. Why rel="noopener" is important with target="_blank"
When a link uses target="_blank", it opens a new browser tab. Without rel="noopener", the new page can access the original page through window.opener, which may create security risks. A malicious page could potentially manipulate or redirect the original page. Using rel="noopener" prevents this access and improves security.

Q15. Optimization strategy for 50 product images
For a website containing 50 product images, I would use WebP format to reduce file sizes while maintaining quality. All images should be compressed before upload and served through a CDN for faster delivery worldwide. Responsive images using srcset would ensure each device receives the most appropriate image size. I would also implement lazy loading so images load only when users scroll near them, reducing initial page load time.

Class 04 — Modern Forms & User Experience
Q16. Client-side vs server-side form validation
Client-side validation occurs in the browser and provides immediate feedback to users when they enter invalid data. This improves user experience because errors are detected quickly. However, client-side validation can be bypassed, so it should never be trusted alone. Server-side validation happens on the server after form submission and provides the real security check. A secure application should always use both approaches together.

Q17. The autocomplete attribute and five values
The autocomplete attribute helps browsers automatically fill form fields with previously saved information. Common values include name, email, tel, current-password, and street-address. Using these values improves user convenience and speeds up form completion. It also reduces typing errors and improves overall usability.

Q18. Multi-step form: user loses internet on step 4
If a user loses internet connectivity during step four of a multi-step form, the application should save progress after each completed step using localStorage. A visible progress indicator should show users how much of the form has been completed. When the connection returns, the saved data can be restored automatically. This prevents frustration and ensures that users do not lose information they have already entered.

Q19. Native <select> vs custom dropdown
Native select elements are generally the better choice because they are accessible, work well on mobile devices, and require minimal development effort. Screen readers and keyboards support them automatically. Custom dropdowns offer greater design flexibility but require significant additional work to achieve proper accessibility. Therefore, native selects should be used unless there is a strong design requirement for a custom solution.

Q20. Password input with strength meter, checklist, and show/hide toggle
A password field should include a strength meter that updates dynamically as the user types. A checklist can display requirements such as a minimum of eight characters, at least one uppercase letter, one number, and one special symbol. Each requirement should be marked as completed when satisfied. A show/hide password button can toggle the input type between "password" and "text" so users can verify their entry while maintaining security.

Class 05 — The CSS Engine: Box Model & Specificity
Q21. The box model and margin collapse
The CSS box model consists of four layers: content, padding, border, and margin. The content area contains the actual text or elements, while padding adds space inside the border. The border surrounds the padding and content, and the margin creates space outside the border. When two vertical margins touch each other, they do not add together; instead, the browser uses the larger value. For example, margins of 20px and 30px collapse into a single 30px margin.

Q22. CSS specificity calculation
CSS specificity determines which style rule takes priority when multiple rules target the same element. Inline styles have the highest specificity value of 1000, IDs have 100, classes have 10, and element selectors have 1. The browser calculates the total specificity score and applies the rule with the highest value. Understanding specificity helps developers avoid unnecessary overrides and debugging issues.

Q23. What is the cascade in CSS?
The cascade is the process CSS uses to decide which style rule should be applied when multiple rules affect the same element. It considers specificity, source order, and importance. If two selectors have the same specificity, the one written later in the stylesheet wins. Understanding the cascade helps developers write cleaner and more predictable CSS.

Q24. Element becomes wider after adding padding — why?
By default, browsers use box-sizing: content-box. This means the width property only applies to the content area, while padding is added on top of that width. As a result, the total element becomes wider than expected. To prevent this, developers often use box-sizing: border-box, which includes padding and borders within the declared width.

Q25. flex-grow, flex-shrink, and flex-basis
flex-basis represents the initial size of a flex item before extra space is distributed. flex-grow determines how much of the available extra space an item can take up. flex-shrink controls how much an item can reduce in size when there is not enough space. A useful analogy is sharing food at a table: flex-basis is your normal portion, flex-grow is how much extra you take when there is plenty, and flex-shrink is how much you give up when food is limited.

Class 06 — Flexbox Mastery
Q26. When does align-items: stretch not work?
The align-items: stretch property only stretches flex items whose height is set to auto. If a flex item already has a fixed height defined, there is nothing for the browser to stretch. As a result, the item keeps its specified height. Developers should check for fixed height values when stretch appears not to work.

Q27. Navigation bar: logo left, items centered, button right
A navigation bar with a logo on the left, menu items centered, and a button on the right can be created using Flexbox. The main container should use display: flex and justify-content: space-between. The navigation links can be placed inside their own flex container and centered. This approach creates a clean and responsive layout.

Q28. Instagram header with Flexbox and responsive hamburger menu
The header can be built using a Flexbox container with justify-content: space-between to separate the logo and navigation icons. The icons themselves can be arranged using another flex container. On smaller screens, a media query can hide some navigation items and display a hamburger menu instead. This ensures the interface remains usable across different devices.

Class 07 — CSS Grid & Layout Complexity
Q29. Grid vs Flexbox — three scenarios for Grid
CSS Grid is best when both rows and columns need to be controlled. A magazine-style layout with multiple content sections is a good example. Another example is a dashboard containing a sidebar, main content area, and additional panels. A photo gallery with evenly arranged image cells also benefits from Grid because it provides precise two-dimensional control.

Q30. grid-template-areas vs grid-template-columns
grid-template-areas is useful when a layout contains named sections such as header, sidebar, content, and footer. It makes the code easier to read because the structure is visible directly in the CSS. grid-template-columns is more suitable when defining simple column widths without assigning named regions. Developers choose between them based on the complexity of the layout.

Q31. Magazine layout in CSS Grid
A magazine layout can be created using CSS Grid by allowing the hero article to span the entire width using grid-column: 1 / -1. Two secondary articles can sit side by side below it. Another wider article may span multiple columns, while three smaller articles can be arranged in a row beneath. Using fractional (fr) units allows the layout to remain flexible across different screen sizes.

Q32. Responsive dashboard without media queries
A responsive dashboard can be created using grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)). This allows columns to automatically expand, shrink, or wrap depending on the available screen width. As the screen becomes smaller, columns naturally stack without requiring media queries. This approach simplifies responsive design significantly.

Class 08 — Tailwind CSS Fundamentals
Q33. Utility-first philosophy in Tailwind CSS
Tailwind CSS follows a utility-first approach where developers apply small, single-purpose classes directly in HTML. Instead of creating custom CSS classes such as .card or .button, utility classes control spacing, colors, sizing, and layout. This speeds up development and reduces the amount of custom CSS required. It also promotes consistency throughout a project.

Q34. JIT compiler in Tailwind CSS
The Just-In-Time (JIT) compiler generates only the CSS classes that are actually used in the project. During development, it scans HTML and other template files to identify required utilities. As a result, the final production CSS file remains very small. This improves performance and reduces unnecessary CSS bloat.

Q35. Teammate says Tailwind makes HTML ugly
Although Tailwind can initially make HTML look crowded with many utility classes, it becomes easier to read with experience. The approach provides consistency because spacing, colors, and sizing follow predefined rules. Developers also spend less time switching between HTML and CSS files. Additionally, Tailwind often produces smaller and more optimized stylesheets, leading to better performance and maintainability.

Q36. Card component in three states
A card should start with a subtle shadow like shadow-sm to keep the UI clean and light. On hover, it becomes more interactive by increasing to shadow-lg and slightly moving upward using a transform like hover:-translate-y-1, giving a floating effect. A featured card should stand out more than others by increasing its size and adding a visible colored border (for example border-2 border-blue-500) to highlight its importance in the layout.

Class 09 — Advanced Tailwind & Responsive Design
Q37. Tailwind breakpoints and custom 1200px
Tailwind's default responsive breakpoints are sm at 640px, md at 768px, lg at 1024px, and xl at 1280px. These control how layouts adapt across different screen sizes. If a project needs a custom breakpoint like 1200px, it can be added inside tailwind.config.js under theme.extend.screens, allowing developers to define responsive behavior that fits their exact design requirements.

Q38. Arbitrary values like w-[123px]
Arbitrary values in Tailwind, such as w-[123px], are used when a specific size is needed that does not exist in the default spacing or sizing scale. This allows quick flexibility without leaving Tailwind. However, if the same custom value is used repeatedly across the project, it is better to add it to the Tailwind configuration so the design remains consistent and easier to maintain.

Q39. Dark mode in Tailwind
Dark mode is enabled by setting darkMode: 'class' in the Tailwind configuration. Instead of relying on system preference alone, a dark class is added to the <html> element to toggle dark mode manually. Brand colors are often defined using CSS variables so they can easily switch between light and dark themes. This approach keeps styling clean, scalable, and easy to manage across the entire project.

Class 10 — Memory & Variables
Q40. let vs const vs var
var is function-scoped, hoisted, and can be redeclared and reassigned, which can lead to unexpected behavior in modern code. let is block-scoped and can be reassigned but not redeclared within the same scope, making it safer than var. const is also block-scoped but cannot be reassigned after declaration, although objects or arrays declared with const can still have their internal values modified.

Q41. Temporal Dead Zone (TDZ)
The Temporal Dead Zone is the period where a let or const variable exists in a block but cannot be accessed yet because it hasn't been initialized. If you try to use it before the declaration line, JavaScript throws a ReferenceError. It basically exists to stop you from using variables before they are properly set up, making code safer and more predictable.

Q42. Memory heap vs stack
In JavaScript, the stack is where simple data types like strings, numbers, and booleans are stored because they are small and easy to manage. The heap is where complex data like objects and arrays live because they can grow in size. The stack just keeps a reference (pointer) to where the real data is stored in the heap, so it knows where to find it.

Q43. Calculator variables: const or let?
In a calculator app, the display value is usually a let because it changes constantly as the user types. The operator is also a let since it changes depending on the operation (+, −, ×, ÷). The previous operand is updated during calculations to store the last number entered so the calculator can perform continuous operations smoothly.

Class 11 — Control Flow & Comparison
Q44. == vs ===
=== checks both value and type, meaning nothing is converted before comparison. == only checks value after JavaScript tries to convert types automatically. That's why 0 == false is true, but 0 === false is false. In real projects, === is preferred because it avoids confusing and unexpected behavior.

Q45. Optional chaining (?.)
Optional chaining lets you safely access deeply nested properties like user?.address?.city without crashing your code if something is missing. Instead of throwing an error, it returns undefined. It's very useful, but if overused, it can hide problems where data is actually missing and should have been handled properly.

Q46. Nullish coalescing (??)
The ?? operator returns the right-hand value only when the left side is null or undefined. Unlike ||, it does not treat 0, false, or empty strings as "missing". For example, count ?? 0 will keep 0 as a valid value instead of replacing it.

Q47. Validation (name, age, email, preferences)
For validation, typeof is used to check if the name is a string. Age is checked using a range (for example, it should be between 0 and 120). Email is validated using a regular expression pattern. For preferences, optional chaining is useful to safely access nested values without breaking the code if something is missing.

Q48. Grade calculator
A grade calculator usually works by first finding the average of scores, sometimes weighted. Then an if/else or ternary operator is used to decide the grade. For example, 90 and above is distinction, 70–89 is credit, 50–69 is pass, and below that is fail. The logic is simple but depends on clear conditions.

Class 12 — Functions & Functional Programming
Q49. Function declaration vs expression hoisting
Function declarations are fully hoisted, meaning you can call them before they appear in the code. Function expressions are not fully hoisted, so if you try to call them before they are defined, you'll get an error. This makes function declarations more flexible but function expressions more controlled.

Q50. Pure function
A pure function always gives the same output for the same input and does not affect anything outside itself. It has no side effects. For example, a function that adds two numbers is pure. But if a function uses Math.random() or changes a global variable, it becomes impure because its behavior is not predictable.

Q51. Callbacks and higher-order functions
A higher-order function is a function that takes another function as an argument or returns one. A callback is the function passed into it. They are very important in JavaScript, especially for async tasks like setTimeout, fetch, and array methods like map and filter.

Q52. Math utility library with 5 pure functions
A simple math utility library can include functions like add(a, b), subtract(a, b), multiply(a, b), percentage(value, total), and roundTo(num, decimals). These are all pure functions because they only depend on their inputs and do not modify or rely on external data.

Q53. Compose function
Function composition means combining functions so the output of one becomes the input of another. For example, compose(f, g, h)(x) means x goes into h, then g, then f. It can be implemented using reduceRight, which processes functions from right to left.

Class 13 — Data Structures: Arrays & Objects
Q54. Array vs object
An array is used when you have an ordered list of similar items, like a list of students. An object is used when you want to describe one item with named properties, like a single student with name, age, and grade. Arrays focus on order, while objects focus on structure.

Q55. Destructuring nested objects
Destructuring lets you extract values easily from objects. For nested objects, you can do something like const { address: { city } } = user, which directly pulls out the city value without needing multiple dot accesses. It makes code cleaner and easier to read.

Q56. Array operations (orders example)
To handle orders, you might first filter to get only Alice's orders. Then use reduce to calculate total spending. You can use flatMap combined with Set to get unique items. Finally, another reduce can group orders by status like pending or completed.

Class 14 — DOM Manipulation & Events
Q57. Event bubbling vs capturing
Event bubbling is the default behavior where events move from the child element up to the parent. Event capturing is the opposite — it moves from the parent down to the child. Capturing is less commonly used but helpful when the parent needs to handle events before children.

Q58. Event delegation
Event delegation means putting one event listener on a parent instead of adding many listeners to each child. It works because events bubble up. This is very efficient, especially when new elements are added dynamically, because they automatically inherit the behavior.

Q59. innerHTML vs createElement (security)
Using innerHTML can be dangerous because it can inject and execute malicious scripts (XSS attacks) if user input is involved. createElement with textContent is safer because it treats everything as plain text. In real projects, innerHTML should be avoided with untrusted input.

Class 15 — Personal Dashboard Project
Q60. What was the hardest part?
The hardest part is usually getting everything to work together at the beginning, especially when debugging errors that don't clearly show what went wrong. In most cases, searching on Google and reading documentation helps a lot to fix issues. If starting again, the code would be better structured from the beginning. Features like localStorage are useful for saving data like todo items or small app states so information doesn't disappear when the page reloads.

Q61. How did you get unstuck?
When I got stuck, I usually didn't rely on one method. I used Google to search for similar problems, read documentation to understand what the functions really do, and sometimes asked a classmate for clarification. But honestly, what helped most was just trying things out through trial and error until something finally worked.

Q62. Code organisation
If I could improve it, I would separate the project properly into HTML, CSS, and JavaScript instead of mixing logic too much. I would also break the JavaScript into smaller functions instead of repeating similar code, so it becomes easier to read, debug, and maintain.

Q63. Where did you use localStorage?
I used localStorage mainly to save todo items and user preferences like widget settings. This made sure that even after refreshing the page, the data was still there and the user didn't lose their progress or settings.

Class 16 — The Event Loop & Promises
Q64. JavaScript event loop
The event loop is how JavaScript handles asynchronous code. The call stack runs all synchronous code first. When async tasks like promises or timers are triggered, they go to queues. Promises go into the microtask queue, while things like setTimeout go into the macrotask queue. The event loop keeps checking and pushes tasks into the call stack when it becomes empty.

Q65. Microtasks vs macrotasks
Microtasks (like Promises) always run first and are fully cleared before anything else runs. Macrotasks (like setTimeout) run after microtasks are done. This is why promise-based code usually executes before timers, even if both are scheduled around the same time.

Q66. Console.log order
The output order is: 1 → 4 → 3 → 2. First, all synchronous code runs immediately (1 and 4). Then microtasks like Promises run (3). Finally, macrotasks like setTimeout run last (2), after everything else is cleared.

Q67. Three async operations (B depends on A, C parallel)
First, fetchA() runs. Once it completes, both fetchB(result) and fetchC() can be started together using Promise.all(). Then you wait for both results, and if B succeeds, you use its result along with C. This keeps things efficient by running independent tasks in parallel.

Q68. Pizza delivery tracker with cancellation
This is handled using chained Promises with delays (like setTimeout to simulate steps). A cancellation flag is used to stop the process early and reject the promise if needed. Any errors, like a "kitchen fire," are handled in .catch() so the app doesn't crash.

Class 17 — Async/Await & Fetch API
Q69. async/await vs .then() chains
async/await makes code look cleaner and more like normal step-by-step logic, which is easier to read. .then() chains also work but can become messy and nested when there are many steps. Both do the same thing under the hood; it's mainly about readability.

Q70. try/catch with async/await
Without try/catch, errors in async code can fail silently or break the flow unexpectedly. Wrapping await inside try/catch ensures network errors, invalid responses, or failures are properly handled and the app doesn't crash.

Q71. Crypto price tracker strategy
To make it efficient, I would cache the API response in localStorage with a timestamp. Before fetching again, I check if 30 seconds have passed. While fetching, I show a spinner to improve UX. I also check navigator.onLine to handle offline situations gracefully.

Q72. Fetch wrapper function
A fetch wrapper helps centralize API logic. It can automatically add headers to every request, handle errors like 401 by redirecting to login, retry 429 rate limit errors after a delay, and always parse JSON in one place. It also makes error messages more consistent and easier to debug.

Q73. Movie search with debounce
Debounce works by delaying the API call until the user stops typing for about 500ms. Each new keystroke resets the timer. When it finally triggers, it calls the API, shows a loading spinner, then displays results or a "no results" message. It also includes error handling and optional pagination for large results.

Class 18 — Intermediate Project: Movie Finder
Q74. Compare Movie Finder to Class 15
Compared to Class 15, Movie Finder is more structured and handles errors better. The code is cleaner and easier to follow. I also became more comfortable working with async code and API integration, which made the project feel more professional.

Q75. How did you handle API integration?
I used fetch inside an async function, awaited the response, converted it to JSON, and then passed the data into a separate function responsible for displaying it. This separation made the code cleaner and easier to manage.

Q76. Debugging when the API didn't work
When the API didn't work, I first logged the response using console.log to see what was coming back. Then I checked the Network tab in DevTools, confirmed the API key was correct, and verified that the data structure matched what my code expected.

Q77. Self-rating: error handling, code organisation, UX, API handling
Honestly, I've improved a lot in all areas, especially in handling async code and API calls. Error handling is better now, but I still need to improve how I design more user-friendly interfaces. Code organization is improving, but I can still make it more modular and scalable.

Q78. Movie Finder user drop-off improvements
To reduce drop-off, I would improve the search page with better placeholder text and instant suggestions. On the results page, I would add ratings and improve card design to make it more engaging. On the movie detail page, I would focus on faster loading and a cleaner layout so users stay longer.

Q79. Watchlist data model
The watchlist is stored as an array of movie objects in localStorage, including fields like id, title, poster, and year. Before saving, I check the storage size, and if it gets too large, I remove the oldest items to keep it within a limit and avoid performance issues.

Part 3 — Self-Assessment
Before this break, I knew…

Basic HTML structure and how to build simple web pages
How to style elements using CSS and understand the box model
How to write basic JavaScript functions and use variables

During this break, I learned…

How the browser renders a page from HTML to pixels, including the DOM, Render Tree, Layout, and Paint stages
How JavaScript handles asynchronous code through the event loop, Promises, and async/await
How to use CSS Grid and Flexbox together to build complex, responsive layouts

I'm still confused about…

How to properly structure large JavaScript projects with many files and modules
Advanced Promise patterns like handling race conditions and complex async flows

My growth areas…

Writing cleaner, more modular JavaScript with proper separation of concerns
Improving accessibility in my projects beyond just semantic HTML
Getting more comfortable reading and working with API documentation

One thing I'll do differently in the next project…
I will plan the structure of my code before writing it, breaking it into clear functions and files from the start instead of fixing messy code later.
