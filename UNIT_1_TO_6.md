# Advanced Next.js --- Complete Teaching Handbook

## B.Tech, Third Year \| Units I--VI \| Lecture-wise classroom material

> **Course approach:** Learn by building one application progressively.
> The running example is **CampusHub**, a small university portal with
> public course pages, student dashboards, assignments, authentication,
> and an API.
>
> **Technology baseline:** TypeScript, React, the Next.js App Router,
> Node.js, and a relational database accessed through an ORM. Examples
> use modern App Router conventions. Check the installed Next.js version
> before copying version-sensitive APIs.

------------------------------------------------------------------------

## How to use this handbook

Each lecture contains: 1. **Teach** --- concepts in a sequence suitable
for a classroom. 2. **See it** --- a minimal example, diagram, or code.
3. **Do it** --- a small student activity. 4. **Checkpoint** ---
observable evidence that the learner understood the lecture.

### Suggested lecture plan

  ------------------------------------------------------------------------
  Unit                                      Lectures Main outcome
  --------------------- ---------------------------- ---------------------
  I                                             1--3 Understand Next.js,
                                                     create a project,
                                                     build routes and
                                                     layouts

  II                                            4--6 Choose rendering
                                                     strategies and
                                                     fetch/cache data

  III                                           7--9 Build APIs, forms,
                                                     validation, and
                                                     mutations

  IV                                          10--12 Add authentication,
                                                     authorization, and
                                                     database CRUD

  V                                           13--15 Optimize performance,
                                                     SEO, and deploy

  VI                                          16--18 Use advanced routing,
                                                     Proxy, edge concepts,
                                                     and industry
                                                     practices
  ------------------------------------------------------------------------

### Running application: CampusHub

By the end, students should be able to build this flow:

``` mermaid
flowchart TD
    A[Visitor opens CampusHub] --> B[Public course catalogue]
    B --> C[Course detail page]
    B --> D[Sign in]
    D --> E{Authenticated?}
    E -- No --> D
    E -- Yes --> F[Student dashboard]
    F --> G[View assignments]
    F --> H[Submit assignment]
    H --> I[Validate input]
    I --> J[Save through server-side data layer]
    J --> K[Revalidate dashboard]
    K --> F
```

### Prerequisites

Students should know basic HTML, CSS, JavaScript, ES modules,
promises/`async`/`await`, JSON, HTTP fundamentals, and introductory
React (components, props, state, and hooks).

### Setup used in examples

Install a current LTS version of Node.js. Then create the project:

``` bash
npx create-next-app@latest campushub
cd campushub
npm run dev
```

When prompted, choose TypeScript and App Router. Tailwind CSS and ESLint
are useful options but are not mandatory for the concepts in this
handbook.

Open `http://localhost:3000`.

Useful scripts in `package.json` commonly include:

``` json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

> **Version note:** Next.js evolves quickly. The handbook uses current
> App Router concepts. In Next.js 16, the request-interception
> convention is named **Proxy** (`proxy.ts`); older course material may
> call it Middleware (`middleware.ts`). Always follow the version
> installed in the lab.

------------------------------------------------------------------------

# UNIT I --- Fundamentals, Routing and Navigation

## Lecture 1 --- Introduction to Next.js and its features

### Learning objectives

-   Explain what Next.js adds to React.
-   Distinguish a UI library from a full-stack framework.
-   Identify common use cases and major framework features.

### 1.1 What is Next.js?

React helps developers create component-based user interfaces. A React
application still needs decisions and supporting systems for routing,
server rendering, data loading, build output, image handling, and
deployment. **Next.js is a React framework** that supplies conventions
and integrated capabilities for these concerns.

A useful mental model:

-   **React:** describes the interface.
-   **Next.js:** provides the application framework around that
    interface.

### 1.2 Why use it?

  ------------------------------------------------------------------------
  Capability              What it means           CampusHub example
  ----------------------- ----------------------- ------------------------
  File-system routing     Folders/files define    `app/courses/page.tsx`
                          URLs                    

  Server Components       Components can render   Course catalogue reads
                          on the server by        data securely
                          default                 

  Client Components       Browser-side            Search box, menu,
                          interactivity           counter

  Rendering choices       Static or request-time  Public course pages vs
                          rendering               personalized dashboard

  Data fetching           Fetch data in Server    Load course details
                          Components or clients   

  Route Handlers          Build HTTP endpoints    `/api/courses`

  Metadata                Set page title and      Course-specific SEO
                          description             

  Image/font optimization Framework support for   Course thumbnails
                          assets                  

  Deployment support      Build and run           Host on a
                          production apps         Node-compatible platform
  ------------------------------------------------------------------------

### 1.3 Request lifecycle

``` mermaid
sequenceDiagram
    participant U as Browser
    participant N as Next.js server
    participant D as Data source
    U->>N: GET /courses
    N->>D: Read course data
    D-->>N: Course records
    N-->>U: HTML + React Server Component payload
    U->>U: Display page and hydrate client islands
```

The exact rendering and transport details vary by route and
configuration. The key idea is that not every component needs to execute
in the browser.

### 1.4 First page

Create `app/page.tsx`:

``` tsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome to CampusHub 🎓</h1>
      <p>Learn, explore courses, and track assignments.</p>
    </main>
  );
}
```

A page is a React component. The App Router uses special file
conventions to map it to a URL.

### 1.5 When is Next.js useful?

Use it when an application benefits from a mixture of: - public,
indexable pages; - authenticated application areas; - server-side access
to data; - APIs and server-side mutations; - optimized production
delivery.

A small static widget may not need a full-stack framework. Choose tools
according to the problem.

### Classroom illustration

Ask: "A university website has a public prospectus, a course catalogue,
and a private student dashboard. Should all three be rendered in exactly
the same way?"\
Expected reasoning: public content may be pre-rendered; personalized
data often needs request-time or client-aware handling; interactive
controls need client-side behavior.

### Student activity

1.  List five pages in a university portal.
2.  Mark each as public or private.
3.  Identify which page needs interaction and which could be mostly
    static.

### Checkpoint --- Lecture 1

-   [ ] Explain React vs Next.js in two sentences.
-   [ ] Name at least four built-in framework capabilities.
-   [ ] Trace a browser request to a rendered page.
-   [ ] Give one example where server-side access is useful.

------------------------------------------------------------------------

## Lecture 2 --- Features, project structure, App Router and development workflow

### Learning objectives

-   Read a typical App Router project.
-   Explain the role of important special files.
-   Run, edit, and build a Next.js project.

### 2.1 Project structure

A typical project may look like this:

``` text
campushub/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── courses/
│   │   ├── page.tsx
│   │   └── [courseId]/
│   │       └── page.tsx
│   └── api/
│       └── courses/
│           └── route.ts
├── components/
├── lib/
├── public/
├── tests/
├── next.config.ts
├── package.json
└── tsconfig.json
```

  Item               Responsibility
  ------------------ ------------------------------------------------------------
  `app/`             Routes, layouts, pages, route handlers
  `app/layout.tsx`   Required root layout
  `app/page.tsx`     Home route `/`
  `public/`          Static files served from the site root
  `components/`      Reusable UI components (project convention)
  `lib/`             Shared utilities and data-access code (project convention)
  `next.config.ts`   Framework configuration
  `package.json`     Dependencies and scripts
  `tsconfig.json`    TypeScript compiler configuration

### 2.2 App Router conventions

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `page.tsx`                          UI for a route

  `layout.tsx`                        Shared UI around child routes

  `loading.tsx`                       Loading UI / Suspense boundary

  `error.tsx`                         Route-segment error boundary (must
                                      be a Client Component)

  `not-found.tsx`                     Not-found UI

  `route.ts`                          HTTP request handler

  `template.tsx`                      Layout-like wrapper that remounts
                                      on navigation

  `default.tsx`                       Fallback UI for a parallel route
                                      slot
  -----------------------------------------------------------------------

### 2.3 Root layout

`app/layout.tsx`:

``` tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "CampusHub",
  description: "A learning portal for university students",
};

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

The root layout defines the document shell. It must provide the `<html>`
and `<body>` elements.

### 2.4 Development workflow

``` mermaid
flowchart LR
    A[Plan route and data] --> B[Create files]
    B --> C[Run npm run dev]
    C --> D[Inspect in browser]
    D --> E[Check terminal and browser console]
    E --> F[Fix and retest]
    F --> G[npm run build]
    G --> H[Deploy]
```

Common commands:

``` bash
npm run dev       # local development
npm run build     # production build
npm run start     # serve production build
npm run lint      # run configured lint script
```

### 2.5 Create a courses page

`app/courses/page.tsx`:

``` tsx
const courses = [
  { id: "cs301", title: "Advanced Web Development" },
  { id: "cs302", title: "Database Systems" },
];

export default function CoursesPage() {
  return (
    <main>
      <h1>Course catalogue</h1>
      <ul>
        {courses.map((course) => (
          <li key={course.id}>{course.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

### 2.6 Server and Client Component boundary --- preview

App Router pages and layouts are Server Components by default. Add
`"use client"` at the top of a file when that component needs browser
interactivity, state, effects, or event handlers.

``` tsx
"use client";

import { useState } from "react";

export function WelcomeButton() {
  const [message, setMessage] = useState("Welcome");

  return (
    <button onClick={() => setMessage("Good to see you!")}>
      {message}
    </button>
  );
}
```

Do not mark every component as a Client Component. Keep the client
boundary as small as practical.

### Student activity

-   Create the project.
-   Add the root layout and courses page.
-   Run the development server and visit `/courses`.
-   Change one course title and observe hot reload.

### Checkpoint --- Lecture 2

-   [ ] Explain the purpose of `app/`, `public/`, and `lib/`.
-   [ ] Create a root layout and a page.
-   [ ] Identify at least five special file conventions.
-   [ ] Run a production build and interpret a build error.

------------------------------------------------------------------------

## Lecture 3 --- File-based routing, dynamic and nested routes, layouts, navigation, errors and loading UI

### Learning objectives

-   Map folders to URLs.
-   Create static, dynamic, and nested routes.
-   Reuse layouts and navigate with `Link`.
-   Provide loading, error, and not-found states.

### 3.1 File-based routing

``` text
app/
├── page.tsx                 -> /
├── about/
│   └── page.tsx             -> /about
└── courses/
    ├── page.tsx             -> /courses
    └── [courseId]/
        └── page.tsx         -> /courses/:courseId
