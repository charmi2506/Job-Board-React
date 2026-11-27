# JobScout — React Job Discovery Platform

JobScout is a responsive job discovery application built with React that helps users explore job opportunities, apply advanced filters, and bookmark interesting listings for later. It also provides a dedicated tracker to manage saved opportunities.

The application combines interactive search, filtering, sorting, pagination, and persistent browser storage to deliver a streamlined job-browsing experience. Docker and Nginx support production deployment.

## ✨ Features

- **Job Discovery:** Browse a dataset containing 20 or more sample job listings.
- **Instant Search:** Search job titles and company names using case-insensitive, debounced search.
- **Advanced Filtering:** Filter opportunities by work arrangement, required skills, and salary range.
- **Salary Sorting:** Sort job listings from highest to lowest salary.
- **Pagination:** Navigate through job listings in groups of 10.
- **Grid and List Views:** Switch between different job-listing layouts.
- **Bookmark Jobs:** Save interesting opportunities using browser local storage.
- **Saved Jobs Tracker:** View bookmarked opportunities on the `/tracker` route.
- **Responsive UI:** Navigate the application across different screen sizes.
- **Docker Deployment:** Build and serve the production application using Docker and Nginx.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| Vite | Development server and build tooling |
| React Router | Client-side navigation |
| Zustand | Shared application state |
| SWR | Data fetching and caching |
| react-select | Multi-select skill filtering |
| rc-slider | Salary range selection |
| Docker | Containerized deployment |
| Nginx | Production web server |
| JavaScript and CSS | Application logic and styling |

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 18 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/charmi2506/Job-Board-React.git
```

### 2. Navigate to the project directory

```bash
cd Job-Board-React
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal. The default Vite address is usually:

```text
http://localhost:5173
```

## 📖 How to Use

### Browse and search jobs

Explore the available job listings on the main page. Use the search field to find positions by job title or company name.

### Apply filters

Refine the results using the available filtering controls:

- **Work Arrangement:** Filter by Remote, Hybrid, or Onsite.
- **Skills:** Select multiple skills to find relevant opportunities.
- **Salary Range:** Adjust the salary slider to narrow the results.
- **Sorting:** Arrange jobs by salary in descending order.

Use the clear-filters control to restore the default filtering state.

### Change the layout

Switch between grid and list views to choose how job listings are displayed. The selected layout is reflected in the `data-view-mode` attribute on the job-list container.

### Bookmark opportunities

Use the bookmark control on a job card to save or remove a job from your saved list.

Bookmark information is stored in browser `localStorage` under the key `bookmarkedJobs`. The `data-bookmarked` attribute indicates whether an individual job is bookmarked.

### Manage saved jobs

Navigate to `/tracker` to view your bookmarked job opportunities without browsing the entire job dataset again.

## ⚙️ Configuration

The project includes an example environment configuration file named `.env.example`.

Example:

```env
VITE_API_BASE_URL=http://localhost:3000
```

If environment configuration is required, create a local `.env` file and update the values according to your setup.

**Security note:** Vite environment variables prefixed with `VITE_` are exposed to client-side code. Never store private credentials, API secrets, or sensitive information in them.

## 🐳 Production Deployment with Docker

The application supports containerized deployment using Docker and Nginx.

### Build and start the application

From the project root, run:

```bash
docker-compose up --build -d
```

Open the application at:

```text
http://localhost:3000
```

The documented configuration maps host port `3000` to container port `80`.

### Check container status

```bash
docker ps
```

### View container logs

```bash
docker-compose logs -f
```

### Stop the application

```bash
docker-compose down
```

The production container is configured with an HTTP health check that requests the application’s main page.

## 📁 Project Structure

```text
Job-Board-React/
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

*Note: This is an illustrative structure. Update it if your repository uses different filenames or directories.*

## 🧪 Testing Checklist

Use this checklist to verify the application's functionality.

- [ ] At least 20 job listings appear.
- [ ] Grid and list views switch correctly.
- [ ] Remote and Hybrid filters return matching jobs.
- [ ] Selecting React and TypeScript filters jobs by the selected skills.
- [ ] The salary slider filters results within the selected range.
- [ ] Search finds job titles and company names without case sensitivity.
- [ ] Salary sorting displays higher salaries first.
- [ ] Pagination navigates between groups of 10 jobs.
- [ ] Bookmarking updates local storage and the `data-bookmarked` attribute.
- [ ] Clearing filters restores the default results.
- [ ] The `/tracker` page displays bookmarked jobs.
- [ ] The Docker container starts and passes its configured health check.

Mark each item complete after testing the corresponding behavior.

## 🔮 Future Improvements

Potential enhancements include:

- Integrating a live job listings API.
- Adding detailed job pages and direct application links.
- Supporting additional sorting options.
- Expanding automated test coverage.
- Introducing user accounts and cloud-synchronized bookmarks.
- Improving accessibility and advanced filtering capabilities.

## 👩‍💻 Author

**Charmi**

- GitHub: [@charmi2506](https://github.com/charmi2506)
- Repository: [Job-Board-React](https://github.com/charmi2506/Job-Board-React)

---

*Built with React to explore modern frontend development, interactive filtering, and job discovery workflows.*
