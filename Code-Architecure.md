```bash
ZIGZAG/
├── BACKEND/                         # Django REST API Backend
│   ├── pyproject.toml               # Python dependencies
│   ├── uv.lock                      # Lock file
│   └── zigzag/                      # Django project
│       ├── db.sqlite3               # SQLite database
│       ├── manage.py                # Django management script
│       ├── events/                  # Events Django app
│       │   ├── models.py
│       │   ├── views.py
│       │   ├── serializers.py
│       │   ├── urls.py
│       │   ├── admin.py
│       │   └── migrations/          # Database migrations
│       └── zigzag/                  # Django settings
│           ├── settings.py
│           ├── urls.py
│           ├── wsgi.py
│           └── asgi.py
│
├── FRONTEND/                        # React + Capacitor Mobile App
│   └── zigzag/                      # React application
│       ├── package.json
│       ├── vite.config.js
│       ├── eslint.config.js
│       ├── capacitor.config.json
│       ├── manifest.json            # to make PWA application
│       ├── index.html
│       ├── src/
│       │   ├── main.jsx
│       │   ├── App.jsx
│       │   ├── api/
│       │   │   └── api.js
│       │   ├── contexts/            
│       │   │   ├── AuthProvider.jsx
│       │   │   ├── MapContext.jsx
│       │   │   └── Callback.jsx
│       │   ├── components/
│       │   │   ├── Circles/
│       │   │   │   ├── Circle.module.css
│       │   │   │   ├── CircleDetailsView.jsx
│       │   │   │   ├── CirclesSidebar.jsx
│       │   │   │   ├── MainCircles.jsx
│       │   │   │   └── UserProfileView.jsx
│       │   │   ├── EventViewMap/
│       │   │   │   ├── DirectEventLinkView.jsx
│       │   │   │   └── EventView/EventView.jsx
│       │   │   ├── FilterMenu/
│       │   │   │   ├── FilterMenu.jsx
│       │   │   │   └── Geosearch.jsx
│       │   │   ├── Header/Header.jsx
│       │   │   ├── LeftMenu/LeftMenu.jsx
│       │   │   ├── Login/
│       │   │   │   ├── AccountCreation.jsx
│       │   │   │   ├── Login.jsx
│       │   │   │   └── Login.module.css
│       │   │   ├── Map/Map.jsx
│       │   │   ├── MarkersMap.jsx
│       │   │   ├── Profile/
│       │   │   │   ├── AddAddressPopup.jsx
│       │   │   │   ├── AddressItem.jsx
│       │   │   │   ├── Profile.jsx
│       │   │   │   ├── Profile.module.css
│       │   │   │   ├── ProfileItem.jsx
│       │   │   │   └── ProfilePage.jsx
│       │   │   ├── Project/
│       │   │   │   ├── CircleMembersPopup.jsx
│       │   │   │   ├── CreateEventForm.jsx
│       │   │   │   ├── EditEventForm.jsx
│       │   │   │   ├── EventCard.jsx
│       │   │   │   ├── Project.jsx
│       │   │   │   └── Project.module.css
│       │   │   └── TimelineBar/
│       │   │       ├── TimelineBar.jsx
│       │   │       ├── TimelineBarMobile.jsx
│       │   │       ├── TimelineToggle.jsx
│       │   │       └── TimelineToggle.module.css
│       │   ├── assets/
│       │   │   ├── customMarkers.jsx
│       │   │   └── marker.png
│       │   └── config.js
│       ├── public/
│       │   ├── marker.png
│       │   └── vite.svg
│
└── README.md

```

# Key files

Location | File | Purpose
-- | -- | --
BACKEND/events/ | models.py | Event data models
BACKEND/events/ | views.py | API endpoints
BACKEND/events/ | urls.py | URL routing
FRONTEND/src/api/ | api.js | API client functions
FRONTEND/src/components/ | MarkersMap.jsx | Map with markers component
FRONTEND/src/config.js | config.js | Contains API key

</div></div>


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


One short sentence : 
From the Event table in models.py, I build a ViewSet in views.py that I serialize through serializers.py and expose via urls.py, then this route is called by api.js which is consumed by React components.

## Frontend Components

## Frontend Components

| Component | Purpose | Key Features |
|-----------|---------|--------------|
| **EventCard** | Card component for displaying event details | Event details display, edit/delete actions, circle management, date/time formatting |
| **Project** | Main page for event management and creation | Event listing, CRUD operations, circle filtering, management mode toggle |
| **EventView** | Viewing individual events through direct access on the map | Direct event access, map integration, invitation handling, event details |
| **DirectEventLinkView** | Direct event link access component | Event link handling, invitation processing, direct navigation |
| **MarkersMap** | Renders the interactive map with event markers | Map visualization, marker rendering, location services, event clustering |
| **Map** | Core map component | Map rendering, location services, basic map functionality |
| **CreateEventForm** | Handles event creation | Event form, address selection, circle assignment, validation |
| **EditEventForm** | Manages event updates | Event editing, pre-filled forms, update operations |
| **CircleMembersPopup** | Popup for managing circle members | Member listing, member management, circle member operations |
| **CirclesSidebar** | Manages user circles | Circle listing, member management, circle creation |
| **MainCircles** | Main circles management page | Circle overview, circle operations, circle management interface |
| **CircleDetailsView** | Detailed view of a specific circle | Circle details, member list, circle information display |
| **UserProfileView** | User profile display component | User information, profile display, user details |
| **Profile** | Handles user account settings | User profile management, address management, preferences |
| **ProfilePage** | Main profile page component | Profile overview, settings access, profile management |
| **ProfileItem** | Individual profile item component | Profile item display, item-specific actions |
| **AddAddressPopup** | Popup for adding new addresses | Address form, address validation, address creation |
| **AddressItem** | Individual address display component | Address display, address actions, address management |
| **TimelineBar** | Provides date filtering controls | Date range selection, timeline navigation, filtering |
| **TimelineBarMobile** | Mobile version of timeline bar | Mobile-optimized timeline controls, responsive design |
| **TimelineToggle** | Toggle component for timeline controls | Timeline state management, toggle functionality |
| **FilterMenu** | Event filtering interface | Search, filters, category selection, filtering options |
| **Geosearch** | Geographic search component | Location-based search, address search, geocoding |
| **Header** | App header component | Navigation, user menu, app branding, header controls |
| **LeftMenu** | Navigation sidebar | Main navigation, menu items, responsive design, sidebar controls |
| **Login** | User authentication component | User login form, authentication handling |
| **AccountCreation** | User registration component | User registration form, account creation, signup process |