```

A folder is not automatically a public page. A route becomes a page when
it contains a `page.tsx` file.

### 3.2 Dynamic routes

`app/courses/[courseId]/page.tsx`:

``` tsx
type Props = {
  params: Promise<{ courseId: string }>;
};

export default async function CoursePage({ params }: Props) {
  const { courseId } = await params;

  return (
    <main>
      <h1>Course: {courseId}</h1>
      <p>Course details will appear here.</p>
    </main>
  );
}
```

In current App Router versions, route `params` are asynchronous in page
props. Follow the installed version's API if working with an older
release.

Examples: - `/courses/cs301` → `courseId = "cs301"` - `/courses/cs302` →
`courseId = "cs302"`

### 3.3 Nested routes

``` text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    └── assignments/
        └── page.tsx
```

This creates `/dashboard` and `/dashboard/assignments`.

`app/dashboard/layout.tsx`:

``` tsx
import Link from "next/link";

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <section>
      <nav aria-label="Dashboard">
        <Link href="/dashboard">Overview</Link>{" | "}
        <Link href="/dashboard/assignments">Assignments</Link>
      </nav>
      {children}
    </section>
  );
}
```

Layouts preserve shared UI across child navigation. Use a layout for
navigation, sidebars, and common shells.

### 3.4 Navigation with Link

``` tsx
import Link from "next/link";

export default function CourseList() {
  return (
    <ul>
      <li><Link href="/courses/cs301">Advanced Web Development</Link></li>
      <li><Link href="/courses/cs302">Database Systems</Link></li>
    </ul>
  );
}
```

Use `Link` for normal internal navigation. It supports framework
navigation optimizations such as prefetching when appropriate.

### 3.5 Programmatic navigation

For event-driven navigation, use `useRouter` in a Client Component:

``` tsx
"use client";

import { useRouter } from "next/navigation";

export function OpenDashboardButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push("/dashboard")}>
      Open dashboard
    </button>
  );
}
```

Do not use `useRouter` in a Server Component. For server-side redirects,
use the framework's `redirect()` function where appropriate.

### 3.6 Loading UI

`app/courses/loading.tsx`:

``` tsx
export default function Loading() {
  return <p role="status">Loading courses…</p>;
}
```

This provides a route-segment loading state while content is being
prepared.

### 3.7 Error UI

`app/courses/error.tsx`:

``` tsx
"use client";

export default function CoursesError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <section role="alert">
      <h2>Unable to load courses</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Try again</button>
    </section>
  );
}
```

In production, avoid exposing sensitive internal error details to end
users. Log diagnostic details on the server.

### 3.8 Not-found UI

`app/courses/[courseId]/not-found.tsx`:

``` tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <main>
      <h1>Course not found</h1>
      <Link href="/courses">Return to courses</Link>
    </main>
  );
}
```

Call `notFound()` from `next/navigation` when a requested record does
not exist.

### Routing decision diagram

``` mermaid
flowchart TD
    A[Request URL] --> B{Does route exist?}
    B -- No --> C[Not Found UI]
    B -- Yes --> D{Is data still loading?}
    D -- Yes --> E[Loading UI]
    D -- No --> F{Did rendering fail?}
    F -- Yes --> G[Error boundary]
    F -- No --> H[Render page inside layouts]
```

### Student activity

Build: - `/courses` - `/courses/[courseId]` - `/dashboard` -
`/dashboard/assignments`

Add a shared dashboard navigation bar, a loading state, and a not-found
state.

### Checkpoint --- Lecture 3

-   [ ] Convert a folder tree into URLs.
-   [ ] Explain `[courseId]`.
-   [ ] Explain the difference between a page and a layout.
-   [ ] Navigate using `Link` and `useRouter`.
-   [ ] Demonstrate loading, error, and not-found UI.

### Unit I practical

**Task:** Create a navigable CampusHub shell with home, course
catalogue, two dynamic course URLs, and a dashboard layout.\
**Submission evidence:** folder tree, screenshots of four routes, and a
short explanation of how the dynamic segment works.

------------------------------------------------------------------------

# UNIT II --- Rendering Strategies and Data Fetching

## Lecture 4 --- SSR, SSG, ISR, Client-side Rendering and strategy selection

### Learning objectives

-   Explain when HTML is produced.
-   Compare SSR, SSG, ISR, and CSR.
-   Select a rendering strategy based on freshness, personalization, and
    performance.

### 4.1 The four strategies

**Server-Side Rendering (SSR):** HTML is generated on the server for a
request. Useful when the response depends on request-time information.

**Static Site Generation (SSG):** HTML is generated ahead of time,
typically during the build. Useful for stable public content.

**Incremental Static Regeneration (ISR):** A statically generated page
can be refreshed after a configured interval or through on-demand
revalidation.

**Client-Side Rendering (CSR):** The browser fetches data and updates
the UI after JavaScript runs. Useful for highly interactive or
browser-specific sections, but do not assume CSR alone is best for
indexable content.

### 4.2 Comparison

  ----------------------------------------------------------------------------------------
  Strategy       When work happens    Strength        Trade-off             Example
  -------------- -------------------- --------------- --------------------- --------------
  SSR            Request time         Fresh,          Server work per       Personalized
                                      request-aware   request               dashboard
                                      output                                

  SSG            Build time           Fast delivery,  Content can become    Public course
                                      cacheable       stale until           description
                                      output          rebuilt/revalidated   

  ISR            Build/revalidation   Static speed    Requires              Department
                                      with controlled cache/revalidation    news
                                      refresh         understanding         

  CSR            Browser              Rich            Loading state and     Live filter
                                      interaction and client JS required    widget
                                      browser APIs                          
  ----------------------------------------------------------------------------------------

### 4.3 Visual comparison

``` mermaid
flowchart TB
    A[Page request] --> B{Rendering strategy}
    B --> C[SSG: HTML prepared at build]
    B --> D[SSR: HTML prepared per request]
    B --> E[ISR: static output refreshed later]
    B --> F[CSR: browser fetches and renders data]
    C --> G[Browser]
    D --> G
    E --> G
    F --> G
```

### 4.4 Static generation example

A page that contains fixed educational information can be a good static
candidate:

``` tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About CampusHub</h1>
      <p>CampusHub helps students explore courses and assignments.</p>
    </main>
  );
}
```

The framework determines whether a route can be prerendered based on its
data access and configuration. Do not label every page "SSG" merely
because it has no visible interactivity.

### 4.5 Request-time rendering example

A route that reads request-specific information, such as cookies, may
need dynamic rendering. Exact APIs and caching behavior are
version-sensitive; consult the current documentation and avoid forcing
dynamic rendering without a reason.

Conceptual example:

``` tsx
import { cookies } from "next/headers";

export default async function AccountPage() {
  const cookieStore = await cookies();
  const session = cookieStore.get("session");

  return (
    <main>
      <h1>Account</h1>
      <p>{session ? "Session cookie found" : "No session found"}</p>
    </main>
  );
}
```

This only demonstrates reading a cookie; it is **not** a secure
authentication implementation.

### 4.6 ISR with revalidation

For data that can be cached and refreshed periodically:

``` tsx
type Course = { id: string; title: string };

export default async function CoursesPage() {
  const response = await fetch("https://example.com/api/courses", {
    next: { revalidate: 300 },
  });

  if (!response.ok) throw new Error("Could not load courses");

  const courses: Course[] = await response.json();

  return (
    <main>
      <h1>Courses</h1>
      {courses.map((course) => <p key={course.id}>{course.title}</p>)}
    </main>
  );
}
```

`revalidate: 300` expresses a five-minute revalidation interval for this
fetch in supported Next.js caching configurations. Caching defaults and
controls have changed across major versions; teach students to inspect
the installed version's caching guide.

### 4.7 Strategy selection exercise

  -----------------------------------------------------------------------
  Requirement                         Sensible starting point
  ----------------------------------- -----------------------------------
  Public faculty profile, updated     SSG
  rarely                              

  Public news page, updated           ISR
  periodically                        

  Student's own marks                 Request-time server rendering with
                                      secure authorization

  A local tabs widget                 CSR for the interactive island

  Search results dependent on query   Depends on freshness and
  parameters                          personalization; evaluate
                                      request-time vs client fetch
  -----------------------------------------------------------------------

### Decision tree

``` mermaid
flowchart TD
    A[Choose rendering] --> B{Does output depend on user/request?}
    B -- Yes --> C[Request-time server rendering]
    B -- No --> D{Does content change frequently?}
    D -- No --> E[Static generation]
    D -- Yes --> F{Can bounded staleness be accepted?}
    F -- Yes --> G[ISR / revalidation]
    F -- No --> H[Request-time data]
    C --> I{Needs browser interaction?}
    E --> I
    G --> I
    H --> I
    I -- Yes --> J[Add small Client Component]
    I -- No --> K[Keep Server Component]
```

### Student activity

For ten proposed pages (prospectus, timetable, live chat, course
catalogue, marks, public event page), choose a strategy and justify
freshness and personalization requirements.

### Checkpoint --- Lecture 4

-   [ ] Define SSR, SSG, ISR, and CSR.
-   [ ] State one advantage and one trade-off of each.
-   [ ] Choose a strategy for public and private pages.
-   [ ] Explain why a page can combine server rendering and client
    interactivity.

------------------------------------------------------------------------

## Lecture 5 --- Server Components, Client Components and the Fetch API

### Learning objectives

-   Understand the server/client component boundary.
-   Fetch data in a Server Component.
-   Use a Client Component for interactive behavior.
-   Handle HTTP errors and loading states.

### 5.1 Server Components

Server Components are the default in the App Router. They are suitable
for: - reading data on the server; - using server-only modules; -
keeping secrets out of browser bundles; - rendering content without
shipping component JavaScript for that component.

They cannot use browser-only APIs, React client hooks such as
`useState`, or event handlers directly.

### 5.2 Client Components

Use `"use client"` when a component needs: - state or effects; - event
handlers; - browser APIs; - client-side interaction.

The directive establishes a client module boundary. Imports beneath that
boundary may become part of the client bundle, so keep it narrow.

### 5.3 A Server Component fetches data

`app/courses/page.tsx`:

``` tsx
type Course = {
  id: string;
  title: string;
  credits: number;
};

async function getCourses(): Promise<Course[]> {
  const response = await fetch("https://example.com/api/courses");

  if (!response.ok) {
    throw new Error("Failed to fetch courses");
  }

  return response.json();
}

