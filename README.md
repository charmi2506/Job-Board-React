# JobScout — React Job Discovery Platform

JobScout is a responsive job discovery application built with React that helps users explore job opportunities, filter listings, and bookmark interesting positions for later. It also includes a dedicated tracker for managing saved opportunities.

## ✨ Features

- **Job Discovery:** Browse a dataset of sample job listings.
- **Instant Search:** Search job titles and company names with case-insensitive matching.
- **Advanced Filtering:** Filter jobs by work arrangement, required skills, and salary range.
- **Salary Sorting:** Sort opportunities from highest to lowest salary.
- **Pagination:** Browse job listings in groups of 10.
- **Grid and List Views:** Switch between different listing layouts.
- **Bookmark Jobs:** Save opportunities using browser local storage.
- **Saved Jobs Tracker:** View bookmarked opportunities on the `/tracker` route.
- **Responsive UI:** Use the application across different screen sizes.
- **Docker Deployment:** Build and serve the production application using Docker and Nginx.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | User interface |
| Vite | Development server and build tooling |
| React Router | Client-side navigation |
| Zustand | Shared application state |
| SWR | Data fetching and caching |
| react-select | Multi-select skill filtering |
| rc-slider | Salary range selection |
| JavaScript | Application logic |
| CSS | Styling and responsive layouts |
| Docker | Containerized deployment |
| Nginx | Production web server |

## 🚀 Getting Started

### Prerequisites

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

`http://localhost:5173`

## 📖 How to Use

### Browse and search jobs

Explore job listings on the main page. Use the search field to find positions by job title or company name.

### Apply filters

Refine the results using the available controls:

- **Work Arrangement:** Filter by Remote, Hybrid, or Onsite.
- **Skills:** Select multiple skills to find matching opportunities.
- **Salary Range:** Adjust the slider to narrow the salary interval.
- **Sorting:** Arrange jobs by salary in descending order.

Use the clear-filters control to restore the default filtering state.

### Change the layout

Switch between grid and list views to choose how job listings are displayed. The selected layout is reflected by the `data-view-mode` attribute on the job-list container.

### Bookmark jobs

Use the bookmark control on a job card to save or remove an opportunity.

Bookmark information is stored in browser `localStorage` under the key `bookmarkedJobs`. The `data-bookmarked` attribute indicates whether a job is saved.

### Manage saved opportunities

Navigate to `/tracker` to view bookmarked job listings.

## ⚙️ Configuration

The project includes an example environment configuration file named `.env.example`.

Example:

```env
VITE_API_BASE_URL=http://localhost:3000
```

If required, create a local `.env` file and update its values according to your environment.

**Security note:** Environment variables prefixed with `VITE_` are exposed to client-side code. Never store private credentials or API secrets in them.

## 🐳 Production Deployment with Docker

The application supports containerized deployment using Docker and Nginx.

### Build and start

From the project root, run:

```bash
docker-compose up --build -d
```

Open the application at:

`http://localhost:3000`

This address assumes the Docker configuration maps host port `3000` to container port `80`.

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

## 📁 Project Structure

```text
Job-Board-React/
├── public/
├── screenshots/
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

*Note: The structure is illustrative. Adjust it to match the actual files in your repository.*

## 🧪 Testing Checklist

- [ ] Job listings display correctly.
- [ ] Grid and list views switch correctly.
- [ ] Work arrangement filters return matching jobs.
- [ ] Multiple skill filters work as expected.
- [ ] The salary slider filters results correctly.
- [ ] Search matches job titles and company names.
- [ ] Salary sorting places higher salaries first.
- [ ] Pagination navigates between result pages.
- [ ] Bookmarking updates `localStorage`.
- [ ] Clearing filters restores the default results.
- [ ] The `/tracker` page displays bookmarked jobs.
- [ ] The Docker container starts successfully.

Mark items complete only after testing the corresponding behavior.

## 🔮 Future Improvements

- Integrate a live job listings API.
- Add detailed job pages and application links.
- Introduce additional sorting options.
- Expand automated test coverage.
- Add user accounts and cloud-synchronized bookmarks.
- Improve accessibility and filtering capabilities.

## 👩‍💻 Author

**Charmi**

- GitHub: [@charmi2506](https://github.com/charmi2506)
- Repository: [Job-Board-React](https://github.com/charmi2506/Job-Board-React)

---

*Built with React to explore frontend development, interactive filtering, and job discovery workflows.*
