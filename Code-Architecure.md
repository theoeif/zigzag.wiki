ZIGZAG/
├── BACKEND/                         # Django REST API Backend
│   ├── pyproject.toml               # Python dependencies
│   ├── uv.lock                      # Lock file
│   └── zigzag/                      # Django project
│       ├── db.sqlite3               # SQLite database
│       ├── manage.py                # Django management script
│       ├── events/                  # Events Django app
│       │   ├── **models.py**        # **Event data models**
│       │   ├── **views.py**         # **API endpoints**
│       │   ├── serializers.py       # Data serialization
│       │   ├── **urls.py**          # **URL routing**
│       │   ├── admin.py             # Admin interface
│       │   └── migrations/          # Database migrations
│       └── zigzag/                  # Django settings
│           ├── settings.py          # Project configuration
│           ├── urls.py              # Main URL routing
│           ├── wsgi.py              # WSGI configuration
│           └── asgi.py              # ASGI configuration
│
│
├── FRONTEND/                        # React + Capacitor Mobile App
│   └── zigzag/                      # React application
│       ├── package.json             # Node.js dependencies
│       ├── vite.config.js           # Vite build configuration
│       ├── eslint.config.js         # ESLint configuration
│       ├── capacitor.config.json    # Capacitor mobile config to transfer the app to ios
│       ├── manifest.json            # PWA manifest
│       ├── index.html               # Main HTML entry point
│       ├── src/                     # Source code
│       │   ├── main.jsx             # App entry point
│       │   ├── App.jsx              # Main app component
│       │   ├── api/                 # API integration
│       │   │   └── **api.js**       # **API client functions**
│       │   ├── contexts/            # React contexts
│       │   │   ├── AuthProvider.jsx # Authentication context
│       │   │   ├── MapContext.jsx   # Map state context
│       │   │   └── Callback.jsx     # Auth callback handler
│       │   ├──  components/          # React component library
│       │   │   ├── Circles/         # Circle management components
│       │   │   │   ├── Circle.module.css
│       │   │   │   ├── CircleDetailsView.jsx
│       │   │   │   ├── CirclesSidebar.jsx
│       │   │   │   ├── MainCircles.jsx
│       │   │   │   └── UserProfileView.jsx
│       │   │   ├── EventViewMap/    # Event viewing components
│       │   │   │   ├── DirectEventLinkView.jsx
│       │   │   │   └── EventView/
│       │   │   │       └── EventView.jsx
│       │   │   ├── FilterMenu/      # Event filtering interface
│       │   │   │   ├── FilterMenu.jsx
│       │   │   │   └── Geosearch.jsx
│       │   │   ├── Header/          # App header component
│       │   │   │   └── Header.jsx
│       │   │   ├── LeftMenu/        # Navigation sidebar
│       │   │   │   └── LeftMenu.jsx
│       │   │   ├── Login/           # Authentication components
│       │   │   │   ├── AccountCreation.jsx
│       │   │   │   ├── Login.jsx
│       │   │   │   └── Login.module.css
│       │   │   ├── Map/             # Map visualization
│       │   │   │   └── Map.jsx
│       │   │   ├── **MarkersMap.jsx**   # **Map with markers component**
│       │   │   ├── Profile/         # User profile management
│       │   │   │   ├── AddAddressPopup.jsx
│       │   │   │   ├── AddressItem.jsx
│       │   │   │   ├── Profile.jsx
│       │   │   │   ├── Profile.module.css
│       │   │   │   ├── ProfileItem.jsx
│       │   │   │   └── ProfilePage.jsx
│       │   │   ├── Project/         # Event management
│       │   │   │   ├── CircleMembersPopup.jsx
│       │   │   │   ├── CreateEventForm.jsx
│       │   │   │   ├── EditEventForm.jsx
│       │   │   │   ├── EventCard.jsx
│       │   │   │   ├── Project.jsx
│       │   │   │   └── Project.module.css
│       │   │   └── TimelineBar/     # Timeline interface
│       │   │       ├── TimelineBar.jsx
│       │   │       ├── TimelineBarMobile.jsx
│       │   │       ├── TimelineToggle.jsx
│       │   │       └── TimelineToggle.module.css
│       │   ├── assets/              # Static assets
│       │   │   ├── customMarkers.jsx # Map markers
│       │   │   └── marker.png       # Marker images
│       │   └── **config.js **       # **API-KEY required**
│       ├── public/                  # Public static assets
│          ├── marker.png            # Public marker image for PWA
│          └── vite.svg              # Vite logo
│
└── README.md                        # Project documentation