export default async function CoursesPage() {
  const courses = await getCourses();

  return (
    <main>
      <h1>Course catalogue</h1>
      <ul>
        {courses.map((course) => (
          <li key={course.id}>
            {course.title} — {course.credits} credits
          </li>
        ))}
      </ul>
    </main>
  );
}
```

Replace the example URL with a real endpoint before running it.

### 5.4 Client-side interactive search

`components/course-filter.tsx`:

``` tsx
"use client";

import { useState } from "react";

type Course = { id: string; title: string };

export function CourseFilter({ courses }: { courses: Course[] }) {
  const [query, setQuery] = useState("");

  const visibleCourses = courses.filter((course) =>
    course.title.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <section>
      <label htmlFor="course-search">Search courses</label>
      <input
        id="course-search"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="e.g. database"
      />
      <ul>
        {visibleCourses.map((course) => (
          <li key={course.id}>{course.title}</li>
        ))}
      </ul>
    </section>
  );
}
```

A Server Component can fetch data and pass serializable values to a
Client Component:

``` tsx
import { CourseFilter } from "@/components/course-filter";

export default async function CoursesPage() {
  const courses = [
    { id: "cs301", title: "Advanced Web Development" },
    { id: "cs302", title: "Database Systems" },
  ];

  return <CourseFilter courses={courses} />;
}
```

### 5.5 Fetch API fundamentals

The browser and server both provide `fetch`. The standard pattern is:

``` ts
const response = await fetch(url);

if (!response.ok) {
  throw new Error(`HTTP error: ${response.status}`);
}

const data = await response.json();
```

Remember: - `fetch()` usually rejects for network failures, not ordinary
HTTP error status codes. - Check `response.ok`. - Parse the body using
the correct method (`json()`, `text()`, etc.). - Validate untrusted data
at application boundaries.

### 5.6 Client-side fetching example

Use this pattern when the browser genuinely needs to load or refresh
data after interaction. For larger applications, a data-fetching library
may provide caching, retries, and request deduplication.

``` tsx
"use client";

import { useEffect, useState } from "react";

type Notice = { id: number; title: string };

export function NoticeList() {
  const [notices, setNotices] = useState<Notice[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    let active = true;

    async function load() {
      try {
        const response = await fetch("/api/notices");
        if (!response.ok) throw new Error("Could not load notices");
        const data: Notice[] = await response.json();
        if (active) setNotices(data);
      } catch (err) {
        if (active) setError(
          err instanceof Error ? err.message : "Unexpected error"
        );
      } finally {
        if (active) setLoading(false);
      }
    }

    load();
    return () => { active = false; };
  }, []);

  if (loading) return <p>Loading notices…</p>;
  if (error) return <p role="alert">{error}</p>;

  return <ul>{notices.map((n) => <li key={n.id}>{n.title}</li>)}</ul>;
}
```

### 5.7 Safe data flow

``` mermaid
flowchart TD
    A[Server Component] --> B[Read data securely]
    B --> C[Return only required fields]
    C --> D[Client Component receives props]
    D --> E[Interactive UI]
    E --> F[User action]
    F --> G[Server Action or Route Handler]
```

Never pass database credentials, secret API keys, or unrestricted
database objects to the client.

### Student activity

Create a course page that fetches course data on the server and passes
it to a client-side filter. Add an empty state when no course matches.

### Checkpoint --- Lecture 5

-   [ ] Explain the default component type in App Router.
-   [ ] State when `"use client"` is required.
-   [ ] Write a fetch request with HTTP error handling.
-   [ ] Explain why secrets must remain server-side.
-   [ ] Describe the server-to-client prop boundary.

------------------------------------------------------------------------

## Lecture 6 --- Server-side fetching, client-side fetching, caching and revalidation

### Learning objectives

-   Choose where data should be fetched.
-   Explain caching and freshness.
-   Apply time-based or on-demand revalidation appropriately.

### 6.1 Where should fetching happen?

  -----------------------------------------------------------------------
  Situation                           Good starting point
  ----------------------------------- -----------------------------------
  Initial page content from database  Server Component

  Secret-bearing third-party API      Server Component or server-only
  request                             service

  Live search as user types           Client Component, often with
                                      debounce

  Submit a form                       Server Action or Route Handler

  Browser-only data (for example, a   Client Component
  device API)                         
  -----------------------------------------------------------------------

### 6.2 Data fetching flow

``` mermaid
flowchart TD
    A[Page needs data] --> B{Where is data needed?}
    B -- Initial page content --> C[Server fetch]
    B -- Browser interaction --> D[Client fetch]
    B -- Form mutation --> E[Server Action / Route Handler]
    C --> F[Render HTML / RSC payload]
    D --> G[Loading, success, error UI]
    E --> H[Validate and authorize]
    H --> I[Persist change]
    I --> J[Revalidate affected data]
```

### 6.3 Caching vocabulary

-   **Cache:** reuse a previous result instead of recomputing or
    refetching.
-   **Freshness:** how current the cached value is.
-   **Revalidation:** refresh or invalidate cached data.
-   **Time-based revalidation:** refresh after a configured interval.
-   **On-demand revalidation:** refresh when an event occurs, such as a
    successful edit.

Caching is not identical to "make it static." It is a policy about reuse
and freshness. Next.js caching defaults have changed across versions;
explicitly configure behavior when correctness depends on it.

### 6.4 Time-based revalidation

``` tsx
const response = await fetch("https://example.com/api/notices", {
  next: { revalidate: 60 },
});
```

This indicates a 60-second revalidation interval in supported Next.js
configurations.

### 6.5 On-demand revalidation

A server-side mutation can invalidate a path after data changes:

``` ts
"use server";

import { revalidatePath } from "next/cache";

export async function publishNotice() {
  // 1. Authenticate and authorize the current user.
  // 2. Validate input.
  // 3. Save the notice in the database.
  revalidatePath("/notices");
}
```

This is a teaching skeleton. Add real validation, authorization, and
persistence before production use.

### 6.6 Cache decision examples

  -----------------------------------------------------------------------
  Data                    Freshness requirement   Possible policy
  ----------------------- ----------------------- -----------------------
  Public department       Low change frequency    Static
  description                                     

  Public notices          Periodic updates        Time-based revalidation

  Student marks           Must be current and     Secure request-time
                          private                 read; do not share
                                                  across users

  Inventory count         Depends on business     Short-lived or uncached
                          rules                   read plus mutation
                                                  invalidation

  Search suggestions      Rapidly changing user   Client fetch with
                          input                   debounce
  -----------------------------------------------------------------------

### 6.7 Common mistakes

1.  Assuming every `fetch` is cached identically in every Next.js
    version.
2.  Caching private user data in a shared cache.
3.  Revalidating the wrong path or tag.
4.  Forgetting to refresh data after a successful mutation.
5.  Treating a cache as a substitute for authorization.

### Student activity

Add a public notices page. Configure a suitable refresh policy. Add a
"publish notice" server-side operation and explain what should be
revalidated.

### Checkpoint --- Lecture 6

-   [ ] Distinguish server and client fetching.
-   [ ] Define cache, freshness, and revalidation.
-   [ ] Compare time-based and on-demand revalidation.
-   [ ] Explain why private data needs careful cache isolation.
-   [ ] Demonstrate a mutation followed by revalidation.

### Unit II practical

**Task:** Create a public course list with a deliberate caching policy
and a private dashboard data example.\
**Submission evidence:** strategy table, code, and a short explanation
of freshness and privacy choices.

------------------------------------------------------------------------

# UNIT III --- API Development, Forms and Server Actions

## Lecture 7 --- Route Handlers, REST APIs, HTTP methods and dynamic handlers

### Learning objectives

-   Explain the purpose of a Route Handler.
-   Build REST-style endpoints.
-   Use HTTP methods and status codes correctly.
-   Read route parameters and request bodies.

### 7.1 What is a Route Handler?

A Route Handler is a server-side function defined in a `route.ts` file
inside `app/`. It uses the Web `Request` and `Response` APIs and exposes
an HTTP endpoint.

Example structure:

``` text
app/
└── api/
    └── courses/
        ├── route.ts           -> /api/courses
        └── [courseId]/
            └── route.ts      -> /api/courses/:courseId
```

A `route.ts` and `page.tsx` cannot define the same route segment at the
same level.

### 7.2 HTTP methods

  Method    Typical meaning                   Example
  --------- --------------------------------- -------------------------
  GET       Read a resource                   List courses
  POST      Create or process                 Create a course
  PUT       Replace a resource                Replace course record
  PATCH     Partially update                  Change course title
  DELETE    Remove a resource                 Delete course
  HEAD      Headers without response body     Check resource metadata
  OPTIONS   Supported communication options   CORS preflight handling

### 7.3 REST mental model

A resource-oriented API uses nouns in URLs and HTTP methods to express
actions.

``` mermaid
flowchart LR
    A[Client] -->|GET /api/courses| B[Course collection]
    A -->|POST /api/courses| B
    A -->|GET /api/courses/cs301| C[Single course]
    A -->|PATCH /api/courses/cs301| C
    A -->|DELETE /api/courses/cs301| C
```

### 7.4 GET endpoint

`app/api/courses/route.ts`:

``` ts
const courses = [
  { id: "cs301", title: "Advanced Web Development", credits: 4 },
  { id: "cs302", title: "Database Systems", credits: 3 },
];

export async function GET() {
  return Response.json({ data: courses });
}
```

Visit `/api/courses` in the browser.

### 7.5 POST endpoint with basic validation

``` ts
type NewCourse = {
  id?: string;
  title?: string;
  credits?: number;
};

export async function POST(request: Request) {
  let body: NewCourse;

  try {
    body = await request.json();
  } catch {
    return Response.json({ error: "Invalid JSON" }, { status: 400 });
  }

  if (
    typeof body.title !== "string" ||
    body.title.trim().length < 3 ||
    typeof body.credits !== "number" ||
    body.credits < 1
  ) {
    return Response.json({ error: "Invalid course data" }, { status: 422 });
  }

  // In a real application, persist through a database/data-access layer.
  const created = {
    id: crypto.randomUUID(),
    title: body.title.trim(),
    credits: body.credits,
  };

  return Response.json({ data: created }, { status: 201 });
}
```

This in-memory example does not persist records between server restarts.
It demonstrates request parsing and validation.

### 7.6 Dynamic Route Handler

`app/api/courses/[courseId]/route.ts`:

``` ts
type Context = {
  params: Promise<{ courseId: string }>;
};

