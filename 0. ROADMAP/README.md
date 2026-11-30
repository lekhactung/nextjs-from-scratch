# START

Start with web fundamentals and JavaScript, then learn TypeScript → React → Node.js → Next.js. This order gives you the foundation to understand what each tool does.

I’ll assume you’re starting from zero and can study 8–10 hours per week. The schedule below is a suggested pace; move forward when you can complete each project independently.

| Technology | Its role                                                         |
| ---------- | ---------------------------------------------------------------- |
| HTML       | Structures a webpage: headings, forms, buttons, and content.     |
| CSS        | Controls appearance, layout, and responsive design.              |
| JavaScript | Adds programming logic and interaction.                          |
| TypeScript | Adds type checking to JavaScript.                                |
| React      | Builds interfaces using reusable components.                     |
| Node.js    | Runs JavaScript outside the browser, including on servers.       |
| Next.js    | Provides a framework for building full-stack React applications. |

# WHAT WILL YOU LEARN

| Stage                                     | Suggested time | What to learn                                                                                                                                                                        |
| ----------------------------------------- | -------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Web and development basics**         |         Week 1 | Browser versus server, URLs, HTTP requests and responses, files, terminal basics, editor, browser developer tools, and basic Git commands.                                           |
| **2. HTML and CSS**                       |      Weeks 2–4 | Semantic HTML, links, images, forms, labels, selectors, box model, Flexbox, Grid, responsive layouts, and keyboard accessibility.                                                    |
| **3. JavaScript**                         |     Weeks 5–10 | Variables, types, conditions, loops, functions, arrays, objects, scope, modules, DOM events, promises, `async/await`, `fetch`, and error handling. Introduce npm and `package.json`. |
| **4. TypeScript**                         |    Weeks 11–12 | Type inference, object types, interfaces, unions, narrowing, optional properties, basic generics, and strict checking.                                                               |
| **5. React**                              |    Weeks 13–17 | JSX, components, props, state, event handlers, forms, lists and keys, lifting state, effects and cleanup, custom hooks, loading states, and errors.                                  |
| **6. Node.js and APIs**                   |    Weeks 18–21 | Running scripts, modules, environment variables, file operations, asynchronous I/O, HTTP, JSON, REST endpoints, validation, and API error handling.                                  |
| **7. Databases**                          |    Weeks 22–24 | SQL, PostgreSQL, tables, relationships, primary and foreign keys, CRUD, joins, migrations, parameterized queries, and transactions.                                                  |
| **8. Next.js**                            |    Weeks 25–29 | App Router, pages, layouts, dynamic routes, Server and Client Components, data fetching, server mutations, Route Handlers, caching, loading states, and error boundaries.            |
| **9. Complete and deploy an application** |    Weeks 30–33 | Authentication, authorization, server validation, environment secrets, integration tests, accessibility, deployment, and debugging production problems.                              |

# RECOURCES

Use these official resources as your main references:

