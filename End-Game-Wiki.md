## Technology Used (Joseph Park)

- **React (JavaScript):** We built the whole user interface in React 19, with Vite as the dev server and build tool. Route components such as `DetailsRoute` load data and pick which screen to show, and page components such as `ApplicationDetails` only display what they are given.

- **React Router:** React Router maps URLs to screens, for example `/applications` for the list and `/applications/:id` for one application's details. We use its `useParams` hook to read the application id from the URL, `useNavigate` for the Back button, and a `RequireAuth` wrapper that sends logged-out visitors to the login page.

- **Supabase:** Supabase is our backend platform. It gives us a hosted PostgreSQL database, user sign-up and login, and an API that the app calls through the Supabase JavaScript client. Row-level security rules in the database return only the logged-in student's rows, so one student can never load another student's application.

- **Layered Architecture:** The code is split into three layers, and each layer only calls the one below it. The UI layer is the React pages and routes, the application layer is `ApplicationService` and the `Application` model where the business rules live, and the persistence layer is the repository that talks to Supabase. Because of this split, a database change does not touch the pages, and the rules can be tested without the UI.

- **Repository Pattern:** `ApplicationService` depends on an abstract `ApplicationRepository` class instead of calling Supabase directly. `SupabaseApplicationRepository` implements it and is the only code that knows the database column names and Postgres error codes. This follows the Dependency Inversion principle, so we could replace Supabase with another database by writing a new repository and leaving the service unchanged.

---

## Software Reuse (Nam Huynh)

For our Internship Tracker, Next Step, we reused several existing libraries, frameworks, and services instead of building everything from scratch.

### Frontend

We used React to build our user interface, including the Applications List, Application Details, Login page, and navigation sidebar. We also used React Router to handle navigation between pages, such as moving from the Applications List to an application's details and back. We set up our project using Vite's React template, which provided the basic project structure and development tools.

**References:**

- [React Documentation](https://react.dev/)
- [React Router Documentation](https://reactrouter.com/)
- [Vite Documentation](https://vite.dev/guide/)

### Authentication and Database

For authentication, we used Supabase Auth and its existing methods, such as `signUp()` and `signInWithPassword()`, to handle user registration and login. Supabase also provides built in functionality for logout and session management, so we didn't have to implement these functions ourselves. We used Supabase PostgreSQL to store internship applications and configured Row Level Security policies to help protect each student's data.

**References:**

- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Supabase Sign Up](https://supabase.com/docs/reference/javascript/auth-signup)
- [Supabase Sign In With Password](https://supabase.com/docs/reference/javascript/auth-signinwithpassword)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### Benefits of Software Reuse

Reusing these tools was very beneficial for our team because it saved us time and allowed us to focus on building the main features of our Internship Tracker. For example, Supabase Auth allowed us to implement authentication without having to build our own password hashing, token handling, or session management system. React Router made navigation between pages much easier. Using reusable React components also helped us keep our interface consistent and avoid writing the same code multiple times.

---


## Contributions and Design Decisions (Adit Reddy)

The way we separated the contributions was similar to how we separated each MVP feature. Each team member was responsible for implementing different features based on our user stories, class diagrams, and sequence diagrams. During our earlier sprints, we focused on implementing the main features of our Internship Tracker, including adding, editing, deleting, and viewing applications, as well as updating application statuses.

For our final sprint, we expanded our product by implementing three additional features: Reminder, AI Advisor, and Statistics (Progress tab). We divided the work among our team members based on the complexity of each feature and made sure everyone contributed to the implementation. Throughout the development process, we also helped each other review, test, and improve our features to make sure everything worked together and was consistent with our design documentation.

---

## Change Log (Ferris Abouelfadl)

No changes were made to the requirements, architecture, or design during this sprint. The team reviewed these during sprint planning and development and determined that the original plans still met the project's needs. Since no changes were necessary, the team continued with the existing design and implementation plan.