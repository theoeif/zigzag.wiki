
## 🔧 Project Setup

### Prerequisites

* ***Python >=3.9, <3.13***
* Node.js (Install: [https://nodejs.org/en/download](https://nodejs.org/en/download))
* OS: Windows/macOS

---

### Backend (Django)

1. Copy environment template and configure:

```bash
cd BACKEND/zigzag
cp env.example .env
```

2. Edit `.env` and fill in your actual values (especially SECRET_KEY and database password):

```bash
SECRET_KEY=your-django-secret-key-here
DEBUG=True
ALLOWED_HOSTS=192.168.1.13,127.0.0.1
POSTGRES_PASSWORD=your-database-password-here
# ... other variables
```

3. Install dependencies:

```bash
cd BACKEND
uv sync
```

### Run server:

```bash
cd zigzag
uv run manage.py runserver
```

You can then open the admin dashboard at <http://127.0.0.1:8000/admin/> and type-in your password.

---

## Frontend

Prerequisites:

1. Copy environment template and fill in your API keys:

```bash
cd FRONTEND/zigzag
cp env.example .env
```

2. Edit `.env` and replace the placeholder values with your actual API keys:

```bash
VITE_API_BASE_URL=http://127.0.0.1:8000/api/
VITE_OPEN_CAGE_API_KEY=your-opencage-key-here
VITE_OPENCAGE_SEARCH_TOKEN=your-opencage-search-token-here
VITE_MAPTILER_API_KEY=your-maptiler-key-here
```

Setup:

```bash
cd FRONTEND/zigzag
npm install --legacy-peer-deps
```

Run:

```bash
npm run dev
```