- **HTML, CSS, and JavaScript**: [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- **TypeScript**: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- **React**: [React Learn](https://react.dev/learn)
- **Node.js**: [Node.js introduction and learning guides.](https://nodejs.org/learn/getting-started/introduction-to-nodejs)
- **Next.js**: [Next.js Learn, including its guided full-stack dashboard project](https://nextjs.org/learn)

For each topic, follow this routine:

1. Read a short explanation and try a small example.
2. Close the example and recreate it yourself.
3. Change something: add a feature or handle an error.
4. Explain how your code works and save it with Git.

# LEARNING TRACKER THROUGHOUT THE ROADMAP

This starts as a simple webpage and gradually becomes a full-stack appliation with accounts and a database.

Plan for one setup week followed by sixteen two-week spints. This slightly adjust the earler roadmap to give each sprint a working deliverable

| Sprint               | Focus                                  | What you build                                                                                            | Complete when…                                                                                       |
| -------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **0 · Week 1**       | Setup, web basics, Git                 | A basic page showing your learning goals and topics.                                                      | You can open the page, inspect it, change its content, and commit your work.                         |
| **1 · Weeks 2–3**    | HTML and CSS                           | A dashboard with topic cards, a task list, and an “Add task” form. Use sample content.                    | The page has meaningful HTML, labeled inputs, and a readable layout.                                 |
| **2 · Weeks 4–5**    | Responsive CSS and JavaScript basics   | Make the dashboard work on phones. Calculate completed tasks and a progress percentage using JavaScript.  | The layout works at different widths, and your calculations handle an empty task list.               |
| **3 · Weeks 6–7**    | Functions, arrays, objects, DOM events | Add tasks and mark them complete. Update progress when a task changes.                                    | A submitted task appears immediately, and completing it updates the totals correctly.                |
| **4 · Weeks 8–9**    | State, filtering, browser storage      | Edit and delete tasks, filter by status, and save tasks with `localStorage`.                              | Tasks survive a refresh, and filtering preserves the underlying task list.                           |
| **5 · Weeks 10–11**  | Async JavaScript and error handling    | Load starter tasks from a JSON file using `fetch`. Add loading, failure, and retry states.                | Both successful and failed requests produce understandable feedback.                                 |
| **6 · Weeks 12–13**  | TypeScript                             | Convert the app to TypeScript. Define task and topic types and handle missing values.                     | Strict type checking passes, and you can explain the types you wrote.                                |
| **7 · Weeks 14–15**  | React components, props, state         | Rebuild the dashboard with components such as `TaskForm`, `TaskList`, and `ProgressSummary`.              | Adding and completing tasks works through React state.                                               |
| **8 · Weeks 16–17**  | React forms, effects, testing          | Restore editing, filtering, and persistence. Add tests for the main user interactions.                    | Tests verify that users can add, complete, and filter tasks.                                         |
| **9 · Weeks 18–19**  | Node.js scripts and files              | Build a small terminal tool that lists and adds tasks stored in a JSON file.                              | Tasks survive restarting the tool, and invalid input produces a useful error.                        |
| **10 · Weeks 20–21** | HTTP and REST APIs                     | Create task endpoints for listing, adding, updating, and deleting. Connect your React app to them.        | The interface uses your server, and the server rejects invalid requests.                             |
| **11 · Weeks 22–23** | PostgreSQL and SQL                     | Replace the server’s JSON file storage with database tables for topics and tasks.                         | Tasks persist after a server restart, and each task belongs to a topic.                              |
| **12 · Weeks 24–25** | Relationships, joins, migrations       | Add study sessions with a topic, date, and duration. Show study totals by topic.                          | Database queries return correct totals, and migrations can recreate the schema.                      |
| **13 · Weeks 26–27** | Next.js routing and server rendering   | Move the application into Next.js. Add a shared layout, dashboard, and topic detail pages.                | Direct links and page refreshes work, and server-rendered pages load database content.               |
| **14 · Weeks 28–29** | Server mutations and data freshness    | Implement task forms using Next.js server features. Add validation, pending feedback, and error handling. | Saving a task updates the displayed data and gives clear success or failure feedback.                |
| **15 · Weeks 30–31** | Authentication and authorization       | Add sign-in and private learning data. Check ownership on the server.                                     | Two test accounts cannot read or change each other’s tasks, including through direct requests.       |
| **16 · Weeks 32–33** | Deployment and application quality     | Deploy the app, improve accessibility, document setup, and test the complete workflow.                    | A user can sign in, create a topic, manage tasks, and record study time on the deployed application. |

For the React sprints, use [Thinking in React](https://react.dev/learn/thinking-in-react) to practice dividing interfaces into components and deciding where state belongs. For the Next.js sprints, the [official full-stack dashboard course](https://nextjs.org/learn/dashboard-app) provides examples of routing, database access, mutations, and authentication.

Use the same routine for every sprint:

1. Choose a goal: describe what the user should be able to do.
2. Build the smallest working version: finish the core behavior before polishing.
3. Check edge cases: empty input, missing data, failed requests, or invalid actions.
4. Demonstrate it: give a five-minute walkthrough and explain how the code works.
5. Write a short reflection: what you learned, what confused you, and one improvement.
   Your understanding checkpoint: before closing a sprint, make one small change without following a tutorial—for example, add a second filter, change a validation rule, or display another progress statistic. If that is difficult, spend another session practicing before moving on.