const courses = [
  { id: "cs301", title: "Advanced Web Development" },
];

export async function GET(
  _request: Request,
  { params }: Context
) {
  const { courseId } = await params;
  const course = courses.find((item) => item.id === courseId);

  if (!course) {
    return Response.json({ error: "Course not found" }, { status: 404 });
  }

  return Response.json({ data: course });
}
```

As with page props, current App Router versions use asynchronous
`params`.

### 7.7 Status codes worth knowing

    Code Meaning                 Typical use
  ------ ----------------------- -----------------------------------
     200 OK                      Successful read/update
     201 Created                 Resource created
     204 No Content              Successful operation with no body
     400 Bad Request             Malformed request
     401 Unauthorized            Missing/invalid authentication
     403 Forbidden               Authenticated but not permitted
     404 Not Found               Resource absent
     409 Conflict                State conflict
     422 Unprocessable Content   Input fails semantic validation
     500 Internal Server Error   Unexpected server failure

### 7.8 Request and response handling

A request may contain: - URL and query parameters; - headers; -
cookies; - a body (for example JSON or form data).

Never trust a request body merely because it came from your own UI.
Validate it on the server.

### Student activity

Create: - `GET /api/courses` - `GET /api/courses/[courseId]` -
`POST /api/courses`

Test with browser developer tools, an API client, or `curl`.

``` bash
curl http://localhost:3000/api/courses
```

### Checkpoint --- Lecture 7

-   [ ] Explain Route Handler vs page.
-   [ ] Map HTTP methods to CRUD operations.
-   [ ] Return appropriate status codes.
-   [ ] Parse JSON safely.
-   [ ] Read a dynamic route parameter.

------------------------------------------------------------------------

## Lecture 8 --- Request/response handling, forms and validation

### Learning objectives

-   Build an accessible form.
-   Understand controlled input at a basic level.
-   Validate data on the server.
-   Provide useful success and error feedback.

### 8.1 Form processing lifecycle

``` mermaid
flowchart TD
    A[Student fills form] --> B[Browser submits]
    B --> C[Server receives FormData]
    C --> D[Validate fields]
    D --> E{Valid?}
    E -- No --> F[Return field errors]
    E -- Yes --> G[Authorize user]
    G --> H[Save record]
    H --> I[Return success]
    I --> J[Update UI]
```

### 8.2 Accessible form

`app/contact/page.tsx`:

``` tsx
export default function ContactPage() {
  return (
    <form action="/api/contact" method="post">
      <label htmlFor="name">Name</label>
      <input id="name" name="name" required minLength={2} />

      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" required />

      <label htmlFor="message">Message</label>
      <textarea id="message" name="message" required minLength={10} />

      <button type="submit">Send message</button>
    </form>
  );
}
```

### 8.3 Route Handler for form data

`app/api/contact/route.ts`:

``` ts
export async function POST(request: Request) {
  const formData = await request.formData();

  const name = String(formData.get("name") ?? "").trim();
  const email = String(formData.get("email") ?? "").trim();
  const message = String(formData.get("message") ?? "").trim();

  if (name.length < 2 || !email.includes("@") || message.length < 10) {
    return Response.json(
      { error: "Please provide valid contact details." },
      { status: 422 }
    );
  }

  // Persist or forward the message securely in a real application.
  return Response.json({ message: "Message received." }, { status: 201 });
}
```

A production email/contact form also needs abuse prevention, rate
limiting, safe logging, and robust email validation.

### 8.4 Client-side validation is not enough

Browser validation improves usability. Server validation protects the
application. A user can bypass the browser and send an HTTP request
directly.

**Rule:** validate at every trust boundary, especially on the server.

### 8.5 Validation checklist

-   Required values exist.
-   Strings have sensible length limits.
-   Numeric values are in range.
-   Email/URL formats are checked with suitable validation.
-   Uploaded files are checked by size, type, and content where
    appropriate.
-   User is authenticated and authorized.
-   Error messages do not expose internal details.

### Student activity

Create an assignment-submission form with title, description, and due
date. Reject missing title and descriptions shorter than ten characters.

### Checkpoint --- Lecture 8

-   [ ] Explain `FormData`.
-   [ ] Build a labeled form.
-   [ ] Validate input on the server.
-   [ ] Explain why client-side validation can be bypassed.
-   [ ] Return a useful 422 response.

------------------------------------------------------------------------

## Lecture 9 --- Server Actions, file uploads, mutations and optimistic UI

### Learning objectives

-   Define a Server Action.
-   Process a form using a Server Action.
-   Revalidate affected data after a mutation.
-   Explain optimistic UI and file-upload safety.

### 9.1 What is a Server Action?

A Server Action is an asynchronous server function marked with
`"use server"`. It allows a UI to invoke server-side logic for
operations such as creating an assignment or updating a profile.

It is not a replacement for validation or authorization. Treat every
action as an externally invocable entry point.

### 9.2 A minimal Server Action

`app/assignments/actions.ts`:

``` ts
"use server";

import { revalidatePath } from "next/cache";

export type FormState = {
  message: string;
};

export async function createAssignment(
  _previousState: FormState,
  formData: FormData
): Promise<FormState> {
  const title = String(formData.get("title") ?? "").trim();

  if (title.length < 3) {
    return { message: "Title must contain at least 3 characters." };
  }

  // Production steps:
  // 1. Authenticate the user.
  // 2. Check permission to create assignments.
  // 3. Persist using the data-access layer.
  revalidatePath("/dashboard/assignments");

  return { message: "Assignment created." };
}
```

### 9.3 Connect action to a form

`app/assignments/new-form.tsx`:

``` tsx
"use client";

import { useActionState } from "react";
import {
  createAssignment,
  type FormState,
} from "./actions";

const initialState: FormState = { message: "" };

export function NewAssignmentForm() {
  const [state, formAction, pending] = useActionState(
    createAssignment,
    initialState
  );

  return (
    <form action={formAction}>
      <label htmlFor="title">Assignment title</label>
      <input id="title" name="title" required minLength={3} />
      <button disabled={pending}>
        {pending ? "Saving…" : "Create assignment"}
      </button>
      <p aria-live="polite">{state.message}</p>
    </form>
  );
}
```

React and Next.js APIs can evolve; check the installed React version for
the current `useActionState` signature.

### 9.4 Mutations

A mutation changes data. Examples: - create an assignment; - update a
profile; - delete a course; - mark a notice as read.

A safe mutation sequence:

1.  Authenticate the user.
2.  Validate input.
3.  Authorize the requested operation.
4.  Perform the database transaction.
5.  Revalidate affected paths/tags.
6.  Return a minimal result.

### 9.5 File upload concept

A file upload form uses `multipart/form-data`:

``` tsx
<form action="/api/upload" method="post" encType="multipart/form-data">
  <label htmlFor="document">Choose document</label>
  <input id="document" name="document" type="file" required />
  <button type="submit">Upload</button>
</form>
```

A Route Handler can read the file:

``` ts
export async function POST(request: Request) {
  const formData = await request.formData();
  const file = formData.get("document");

  if (!(file instanceof File)) {
    return Response.json({ error: "File is required" }, { status: 400 });
  }

  const maxBytes = 5 * 1024 * 1024;

  if (file.size > maxBytes) {
    return Response.json({ error: "File exceeds 5 MB" }, { status: 413 });
  }

  const allowedTypes = ["application/pdf"];
  if (!allowedTypes.includes(file.type)) {
    return Response.json({ error: "Only PDF files are accepted" }, { status: 415 });
  }

  // Store using a controlled storage service.
  // Do not trust the original filename or MIME type alone.
  return Response.json({ message: "File accepted for processing" });
}
```

**Upload safety:** enforce size limits, inspect content where feasible,
generate server-side filenames, restrict permissions, scan files when
appropriate, and store outside executable web roots or in a dedicated
object store. MIME type supplied by the client is not proof of file
contents.

### 9.6 Optimistic UI

Optimistic UI updates the interface immediately while the server
operation is pending. If the operation fails, the UI must reconcile or
roll back.

``` mermaid
sequenceDiagram
    participant U as User
    participant UI as Browser UI
    participant S as Server Action
    participant DB as Database
    U->>UI: Click "Mark complete"
    UI->>UI: Show completed state immediately
    UI->>S: Submit mutation
    S->>DB: Update assignment
    alt Success
        DB-->>S: Saved
        S-->>UI: Success
        UI->>UI: Keep optimistic state
    else Failure
        S-->>UI: Error
        UI->>UI: Revert and show message
    end
```

A conceptual client example using React's `useOptimistic`:

``` tsx
"use client";

import { useOptimistic, useTransition } from "react";

type Item = { id: string; done: boolean };

export function AssignmentStatus({
  item,
  saveStatus,
}: {
  item: Item;
  saveStatus: (id: string, done: boolean) => Promise<void>;
}) {
  const [optimisticItem, setOptimisticItem] = useOptimistic(item);
  const [pending, startTransition] = useTransition();

  function toggle() {
    const next = !optimisticItem.done;

    startTransition(async () => {
      setOptimisticItem({ ...optimisticItem, done: next });
      await saveStatus(item.id, next);
    });
  }

  return (
    <button disabled={pending} onClick={toggle}>
      {optimisticItem.done ? "Completed" : "Mark complete"}
    </button>
  );
}
```

In production, catch failures and refresh/reconcile from authoritative
server state. Ensure `saveStatus` performs authentication,
authorization, validation, and persistence.

### Student activity

Create an assignment form with a Server Action. Show pending and success
states. Add a PDF upload validation exercise and document the security
checks required before storing files.

### Checkpoint --- Lecture 9

-   [ ] Explain `"use server"`.
-   [ ] Build a Server Action form.
-   [ ] List the six safe mutation steps.
-   [ ] Explain why file type and filename are untrusted.
-   [ ] Explain optimistic update and rollback.

### Unit III practical

**Task:** Build assignment CRUD endpoints or actions, a validated
submission form, and a file-upload validation endpoint.\
**Submission evidence:** API request/response examples, form
screenshots, validation cases, and a short security note.

------------------------------------------------------------------------

# UNIT IV --- Authentication, Authorization and Database Integration

## Lecture 10 --- Authentication concepts, sessions and protected routes

### Learning objectives

-   Distinguish authentication from authorization.
-   Explain sessions and cookies.
-   Describe secure password handling.
-   Design a protected student dashboard.

### 10.1 Authentication vs authorization

-   **Authentication:** Who are you?
-   **Authorization:** What are you allowed to do?

Example: - A student signs in successfully --- authentication. - The
student can view their own submissions but cannot edit another student's
marks --- authorization.

``` mermaid
flowchart TD
    A[User requests dashboard] --> B[Verify session]
    B --> C{Valid identity?}
    C -- No --> D[Sign-in required]
    C -- Yes --> E[Check permission]
    E --> F{Allowed?}
    F -- No --> G[403 Forbidden]
    F -- Yes --> H[Return permitted data]
