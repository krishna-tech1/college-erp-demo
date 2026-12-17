# College ERP Demo

Full-stack College ERP demonstration platform featuring interactive **Recharts** analytics, spreadsheet (`xlsx`) export, and a **Node.js** REST API with database initialization scripts.

**Live Deployment:** [https://demo-clg-erp.vercel.app](https://demo-clg-erp.vercel.app)

## Tech Stack

- React 19, Vite & React Router v7
- Recharts & Lucide Icons
- SheetJS (`xlsx`)
- Node.js REST API (`server.js`)

## Project Structure

- `frontend/` — React 19 dashboard with analytics & Excel exports
- `backend/` — Express server, DB routes, middleware, and `scripts/initDb.js`

## Getting Started

```bash
git clone https://github.com/krishna-tech1/college-erp-demo.git
cd college-erp-demo/backend && cp .env.example .env && npm install && npm run db:init && npm run dev
cd ../frontend && cp .env.example .env && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
