# JobScout — React Job Discovery Platform

JobScout is a responsive job discovery application designed to help users explore opportunities, narrow down listings using advanced filters, and save interesting positions for later. It also includes a dedicated tracker for managing bookmarked jobs.

The application uses client-side filtering and state management to deliver an interactive browsing experience, with Docker and Nginx support for deployment.

## Overview

Finding relevant job openings becomes easier when listings can be searched, filtered, sorted, and organized in one place. This project brings these capabilities together in a single React application.

### Core Capabilities

- **Job exploration:** Browse a dataset containing 20 or more sample job listings.
- **Instant search:** Find positions by job title or company name using case-insensitive, debounced search.
- **Flexible filtering:** Narrow results by work arrangement, required skills, and salary range.
- **Salary sorting:** Arrange job opportunities from highest to lowest salary.
- **Pagination:** Browse results in groups of 10 jobs per page.
- **Multiple layouts:** Switch between grid and list presentations.
- **Saved opportunities:** Bookmark jobs and preserve selections using browser local storage.
- **Application tracker:** Visit `/tracker` to view saved job opportunities.
- **Responsive interface:** Use the application across different screen sizes, with hover effects and subtle animations.
- **Containerized deployment:** Build and serve the production application through Docker and Nginx.

## Technology Stack

| Technology | Purpose |
|---|---|
| React and Vite | User interface and development tooling |
| React Router | Navigation between application pages |
| Zustand | Shared application state |
| SWR | Data fetching and caching |
| react-select | Multi-select skill filtering |
| rc-slider | Salary range selection |
| Docker | Containerized application deployment |
| Nginx | Production web server |

## Getting Started

### Requirements

Install the following before running the project:

- Node.js 18 or later
- npm
- Git (for version control)

### 1. Download the source code

Clone your repository and navigate to its root directory.

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

Replace the placeholders with your repository URL and local folder name.

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the local address displayed in your terminal. With the default Vite configuration, it is usually:

`http://localhost:5173`

## Using the Application

### Browse and filter jobs

The main page displays job listings loaded from the local mock dataset. Use the search field to locate positions by title or company.

Refine the results with the available filters:

- **Work arrangement:** All, Remote, Hybrid, or Onsite
- **Skills:** Select multiple skills to find matching positions
- **Salary:** Adjust the range slider to specify a salary interval
- **Sorting:** Order the results by salary in descending order

An active-filter indicator helps identify when filters are applied. Use the clear-filters control to restore the default filtering state.

### Change the display layout

Use the grid and list controls to change how job cards are presented. The selected layout is reflected by the `data-view-mode` attribute on the job-list container.

### Save jobs for later

Select the bookmark control on a job card to save or remove a job from your saved list.

Bookmark information is stored in browser `localStorage` under the key `bookmarkedJobs`. The `data-bookmarked` attribute indicates whether a particular job is saved.

### Review bookmarked jobs

Navigate to `/tracker` to see saved job opportunities. This page displays bookmarked listings rather than the full job dataset.

## Configuration

The application includes an example environment configuration in `.env.example`.

```env
VITE_API_BASE_URL=http://localhost:3000
```

If configuration changes are required, create a local `.env` file and adjust the values accordingly.

Vite environment variables prefixed with `VITE_` are exposed to client-side code. Do not store secrets or private credentials in them.

## Production Deployment with Docker

Docker and Docker Compose can be used to build and run the application in a container.

### Build and start

From the project root, execute:

```bash
docker-compose up --build -d
```

The application is configured to serve on port `3000`, mapped to port `80` inside the container.

Open:

`http://localhost:3000`

### Check container status

```bash
docker ps
```

The application container is configured with an HTTP health check that requests the main page.

### Inspect logs

```bash
docker-compose logs -f
```

### Stop the application

```bash
docker-compose down
```

## Project Organization

```text
job-board/
├── public/
├── src/
│   ├── data/
│   │   └── mock-data.json
│   ├── components/
│   │   ├── filters/
│   │   ├── job/
│   │   └── layout/
│   ├── hooks/
│   │   ├── useJobStore.js
│   │   └── useJobsData.js
│   ├── pages/
│   │   ├── JobBoardPage.jsx
│   │   └── TrackerPage.jsx
│   ├── App.jsx
│   └── main.jsx
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .env.example
├── package.json
└── README.md
```

The structure separates reusable interface components, filtering controls, application state, job data, and page-level components.

## Functional Verification

Use the following checklist when testing the application.

- [ ] At least 20 job cards appear in the listing.
- [ ] Grid and list controls switch the display mode.
- [ ] Remote and Hybrid filters return matching jobs.
- [ ] Selecting React and TypeScript filters jobs by both skills.
- [ ] The salary slider restricts results to the selected range.
- [ ] Search finds job titles and company names without case sensitivity.
- [ ] Salary sorting places higher salaries first.
- [ ] Pagination moves between the first and second groups of 10 jobs.
- [ ] Bookmarking updates `localStorage` and the `data-bookmarked` attribute.
- [ ] Clearing filters restores the default results.
- [ ] The `/tracker` page shows only bookmarked jobs.
- [ ] The production Docker container starts and passes its health check.

These are verification targets; mark them complete only after testing the corresponding behavior.

## Potential Improvements

Possible future enhancements include:

- Integrating a real job listings API
- Adding job detail pages and application links
- Supporting additional sorting options
- Improving automated test coverage
- Adding user accounts and cloud-based saved jobs
- Introducing more advanced filtering and accessibility improvements