```

### 10.2 Password storage

Never store plaintext passwords. Use a well-established password hashing
algorithm/library designed for password storage, with appropriate
parameters and unique salts. Do not invent your own cryptographic
scheme.

Password lifecycle: 1. User submits password over HTTPS. 2. Server
validates the input. 3. Server hashes the password using a
password-hashing library. 4. Store the hash, not the original password.
5. During sign-in, verify the submitted password against the stored
hash.

### 10.3 Session concepts

A session represents an authenticated user's ongoing interaction. Common
approaches: - server-side session record with an opaque session
identifier in a cookie; - signed or encrypted token in a cookie, with
careful expiry and revocation design.

A secure session cookie commonly uses: - `HttpOnly` to prevent
JavaScript access; - `Secure` in HTTPS production; - `SameSite`
appropriate to the application's cross-site needs; - a sensible
expiry; - narrow path/domain scope.

### 10.4 Cookie illustration

``` ts
import { cookies } from "next/headers";

export async function exampleSetSessionCookie(sessionId: string) {
  const cookieStore = await cookies();

  cookieStore.set("session", sessionId, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 7,
  });
}
```

This is only a cookie-setting illustration. A real implementation must
generate unpredictable session IDs, persist and verify sessions,
rotate/revoke them, and protect login/logout flows.

### 10.5 Authentication implementation choice

For a production system, prefer a maintained authentication solution
that fits the application's requirements. Avoid building a complete
identity system from a classroom snippet. The framework documentation's
authentication guide discusses session management, data access layers,
and authorization patterns.

### 10.6 Protect data, not only pages

Hiding a dashboard link is not security. A user may call an endpoint
directly. Check authorization in the server-side data-access or mutation
layer for every protected operation.

### Student activity

Draw the login flow and label where password verification, session
creation, cookie setting, and permission checks occur.

### Checkpoint --- Lecture 10

-   [ ] Distinguish authentication and authorization.
-   [ ] Explain a session cookie.
-   [ ] Explain why passwords are hashed.
-   [ ] Name important cookie security attributes.
-   [ ] Explain why hiding a link is not access control.

------------------------------------------------------------------------

## Lecture 11 --- Protected routes, authorization and role-based access control

### Learning objectives

-   Protect routes and server operations.
-   Model roles and permissions.
-   Compare optimistic and secure authorization checks.
-   Understand the purpose and limitations of Proxy.

### 11.1 Role-based access control (RBAC)

Example roles:

  -----------------------------------------------------------------------
  Role          View courses         Submit         Create   Manage users
                                 assignment     assignment 
  ----------- -------------- -------------- -------------- --------------
  Visitor                Yes             No             No             No

  Student                Yes       Own work             No             No

  Faculty                Yes             No            Yes             No

  Admin                  Yes   As permitted            Yes            Yes
  -----------------------------------------------------------------------

Roles should map to permissions, not become scattered string checks
throughout the codebase.

### 11.2 Centralize authorization

`lib/permissions.ts`:

``` ts
export type Role = "STUDENT" | "FACULTY" | "ADMIN";

const permissions: Record<Role, string[]> = {
  STUDENT: ["course:read", "assignment:submit"],
  FACULTY: ["course:read", "assignment:create", "submission:review"],
  ADMIN: ["course:read", "assignment:create", "submission:review", "user:manage"],
};

export function hasPermission(role: Role, permission: string) {
  return permissions[role]?.includes(permission) ?? false;
}
```

Example use in server-side logic:

``` ts
import { hasPermission, type Role } from "@/lib/permissions";

export function assertCanCreateAssignment(role: Role) {
  if (!hasPermission(role, "assignment:create")) {
    throw new Error("Forbidden");
  }
}
```

In a real application, obtain the role from a verified session and
return a suitable HTTP response rather than trusting a role sent by the
browser.

### 11.3 Optimistic vs secure checks

-   **Optimistic check:** quick check using session/cookie information,
    useful for navigation and early redirects.
-   **Secure check:** authoritative check close to the data source,
    using trusted session and permission data.

Use both where appropriate. The secure check must guard sensitive data
and mutations.

### 11.4 Proxy (Next.js 16) / Middleware in older versions

Proxy runs before a request is completed and can redirect, rewrite, or
modify headers. In Next.js 16, Middleware was renamed Proxy. Proxy is
useful for optimistic routing decisions, but it is **not** a replacement
for session management or secure authorization.

Example `proxy.ts` (version-specific):

``` ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session")?.value;
  const isDashboard = request.nextUrl.pathname.startsWith("/dashboard");

  if (isDashboard && !session) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This example checks only whether a cookie exists. It does **not** prove
that the session is valid. Verify the session and permissions in the
server-side data-access layer and protected actions. Do not use Proxy
for slow database work or as the only security barrier.

### 11.5 Authorization at the data boundary

``` mermaid
flowchart TD
    A[Request] --> B[Proxy: optional optimistic redirect]
    B --> C[Page / Route Handler / Server Action]
    C --> D[Verify session]
    D --> E[Load resource]
    E --> F[Check ownership or permission]
    F --> G{Allowed?}
    G -- No --> H[Reject]
    G -- Yes --> I[Return or mutate data]
```

### 11.6 Common security errors

-   trusting a user ID or role from a form field;
-   protecting the page but not the API;
-   checking only for cookie presence;
-   returning all records and filtering in the browser;
-   allowing a student to alter another student's record ID;
-   logging tokens or passwords.

### Student activity

Implement a permission matrix for Student, Faculty, and Admin. Write a
server-side guard for `assignment:create` and explain why the UI should
not be the only guard.

### Checkpoint --- Lecture 11

-   [ ] Define RBAC.
-   [ ] Explain optimistic vs secure checks.
-   [ ] Describe Proxy's purpose and limitations.
-   [ ] Demonstrate authorization for an operation.
-   [ ] Explain resource ownership checks.

------------------------------------------------------------------------

## Lecture 12 --- ORM basics, database connectivity, CRUD, validation and environment variables

### Learning objectives

-   Explain ORM and relational database concepts.
-   Connect an application to a database securely.
-   Perform CRUD operations.
-   Validate data and configure environment variables.

### 12.1 What is an ORM?

An Object-Relational Mapper maps application objects to relational
database tables. It helps developers work with models and queries while
still requiring an understanding of tables, keys, relations,
constraints, and transactions.

Example conceptual mapping:

  Application model       Database concept
  ----------------------- -----------------------------------
  `Student`               `Student` table
  `student.id`            Primary key
  `student.email`         Column with uniqueness constraint
  `student.assignments`   Relation
  `create()`              INSERT
  `findMany()`            SELECT
  `update()`              UPDATE
  `delete()`              DELETE

Possible ORM choices include Prisma, Drizzle, and other maintained
tools. The exact setup differs by ORM and database.

### 12.2 Data model example

A simplified relational design:

``` mermaid
erDiagram
    STUDENT ||--o{ SUBMISSION : creates
    COURSE ||--o{ ASSIGNMENT : contains
    ASSIGNMENT ||--o{ SUBMISSION : receives
    STUDENT {
        string id PK
        string name
        string email UK
    }
    COURSE {
        string id PK
        string title
    }
    ASSIGNMENT {
        string id PK
        string courseId FK
        string title
    }
    SUBMISSION {
        string id PK
        string studentId FK
        string assignmentId FK
        string fileUrl
    }
```

### 12.3 Example schema (Prisma-style illustration)

`prisma/schema.prisma`:

``` prisma
model Student {
  id          String       @id @default(cuid())
  name        String
  email       String       @unique
  submissions Submission[]
}

model Course {
  id          String       @id @default(cuid())
  title       String
  assignments Assignment[]
}

model Assignment {
  id        String       @id @default(cuid())
  title     String
  courseId  String
  course    Course       @relation(fields: [courseId], references: [id])
  submissions Submission[]
}

model Submission {
  id           String     @id @default(cuid())
  studentId    String
  assignmentId String
  fileUrl      String?
  student      Student    @relation(fields: [studentId], references: [id])
  assignment   Assignment @relation(fields: [assignmentId], references: [id])
  createdAt    DateTime   @default(now())
}
```

This is a schema illustration. Follow the current Prisma documentation
for generator/provider configuration, migrations, and client setup for
the selected version.

### 12.4 CRUD explained

  Operation   SQL idea   Application purpose
  ----------- ---------- ---------------------
  Create      INSERT     Add a course
  Read        SELECT     List courses
  Update      UPDATE     Edit course title
  Delete      DELETE     Remove a course

### 12.5 ORM service example

The following shows the shape of a data-access function after a Prisma
client has been configured:

``` ts
// lib/course-service.ts
import { prisma } from "@/lib/prisma";

export async function listCourses() {
  return prisma.course.findMany({
    orderBy: { title: "asc" },
    select: { id: true, title: true },
  });
}

export async function createCourse(title: string) {
  return prisma.course.create({
    data: { title },
    select: { id: true, title: true },
  });
}
```

The `prisma` client singleton and database environment configuration
must be created according to the ORM's current installation guide.

### 12.6 Keep a data-access layer

A Data Access Layer (DAL) centralizes: - database queries; - session
verification where appropriate; - authorization checks; - data shaping
and DTOs.

This prevents every page from inventing its own security and query
logic.

### 12.7 Environment variables

`.env.local`:

``` env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/campushub"
```

Read on the server:

``` ts
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not configured");
}
```

Rules: - Never commit `.env.local`. - Never prefix secrets with
`NEXT_PUBLIC_`. - `NEXT_PUBLIC_` variables are intended for values
exposed to browser code. - Use different credentials for development,
staging, and production. - Rotate credentials if they are accidentally
exposed.

### 12.8 Validation and constraints

Use both application validation and database constraints: - required
fields; - unique email; - foreign keys; - length/range checks; -
transaction boundaries; - ownership checks.

The database is the final authority for data integrity.

### Student activity

