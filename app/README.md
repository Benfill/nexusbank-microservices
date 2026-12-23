# NexusBank interface

React interface for NexusBank. It lists, creates, updates and deletes customers and accounts through the gateway. For the architecture and the backend setup, see the [main README](../README.md).

```bash
npm install
npm start
```

The interface opens on <http://localhost:3000>. The address of the gateway is set by `REACT_APP_API_BASE_URL` in `.env`, `http://localhost:8080/api` by default.

```text
src/
├── api/          Requests for customers and accounts
├── components/   Header, footer, form and table
├── pages/        Home, customers and accounts
├── types/        TypeScript types
├── utils/        Form helpers
└── App.tsx       Routes
```