# ZIGZAG Project Architecture Explanation

## Backend Data Flow (Django REST API)

### 1. Data Model Definition in `models.py`
- **`models.py`** defines the MCD (Modèle Conceptuel de Données) with core entities:
  - `User` (custom AbstractUser) - authentication
  - `Profile` - extended user data (timetable, vacation days, etc.)
  - `Event` - main entity with UUID, title, description, address, timing
  - `Address` - location data with lat/lng coordinates
  - `Circle` - user groups for event sharing
  - `Tag` - categories for filtering
  - `EventParticipation` & `EventInvitation` - event management

### 2. Data Serialization in `serializers.py`
- **`serializers.py`** converts Django models to JSON using DRF serializers
- `EventSerializer` handles event data with nested `AddressSerializer` and `CircleSerializer`
- `UserProfileSerializer` combines user + profile data
- Handles validation, read/write operations, and data transformation

### 3. API Logic in `views.py`
- **`views.py`** defines ViewSets and APIViews for business logic
- `EventViewSet` - CRUD operations, permissions, marker filtering
- `ProfileViewSet` - user profile management
- `CircleViewSet` - group management with member operations
- Authentication via JWT tokens, permission checks, data filtering

### 4. URL Routing in `urls.py`
- **`urls.py`** maps URLs to views using Django URL patterns
- `/api/events/event/` → EventViewSet (list/create)
- `/api/events/event/<uuid:id>/` → EventViewSet (retrieve/update/delete)
- `/api/events/markers/` → EventViewSet.markers action
- `/api/events/profile/me/` → ProfileViewSet.me action

## Frontend Data Flow (Vite (React) )

### 5. API Client in `api.js`
- **`api.js`** handles all HTTP requests to backend endpoints
- Functions like `fetchMarkers()`, `createEvent()`, `fetchCircles()` call the URLs defined in `urls.py`
- JWT token management with automatic refresh on 401 errors
- Centralized error handling and request/response interceptors

## Authentication & State Management

### 6. Authentication Context in `AuthProvider.jsx`
- **`AuthProvider.jsx`** manages global authentication state
- `isConnected` state tracks login status
- `initializeAuth()` validates tokens on app startup
- `logout()` clears tokens and updates state
- Provides auth context to all components

### 7. Map Context in `MapContext.jsx`
- **`MapContext.jsx`** manages map state globally
- `mapState` contains center coordinates and zoom level
- Shared across map-related components for consistent positioning

## Application Structure

### 8. Main App Entry in `main.jsx`
- **`main.jsx`** wraps app with providers:
  - `AuthProvider` → `MapProvider` → `BrowserRouter` → `App`
- Loads global CSS and Leaflet styles

### 9. App Routing in `App.jsx`
- **`App.jsx`** defines React Router routes:
  - `/` → `MarkersMap` (main map view)
  - `/login` → `Login` component
  - `/profile` → `Profile` component
  - `/events` → `Project` component
  - `/circles` → `MainCircles` component

## CSS Architecture

### 10. Styling Structure
- **`index.css`** - Global styles for Header, LeftMenu, and FilterMenu components
- **Component-specific CSS modules** - Each component has its own `.module.css`:
  - `Project.module.css`
  - `Profile.module.css` 
  - `Login.module.css`
  - `Circle.module.css`
  - `TimelineToggle.module.css`

## Key Interactions

### Data Flow Summary
1. **Backend**: `models.py` → `serializers.py` → `views.py` → `urls.py` → API endpoints
2. **Frontend**: `api.js` → HTTP requests → Backend endpoints → Response handling
3. **State**: `AuthProvider` manages login state, `MapContext` manages map state
4. **UI**: Components consume contexts and API data, styled with global + module CSS

### Authentication Flow
- User logs in → `api.js` calls `/api/token/` → JWT tokens stored
- `AuthProvider` validates tokens on app load
- All API calls include Bearer token in headers
- Auto-refresh on 401 errors via axios interceptors

### Map Data Flow
- `MarkersMap` component calls `fetchMarkers()` from `api.js`
- Backend `/api/events/markers/` returns filtered event data
- Map displays markers with event details
- `MapContext` maintains map position state