Design the Course, Assignment, Student, and Submission tables. Identify
primary keys, foreign keys, and a uniqueness constraint. Implement a
read query and create query with the chosen ORM.

### Checkpoint --- Lecture 12

-   [ ] Define ORM.
-   [ ] Draw a simple entity relationship diagram.
-   [ ] Explain primary and foreign keys.
-   [ ] Demonstrate CRUD mapping.
-   [ ] Explain why secrets must not use `NEXT_PUBLIC_`.
-   [ ] Describe the purpose of a DAL.

### Unit IV practical

**Task:** Add a database-backed course and assignment model. Implement
protected reads and a faculty-only create operation.\
**Submission evidence:** ER diagram, schema/migration, CRUD code, and
role/permission tests.

------------------------------------------------------------------------

# UNIT V --- Performance, SEO and Deployment

## Lecture 13 --- Image optimization, Metadata API, code splitting and lazy loading

### Learning objectives

-   Explain why image and JavaScript size affect performance.
-   Use the Next.js Image component.
-   Add metadata.
-   Apply lazy loading and code splitting.

### 13.1 Performance fundamentals

A fast site aims to: - send less JavaScript; - deliver appropriately
sized images; - avoid unnecessary network requests; - render useful
content quickly; - minimize layout shifts; - keep interactions
responsive.

### 13.2 Image optimization with `next/image`

``` tsx
import Image from "next/image";

export function CourseCard() {
  return (
    <article>
      <Image
        src="/images/web-development.jpg"
        alt="Student working on a web development project"
        width={640}
        height={360}
      />
      <h2>Advanced Web Development</h2>
    </article>
  );
}
```

Put local image assets in `public/images/`. Use meaningful alternative
text when the image conveys information. Decorative images should have
an empty `alt`.

For remote images, configure allowed image hosts using the current
`next.config` image configuration. Do not allow arbitrary remote sources
without a reason.

### 13.3 Metadata API

Static metadata:

``` tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Courses | CampusHub",
  description: "Explore courses offered through CampusHub.",
};
```

Dynamic metadata:

``` tsx
import type { Metadata } from "next";

type Props = {
  params: Promise<{ courseId: string }>;
};

export async function generateMetadata(
  { params }: Props
): Promise<Metadata> {
  const { courseId } = await params;

  return {
    title: `Course ${courseId} | CampusHub`,
    description: `Details and resources for course ${courseId}.`,
  };
}

export default async function CoursePage({ params }: Props) {
  const { courseId } = await params;
  return <h1>Course {courseId}</h1>;
}
```

Metadata helps browsers and search engines understand a page. It does
not guarantee a particular search ranking.

### 13.4 Code splitting

Code splitting divides JavaScript into smaller chunks so users do not
need to download all code up front. Next.js performs route-level
splitting, and developers can defer heavy client components when
appropriate.

### 13.5 Lazy loading a component

``` tsx
"use client";

import dynamic from "next/dynamic";

const AnalyticsPanel = dynamic(
  () => import("./analytics-panel"),
  {
    loading: () => <p>Loading analytics…</p>,
  }
);

export function DashboardAnalytics() {
  return <AnalyticsPanel />;
}
```

Use dynamic loading when a component is heavy or not needed immediately.
Do not lazy-load every small component; unnecessary splitting can add
complexity and delay.

### 13.6 Lazy loading images

The Image component supports lazy loading behavior for images that are
not prioritized. Use priority/loading controls according to the current
version and actual page layout; do not prioritize every image.

### 13.7 Performance investigation loop

``` mermaid
flowchart TD
    A[Measure baseline] --> B[Find bottleneck]
    B --> C{Image, JS, data, or layout?}
    C --> D[Optimize relevant resource]
    D --> E[Build and test]
    E --> F[Measure again]
    F --> G{Improved?}
    G -- Yes --> H[Document result]
    G -- No --> B
```

### Student activity

Add an optimized course thumbnail, page metadata, and a dynamically
loaded analytics panel. Compare the build output and browser network
panel before and after.

### Checkpoint --- Lecture 13

-   [ ] Explain why image dimensions matter.
-   [ ] Use `next/image`.
-   [ ] Add static and dynamic metadata.
-   [ ] Explain code splitting.
-   [ ] Demonstrate dynamic import with a loading fallback.

------------------------------------------------------------------------

## Lecture 14 --- SEO fundamentals and performance monitoring

### Learning objectives

-   Understand technical SEO basics.
-   Use meaningful page metadata and semantic HTML.
-   Understand Core Web Vitals at a conceptual level.
-   Measure rather than guess.

### 14.1 SEO fundamentals

Search engines need to discover, crawl, understand, and potentially
index pages. Helpful foundations: - descriptive page titles; - concise
page descriptions; - meaningful headings; - semantic HTML; - crawlable
internal links; - canonical URLs where appropriate; - sitemap and robots
configuration; - useful, original content; - accessible images and clear
navigation.

Do not use keyword stuffing or duplicate titles across every page.

### 14.2 Semantic structure

Prefer:

``` tsx
export default function CoursePage() {
  return (
    <main>
      <article>
        <header>
          <h1>Advanced Web Development</h1>
          <p>Course overview and learning outcomes.</p>
        </header>
        <section aria-labelledby="outcomes">
          <h2 id="outcomes">Learning outcomes</h2>
          <ul>
            <li>Build accessible interfaces.</li>
            <li>Understand server rendering.</li>
          </ul>
        </section>
      </article>
    </main>
  );
}
```

Use headings in a logical hierarchy. A heading is not merely large text;
it communicates document structure.

### 14.3 Core Web Vitals

  -----------------------------------------------------------------------
  Metric                  What it indicates       Improvement direction
  ----------------------- ----------------------- -----------------------
  LCP --- Largest         Loading performance     Optimize main content,
  Contentful Paint                                server response, and
                                                  images

  INP --- Interaction to  Interaction             Reduce long tasks and
  Next Paint              responsiveness          expensive event work

  CLS --- Cumulative      Visual stability        Reserve image/ad
  Layout Shift                                    dimensions and avoid
                                                  late layout shifts
  -----------------------------------------------------------------------

Use current thresholds from the official Web Vitals documentation;
thresholds can be updated.

### 14.4 Monitoring loop

1.  Measure real or lab performance.
2.  Identify the slow route or interaction.
3.  Inspect images, JavaScript, database queries, and network latency.
4.  Make one targeted change.
5.  Measure again.
6.  Record the result.

### 14.5 SEO metadata example

``` tsx
export const metadata = {
  title: "Advanced Web Development | CampusHub",
  description:
    "Explore course information, learning outcomes, and resources.",
  openGraph: {
    title: "Advanced Web Development",
    description: "Course information and learning resources.",
    type: "website",
  },
};
```

### 14.6 Sitemap and robots

Next.js supports metadata file conventions such as `sitemap.ts` and
`robots.ts`. A simple sitemap illustration:

``` ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: "https://campushub.example.edu",
      lastModified: new Date(),
    },
    {
      url: "https://campushub.example.edu/courses",
      lastModified: new Date(),
    },
  ];
}
```

Replace the example domain with the deployed canonical domain. Do not
publish private dashboard routes in a public sitemap.

### Student activity

Audit three pages for title, description, heading structure, internal
links, image alt text, and mobile layout. Propose one measurable
performance improvement.

### Checkpoint --- Lecture 14

-   [ ] Explain title and description metadata.
-   [ ] Use semantic HTML.
-   [ ] Define LCP, INP, and CLS.
-   [ ] Explain sitemap and robots.
-   [ ] Describe a measure--optimize--measure workflow.

------------------------------------------------------------------------

## Lecture 15 --- Production build, environment configuration, deployment platforms, monitoring and error logging

### Learning objectives

-   Prepare an application for production.
-   Configure environment variables safely.
-   Understand deployment stages.
-   Monitor failures and performance after release.

### 15.1 Development vs production

  Development                   Production
  ----------------------------- -----------------------------------
  Fast feedback and debugging   Optimized build
  Local environment             Hosted environment
  Test data may be used         Real data and stricter controls
  Verbose diagnostics           Controlled logging and monitoring
  Local secrets                 Managed deployment secrets

### 15.2 Production workflow

``` mermaid
flowchart TD
    A[Commit code] --> B[Run tests and lint]
    B --> C[Build application]
    C --> D{Build successful?}
    D -- No --> E[Fix and rerun]
    E --> B
    D -- Yes --> F[Deploy preview]
    F --> G[Smoke tests]
    G --> H[Production deployment]
    H --> I[Monitor logs and metrics]
    I --> J[Rollback or fix if needed]
```

### 15.3 Build locally

``` bash
npm run build
npm run start
```

Check: - all routes compile; - environment variables exist; - database
connectivity works; - image hosts are configured; - no secret is exposed
in client bundles; - production navigation and forms work.

### 15.4 Environment configuration

Example environments:

``` text
Development:
  DATABASE_URL -> local development database

Staging:
  DATABASE_URL -> staging database

Production:
  DATABASE_URL -> production database
```

Use the deployment platform's environment-variable manager. Do not
upload `.env.local` to a public repository.

### 15.5 Deployment platforms

Common hosting options include: - Vercel, with integrated Next.js
deployment workflows; - a Node.js server or container platform; - a
cloud platform configured for the chosen Next.js runtime and features.

Choose based on organizational policy, data residency, cost,
observability, runtime compatibility, and operational capability. Verify
that the selected platform supports the features used by the
application.

### 15.6 Error logging

Useful logs include: - timestamp; - request or correlation ID; - route
or operation; - safe error category; - relevant non-sensitive context.

Do not log: - passwords; - session tokens; - full payment details; -
sensitive personal data; - secret environment variables.

A simple server-side log illustration:

``` ts
try {
  // Perform server operation.
} catch (error) {
  console.error("Course operation failed", {
    message: error instanceof Error ? error.message : "Unknown error",
  });

  throw new Error("Unable to complete the operation");
}
```

In production, use a structured logging and monitoring service, with
access controls and retention policies.

### 15.7 Smoke-test checklist

-   [ ] Home page loads.
-   [ ] Course list and course detail load.
-   [ ] Login and logout work.
-   [ ] Protected routes reject unauthenticated requests.
-   [ ] Students cannot access faculty-only actions.
-   [ ] Form validation works.
-   [ ] Upload limits are enforced.
-   [ ] Database reads and writes work.
-   [ ] No secret is visible in client assets.
-   [ ] Logs contain useful diagnostics without sensitive data.

