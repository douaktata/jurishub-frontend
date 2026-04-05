# JurisHub Frontend

Modern React 19 + Vite single-page application (SPA) for the JurisHub law firm management system.

## 🚀 Quick Start

### Prerequisites
- **Node.js 18+** & **npm 9+**
- **Backend API**: http://localhost:8081 (Spring Boot)

### Installation & Development

```bash
# Install dependencies
npm install

# Start development server (port 5173)
npm run dev

# Build for production
npm run build

# Run ESLint
npm run lint
```

**Development server:** http://localhost:5173

## 📁 Project Structure

```
src/
├── api.js                    ← Axios instance with JWT interceptor
├── App.jsx                   ← Root routing & role-based entry points
├── AuthContext.jsx           ← Global auth state management
├── Profile.jsx               ← User profile page
├── main.jsx                  ← App entry point
│
├── avocate/                  ← Lawyer dashboard (50+ components)
│   ├── Dashboard.jsx         ← Lawyer main dashboard
│   ├── Layout.jsx            ← Sidebar + navigation
│   ├── Clients.jsx, Dossier*.jsx, Facture*.jsx
│   ├── Agendaav.jsx          ← Agenda calendar view
│   ├── Paiements.jsx         ← Payment management
│   └── ...
│
├── secretaire/               ← Secretary dashboard (25+ components)
│   ├── LayoutSecretaire.jsx  ← Secretary sidebar
│   ├── Clients.jsx
│   └── ...
│
├── stagiaire/                ← Trainee dashboard
│   └── LayoutStagiaire.jsx
│
├── client/                   ← Client portal
│   └── LayoutClient.jsx      ← Client sidebar
│
├── aceuille/                 ← Public pages (landing page, role selector)
│   ├── jurishublandig.jsx    ← Landing page
│   └── choix.jsx             ← Role selector
│
├── components/               ← Shared UI components
│   ├── Logo.jsx
│   ├── DatePicker.jsx
│   ├── BackgroundCircles.jsx
│   └── RoleSelector.jsx
│
└── assets/                   ← Images, icons, etc.
```

## 🔐 Authentication

### Login Flow
1. User enters credentials at `AuthPage.jsx`
2. `POST /auth/login` returns JWT + user info
3. Token stored in **localStorage** and attached to all API requests via axios interceptor
4. User redirected to role-specific dashboard

### JWT Details
- **Expiration:** 24 hours
- **Interceptor:** `api.js` auto-attaches `Authorization: Bearer <token>` header
- **Storage:** localStorage under `token` and `user` keys
- **Roles:** `ADMINISTRATEUR`, `AVOCAT`, `SECRETAIRE`, `STAGIAIRE`, `CLIENT`

### Role-Based Routing

| Role | Dashboard Route | Layout Component |
|---|---|---|
| `ADMINISTRATEUR` | `/admin` | Direct page (no layout) |
| `AVOCAT` | `/avocat/dashboard` | `avocate/Layout.jsx` |
| `SECRETAIRE` | `/secretaire/dashboard` | `secretaire/LayoutSecretaire.jsx` |
| `STAGIAIRE` | `/stagiaire/dashboard` | `stagiaire/LayoutStagiaire.jsx` |
| `CLIENT` | `/client/accueil` | `client/LayoutClient.jsx` |

## 🛠️ Key Technologies

- **React 19.2** - UI framework
- **React Router 7.13** - Client-side routing
- **Axios 1.13** - HTTP client with interceptors
- **Vite 7.3** - Build tool & dev server
- **Tailwind CSS 3.4** - Styling
- **Chart.js 4.5** - Analytics charts
- **FullCalendar 6.1** - Calendar views
- **ESLint** - Code quality

## 📚 API Integration

### Axios Interceptor (`api.js`)

```javascript
// JWT automatically attached to all requests
axios.defaults.baseURL = 'http://localhost:8081';
axios.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

### Common API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/auth/login` | POST | User authentication |
| `/auth/register` | POST | User registration |
| `/cases` | GET | Fetch all cases |
| `/clients` | GET | Fetch all clients |
| `/appointments` | GET/POST | Appointment management |
| `/invoices` | GET | Fetch invoices |

## 🎨 Styling

- **Tailwind CSS 3.4** for utility-first styling
- **Responsive design** — mobile, tablet, desktop
- **Dark/Light mode support** (via Tailwind configuration)

## 🔍 Code Quality

Run ESLint to check code quality:

```bash
npm run lint
```

## 📦 Dependencies

Key packages (see `package.json` for full list):

```
react@19.2.0
react-dom@19.2.0
react-router-dom@7.13.0
axios@1.13.0
vite@7.3.0
tailwindcss@3.4.0
chart.js@4.5.0
fullcalendar@6.1.0
```

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

Outputs optimized build to `dist/` directory.

### Environment Variables

Create `.env.production.local` for production:

```env
VITE_API_BASE_URL=https://api.jurishub.com
VITE_APP_NAME=JurisHub
```

## 🐛 Troubleshooting

### Port 5173 Already in Use
```bash
# Windows
taskkill /PID <PID> /F

# Or use different port
npm run dev -- --port 3000
```

### Build Errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### API Connection Issues
- Ensure backend is running on `http://localhost:8081`
- Check JWT token in localStorage: `localStorage.getItem('token')`
- Verify CORS is enabled on backend

## 📝 Notes

- **Back-end API URL:** http://localhost:8081 (configurable)
- **Frontend uses French/Spanish naming** — variable names are in `nom`, `prenom`, `adresse`, etc.
- **Flat DTO pattern** — all API responses are flat objects with denormalized fields
- **No built-in test runner** — only ESLint for code quality

## 🔗 Related Repositories

- **Backend:** https://github.com/douaktata/monpremiersite_avocat
- **Full Stack Docs:** See `FLAT_DTO_ARCHITECTURE.md` in backend repo

## 📞 Support

For any issues or questions:
1. Check backend logs at `http://localhost:8081/actuator/health`
2. Check browser console for API errors
3. Verify `.env` configuration