### Student activity

Create a production build, deploy a preview, run smoke tests, and write
a short release note. Intentionally cause a safe test error and locate
its server log.

### Checkpoint --- Lecture 15

-   [ ] Explain build vs runtime.
-   [ ] Configure environment variables safely.
-   [ ] Describe a deployment pipeline.
-   [ ] List smoke tests.
-   [ ] Explain useful and unsafe log content.

### Unit V practical

**Task:** Optimize a course page, add metadata and sitemap, create a
production build, deploy a preview, and document test results.\
**Submission evidence:** before/after measurements, metadata
screenshots, deployment URL, and smoke-test checklist.

------------------------------------------------------------------------

# UNIT VI --- Advanced Next.js Features and Industry Practices

## Lecture 16 --- Parallel Routes and Intercepting Routes

### Learning objectives

-   Explain parallel route slots.
-   Build a dashboard with independently rendered sections.
-   Explain intercepting routes and modal navigation.
-   Understand hard navigation vs soft navigation behavior.

### 16.1 Parallel Routes

Parallel Routes allow multiple route segments to render within the same
layout. They are useful for dashboards with independent sections.

Example structure:

``` text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @analytics/
    │   ├── page.tsx
    │   └── default.tsx
    └── @activity/
        ├── page.tsx
        └── default.tsx
```

`app/dashboard/layout.tsx`:

``` tsx
export default function DashboardLayout({
  children,
  analytics,
  activity,
}: {
  children: React.ReactNode;
  analytics: React.ReactNode;
  activity: React.ReactNode;
}) {
  return (
    <main>
      <h1>Student dashboard</h1>
      <section>{children}</section>
      <div className="dashboard-grid">
        <section>{analytics}</section>
        <section>{activity}</section>
      </div>
    </main>
  );
}
```

`app/dashboard/@analytics/page.tsx`:

``` tsx
export default function AnalyticsSlot() {
  return <section><h2>Progress</h2><p>Course completion: 70%</p></section>;
}
```

`app/dashboard/@activity/page.tsx`:

``` tsx
export default function ActivitySlot() {
  return <section><h2>Recent activity</h2><p>Two assignments updated.</p></section>;
}
```

`default.tsx` files provide fallback UI when a slot does not have a
matching active state during certain navigation scenarios.

### 16.2 Parallel route illustration

``` mermaid
flowchart TD
    A[Dashboard layout] --> B[children: overview]
    A --> C[@analytics slot]
    A --> D[@activity slot]
    B --> E[Combined dashboard]
    C --> E
    D --> E
```

### 16.3 Intercepting Routes

Intercepting Routes allow a route to display in the context of the
current layout during client-side navigation. A common example is
opening a photo in a modal while preserving the feed behind it.

Possible conventions: - `(.)` --- same route segment level; - `(..)` ---
one level up; - `(..)(..)` --- two levels up; - `(...)` --- from the
root app directory.

The notation counts route segments, not arbitrary filesystem folders.

### 16.4 Photo modal concept

``` text
app/
└── feed/
    ├── page.tsx
    ├── photo/
    │   └── [id]/
    │       └── page.tsx
    └── (.)photo/
        └── [id]/
            └── page.tsx
```

The regular `photo/[id]/page.tsx` provides the full-page photo route.
The intercepted route provides the modal presentation for soft
navigation from the feed. A production implementation also needs a
suitable modal component and close navigation.

### 16.5 Interaction behavior

``` mermaid
flowchart TD
    A[Feed page] --> B[Click photo link]
    B --> C{Navigation type}
    C -- Soft client navigation --> D[Intercept route: modal over feed]
    C -- Direct URL / refresh --> E[Full photo page]
    D --> F[Close modal and return to feed]
```

### Student activity

Design a dashboard with two parallel slots. Then sketch a photo-feed
flow where a clicked photo opens as a modal but remains directly
addressable.

### Checkpoint --- Lecture 16

-   [ ] Explain named slots such as `@analytics`.
-   [ ] Explain how slot props reach a layout.
-   [ ] Define Intercepting Routes.
-   [ ] Distinguish soft navigation from direct URL navigation.
-   [ ] Explain the role of `default.tsx`.

------------------------------------------------------------------------

## Lecture 17 --- Proxy, Edge Runtime and Internationalization

### Learning objectives

-   Explain Proxy and its common uses.
-   Understand runtime constraints.
-   Design locale-aware routes.
-   Explain internationalization vs localization.

### 17.1 Proxy

Proxy runs before a request is completed. It can: - redirect a
request; - rewrite a URL; - modify request or response headers; -
perform lightweight request-based routing decisions.

In Next.js 16, the convention is `proxy.ts`. Earlier versions used
`middleware.ts`.

Example: redirect a user who has no session cookie away from a
dashboard:

``` ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session")?.value;

  if (!session && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This is an optimistic routing example, not proof of authentication. The
actual session must be verified and permissions checked close to
protected data and mutations.

### 17.2 Edge Runtime

An edge runtime executes code in a distributed environment closer to
users. It can reduce latency for suitable lightweight request
processing. It has a more limited API surface than the full Node.js
runtime.

Consider: - supported Web APIs; - package compatibility; - database
connectivity constraints; - execution duration and platform limits; -
whether the code needs Node-specific modules.

Do not assume every Node.js package works in an edge environment.

### 17.3 Runtime comparison

  -----------------------------------------------------------------------
  Node.js runtime                     Edge runtime
  ----------------------------------- -----------------------------------
  Broad Node API compatibility        More limited API set

  Suitable for many database/ORM      Suitable for compatible lightweight
  workloads                           request work

  Common default for server rendering Platform/framework-dependent use

  Package compatibility often broader Verify package compatibility
  -----------------------------------------------------------------------

The exact runtime support depends on Next.js version, deployment
adapter, and platform.

### 17.4 Internationalization vs localization

-   **Internationalization (i18n):** designing an application to support
    multiple languages and regional formats.
-   **Localization (l10n):** adapting content for a particular
    language/region.

Examples: - English: `Welcome` - Hindi: `स्वागत है` - Punjabi: `ਜੀ ਆਇਆਂ ਨੂੰ`

Also localize: - date formats; - number formats; - currencies; - plural
rules; - directionality (LTR/RTL); - translated URLs where required.

### 17.5 Locale-based route structure

``` text
app/
└── [lang]/
    ├── layout.tsx
    ├── page.tsx
    └── courses/
        └── page.tsx
```

A minimal page:

``` tsx
const messages = {
  en: { title: "Welcome to CampusHub" },
  hi: { title: "CampusHub में आपका स्वागत है" },
  pa: { title: "CampusHub ਵਿੱਚ ਜੀ ਆਇਆਂ ਨੂੰ" },
};

type Lang = keyof typeof messages;

export default async function Home({
  params,
}: {
  params: Promise<{ lang: string }>;
}) {
  const { lang } = await params;
  const locale: Lang = lang in messages ? (lang as Lang) : "en";

  return <h1>{messages[locale].title}</h1>;
}
```

This is a small illustration, not a complete translation architecture.
Production applications should use a robust message catalog and locale
negotiation strategy.

### 17.6 Locale formatting

Use the internationalization APIs built into JavaScript:

``` ts
const date = new Date("2026-12-22T10:00:00Z");

console.log(
  new Intl.DateTimeFormat("en-IN", {
    dateStyle: "long",
    timeStyle: "short",
  }).format(date)
);
```

### Student activity

Add `/en/courses`, `/hi/courses`, and `/pa/courses` route examples.
Translate one heading and format the same date for two locales. Explain
what should happen for an unsupported locale.

### Checkpoint --- Lecture 17

-   [ ] State three things Proxy can do.
-   [ ] Explain why Proxy is not the full authorization layer.
-   [ ] Compare Node and Edge runtime constraints.
-   [ ] Define i18n and localization.
-   [ ] Format a date with `Intl.DateTimeFormat`.

------------------------------------------------------------------------

## Lecture 18 --- Project architecture, component organization, security best practices and testing overview

### Learning objectives

-   Organize a maintainable Next.js application.
-   Apply security principles across the request lifecycle.
-   Understand unit, integration, and end-to-end testing.
-   Prepare an industry-style project handover.

### 18.1 Suggested project architecture

``` text
campushub/
├── app/
│   ├── (public)/
│   │   ├── page.tsx
│   │   └── courses/
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   ├── dashboard/
│   │   ├── layout.tsx
│   │   └── assignments/
│   └── api/
├── components/
│   ├── ui/
│   ├── forms/
│   └── navigation/
├── features/
│   ├── courses/
│   │   ├── components/
│   │   ├── actions.ts
│   │   └── schemas.ts
│   └── assignments/
├── lib/
│   ├── auth/
│   ├── db/
│   ├── permissions.ts
│   └── validation/
├── tests/
├── public/
└── package.json
```

This is one reasonable organization, not a mandatory framework
convention. Use route groups such as `(public)` to organize routes
without changing the URL.

### 18.2 Separation of concerns

``` mermaid
flowchart TD
    A[Page / UI] --> B[Action or Route Handler]
    B --> C[Validation]
    C --> D[Authentication]
    D --> E[Authorization]
    E --> F[Service / Data Access Layer]
    F --> G[Database or external service]
    G --> F
    F --> H[DTO / safe result]
    H --> A
```

Benefits: - UI does not contain database logic. - validation is
reusable; - authorization can be reviewed centrally; - database changes
have a smaller impact; - tests can target individual layers.

### 18.3 Security checklist

**Identity and access** - \[ \] Use a maintained authentication
approach. - \[ \] Store passwords using a suitable password hashing
algorithm. - \[ \] Protect sessions and set secure cookie attributes. -
\[ \] Verify permissions on the server. - \[ \] Check record ownership
for user-specific resources.

**Input and output** - \[ \] Validate every untrusted input on the
server. - \[ \] Use parameterized ORM/database queries. - \[ \] Escape
or safely render user-generated content. - \[ \] Restrict uploads by
size and verified content. - \[ \] Avoid returning unnecessary personal
data.

**Secrets and operations** - \[ \] Keep secrets out of source control
and client bundles. - \[ \] Use HTTPS in production. - \[ \] Apply rate
limiting to sensitive endpoints. - \[ \] Avoid logging credentials,
tokens, and private records. - \[ \] Keep dependencies updated and
review advisories.

### 18.4 Testing overview

  -----------------------------------------------------------------------
  Test type               What it tests           Example
  ----------------------- ----------------------- -----------------------
  Unit                    Small isolated          `hasPermission()`
                          function/component      

  Integration             Several modules working Route Handler +
                          together                database

  End-to-end (E2E)        Complete user journey   Student signs in and
                          in a browser            submits work

  Accessibility           Keyboard and assistive  Form labels and focus
                          technology behavior     order

  Performance             Speed and resource use  Course page load
                                                  metrics
  -----------------------------------------------------------------------

### 18.5 Unit test example (Vitest-style)

`lib/permissions.test.ts`:

``` ts
import { describe, expect, it } from "vitest";
import { hasPermission } from "./permissions";

describe("hasPermission", () => {
  it("allows faculty to create assignments", () => {
    expect(hasPermission("FACULTY", "assignment:create")).toBe(true);
  });

  it("does not allow students to create assignments", () => {
    expect(hasPermission("STUDENT", "assignment:create")).toBe(false);
  });
});
```

Install and configure Vitest and its TypeScript/React integration
according to its current guide before running this example.

### 18.6 End-to-end test concept (Playwright-style)

``` ts
import { test, expect } from "@playwright/test";

test("course catalogue is visible", async ({ page }) => {
  await page.goto("/courses");
  await expect(
    page.getByRole("heading", { name: "Course catalogue" })
  ).toBeVisible();
});
```

Install and configure Playwright before using the test.

### 18.7 Testing pyramid

``` mermaid
flowchart TD
    A[E2E tests: fewer, full user journeys]
    B[Integration tests: API + database + services]
    C[Unit tests: many small fast tests]
    C --> B
    B --> A
```

A practical test plan for CampusHub: 1. Unit-test permission and
validation functions. 2. Integration-test course and assignment
operations. 3. E2E-test public browsing, login, protected dashboard, and
assignment submission. 4. Test keyboard navigation and form error
announcements. 5. Run a production build before release.

### Student activity

Create a project architecture diagram. Write two unit tests for
permissions and one E2E test for the course catalogue. Perform a
security review using the checklist.

### Checkpoint --- Lecture 18

-   [ ] Explain route groups and feature-based organization.
-   [ ] Draw the UI-to-database request flow.
-   [ ] Identify at least eight security controls.
-   [ ] Distinguish unit, integration, and E2E testing.
-   [ ] Write and run one test at each appropriate level.

### Unit VI practical

**Task:** Refactor CampusHub into clear feature modules, add a parallel
dashboard section or locale-aware route, apply authorization checks, and
create tests.\
**Submission evidence:** architecture diagram, test report, security
checklist, and demonstration.

------------------------------------------------------------------------

# Consolidation: Complete CampusHub build sequence

Use this as the course-long practical. Students should commit their work
after each milestone.

  -------------------------------------------------------------------------
  Milestone               Units                   Deliverable
  ----------------------- ----------------------- -------------------------
  1\. Project shell       I                       Root layout, home page,
                                                  course catalogue

  2\. Routing             I                       Dynamic course page,
                                                  dashboard layout,
                                                  loading/error/not-found

  3\. Rendering and data  II                      Server data fetch, client
                                                  filter, caching policy

  4\. APIs and forms      III                     Route Handlers, validated
                                                  form, Server Action

  5\. Identity and        IV                      Database schema, session
  database                                        flow, roles and protected
                                                  data

  6\. Production quality  V                       Image optimization,
                                                  metadata, deployment and
                                                  monitoring

  7\. Advanced            VI                      Parallel/intercepting
  architecture                                    route or i18n, tests and
                                                  security review
  -------------------------------------------------------------------------

## Suggested final project specification

**Project title:** CampusHub --- University Learning Portal

### Minimum functional requirements

1.  Public home page and course catalogue.
2.  Dynamic course detail pages.
3.  Student login/session flow using a maintained authentication
    approach.
4.  Protected student dashboard.
5.  Faculty-only assignment creation.
6.  Student assignment submission with server validation.
7.  Database-backed course and assignment records.
8.  Useful loading, error, empty, and not-found states.
9.  Metadata and optimized images.
10. Production deployment with environment variables managed securely.
11. Tests for permissions, validation, and a complete user journey.

### Suggested evaluation rubric

  Criterion                                        Weight
  -------------------------------------------- ----------
  Routing, layouts and UI structure                   15%
  Rendering and data fetching decisions               15%
  APIs, forms and validation                          15%
  Authentication, authorization and database          20%
  Performance, SEO and deployment                     15%
  Advanced feature and architecture                   10%
  Testing, documentation and demonstration            10%
  **Total**                                      **100%**

------------------------------------------------------------------------

# Quick revision sheet

## Important terms

  -----------------------------------------------------------------------
  Term                                One-line meaning
  ----------------------------------- -----------------------------------
  App Router                          File-system router based on the
                                      `app` directory

  Server Component                    Component rendered in the server
                                      environment by default

  Client Component                    Component that can use client-side
                                      state, effects and event handlers

  SSR                                 Generate page output at request
                                      time

  SSG                                 Generate page output ahead of
                                      requests, commonly at build time

  ISR                                 Refresh statically generated output
                                      through revalidation

  CSR                                 Fetch/render data in the browser

  Route Handler                       Server-side HTTP handler in a
                                      `route.ts` file

  Server Action                       Server function invoked by the
                                      application, commonly for mutations

  ORM                                 Maps application models to
                                      relational data

  Authentication                      Verify identity

  Authorization                       Verify permissions

  Proxy                               Request interception/routing layer
                                      (Next.js 16 naming)

  DAL                                 Centralized data-access and
                                      security logic

  Revalidation                        Refresh or invalidate cached data

  Optimistic UI                       Show an expected result before
                                      server confirmation
  -----------------------------------------------------------------------

## Common viva questions

1.  What problem does Next.js solve on top of React?
2.  What is the App Router?
3.  What is the difference between `page.tsx` and `layout.tsx`?
4.  How does `[id]` create a dynamic route?
5.  Why is `Link` preferred for internal navigation?
6.  What is the difference between Server and Client Components?
7.  Compare SSR, SSG, ISR, and CSR.
8.  When should data be fetched on the server?
9.  What is caching and why is revalidation needed?
10. What is a Route Handler?
11. Explain GET, POST, PATCH, and DELETE.
12. Why must server-side validation be performed?
13. What is a Server Action?
14. Explain optimistic UI.
15. Why should passwords never be stored in plaintext?
16. Distinguish authentication from authorization.
17. Why is checking for a cookie in Proxy not sufficient security?
18. What is an ORM?
19. What is the purpose of environment variables?
20. How does `next/image` help?
21. What is metadata used for?
22. Explain code splitting and lazy loading.
23. What are LCP, INP, and CLS?
24. What is a parallel route?
25. What is an intercepting route?
26. What changed from Middleware to Proxy in Next.js 16?
27. Compare Node.js and Edge runtimes.
28. Explain internationalization and localization.
29. Distinguish unit, integration, and E2E testing.
30. Describe a safe production deployment pipeline.

## Common misconceptions to correct in class

-   **Misconception:** Every component needs `"use client"`.\
    **Correction:** Server Components are the default; add a client
    boundary only where browser interactivity is needed.

-   **Misconception:** Hiding a button secures an operation.\
    **Correction:** Enforce authorization on the server for every
    protected operation.

-   **Misconception:** `fetch()` throws for every HTTP error.\
    **Correction:** Check `response.ok` and handle non-2xx status codes.

-   **Misconception:** Client-side validation is enough.\
    **Correction:** The server must validate untrusted input.

-   **Misconception:** A cookie's presence proves a user is
    authenticated.\
    **Correction:** Verify the session and permissions.

-   **Misconception:** Every page should be dynamic.\
    **Correction:** Select rendering and caching according to freshness,
    privacy, and personalization.

-   **Misconception:** Edge runtime supports every Node package.\
    **Correction:** Edge environments have runtime/API constraints.

-   **Misconception:** A successful local build proves production
    readiness.\
    **Correction:** Test environment configuration, deployment, database
    access, security, logs, and real user journeys.

------------------------------------------------------------------------

# Official learning and reference resources

Use the current documentation when APIs or defaults differ from a lab
machine's installed version.

1.  [Next.js App Router documentation](https://nextjs.org/docs/app)
2.  [Next.js Learn --- build a full
    application](https://nextjs.org/learn)
3.  [Project structure and file
    conventions](https://nextjs.org/docs/app/getting-started/project-structure)
4.  [Layouts and
    pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
5.  [Linking and
    navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
6.  [Server and Client
    Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
7.  [Fetching
    data](https://nextjs.org/docs/app/getting-started/fetching-data)
8.  [Caching and
    revalidating](https://nextjs.org/docs/app/guides/caching)
9.  [Route
    Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
10. [Server Actions and
    mutations](https://nextjs.org/docs/app/getting-started/updating-data)
11. [Authentication
    guide](https://nextjs.org/docs/app/guides/authentication)
12. [Proxy](https://nextjs.org/docs/app/getting-started/proxy)
13. [Image
    optimization](https://nextjs.org/docs/app/getting-started/images)
14. [Metadata and OG
    images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
15. [Internationalization](https://nextjs.org/docs/app/guides/internationalization)
16. [Parallel
    Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)
17. [Intercepting
    Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes)
18. [Playwright](https://playwright.dev/docs/intro)
19. [Vitest](https://vitest.dev/guide/)
20. [Web Vitals](https://web.dev/articles/vitals)

------------------------------------------------------------------------

## Instructor's final lecture checklist

-   [ ] All six syllabus units have been covered.
-   [ ] Students have run a Next.js App Router project locally.
-   [ ] Students can explain routing and rendering choices.
-   [ ] Students have implemented server fetching and a client
    interaction.
-   [ ] Students have built and tested an API/form mutation.
-   [ ] Students understand authentication and server-side
    authorization.
-   [ ] Students have connected a database through an ORM or equivalent
    data layer.
-   [ ] Students have applied image optimization and metadata.
-   [ ] Students have completed a production build and deployment
    exercise.
-   [ ] Students have demonstrated one advanced routing or
    internationalization feature.
-   [ ] Students have submitted tests, documentation, and a security
    checklist.

> **Teaching note:** Treat code snippets marked as illustrations or
> skeletons as learning starting points, not production-ready security
> implementations. Before each lab, verify the current Next.js, React,
> ORM, and deployment-platform documentation for version-specific setup
> and API signatures.
