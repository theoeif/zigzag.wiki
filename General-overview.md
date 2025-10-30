# General overview 

## Summary
The ZIGZAG application is a **social event mapping platform** where users can:
1. Create and manage events (called “projects”) with locations
2. Organize friends into circles
3. Share events within circles
4. View events and friend locations on an interactive map
5. Filter events by tags/categories and timeline
6. Manage user profiles with work schedules and vacation tracking

## Structure

### #1. Project Overview & Architecture
- Application purpose and core features  
- Technology stack (Django 4.2, React 18, Leaflet, MapLibre)
- Authentication pattern (JWT REST API + React SPA)
- Authentication system (DJW with refresh tokens)

### #2. Backend Specifications (Django)
- **Database Models:** User, Profile, Address, Tag, Circle, Event, EventParticipation, EventInvitation, UserAddress
- **API Endpoints:** Complete REST API with ViewSets for events, circles, profiles, addresses
- **Authentication:** JWT-based with token refresh and blacklist  
- **Key Features:**
  - Event CRUD with permission checks (only creators can edit/delete)
  - Circle management with member operations
  - Tag-based filtering
  - Marker endpoints for map display
  - Profile management with timetable/remote work tracking

### #3. Frontend Specifications (React)
- **Routing:** React Router with protected routes  
- **State Management:** Context API for auth and map state  
- **Key Components:**
  - Interactive Map with Leaflet + MapLibre GL for vector tiles  
  - Marker Clustering with visibility toggles  
  - Timeline filter for date-based event filtering  
  - Circle management with member operations  
  - Profile and schedule dashboard  
  - Auth views: login/register/logout  
  - Event creation form with address and schedule  
  - Event feed with filters and friend locations  
  - Settings page for user data and privacy  
  - Notifications system (optional)  
  - Search bar with geosearch  

### #4. Key Implementation Details
- **Map Integration:** MapLibre vector tiles + MapLibre GL Leaflet binding + marker clustering  
- **Token Refresh:** Axios interceptors with refresh on 401 errors  
- **Date Filtering:** Time component with range selection (default: today to +1 month)  
- **Permissions:** Event editor enforces creator-only edit/delete permissions  
- **Responsive Design:** Mobile-friendly with drawer navigation and responsive layouts  

The base maps are vector tiles served by MapTiler. To render those tiles in Leaflet, we use MapLibre GL Leaflet (@maplibre/maplibre-gl-leaflet), a binding that connects MapLibre GL JS to the familiar Leaflet API. This binding was originally developed for Mapbox (mapbox-gl-leaflet) and later migrated to MapLibre after Mapbox changed its license. Finally, leaflet.markercluster is used to group markers efficiently and keep the map readable at different zoom levels.

### #5. Configuration Requirements
- API keys integration (MapTiler, OpenCage geocoding)
- Hosting options (CORS, JWT config, database)
- Mobile optimization (Vite, Capacitor for mobile)


# Specifications 

## Project Overview

ZIGZAG is a **social event mapping platform** that allows users to create, share, and discover events on an interactive map. Users can organize friends into circles, create location-based events, and filter content by tags and timeline.

### Core Features
- Interactive map with custom markers for events and friend locations
- Event/project management with CRUD operations
- Circle-based friend organization and event sharing
- Timeline-based filtering (default: today to +1 month)
- User profiles with work schedules and vacation tracking
- Tag-based categorization and filtering
- Mobile-responsive design with Capacitor support

## Technology Stack

### Backend
- **Framework**: Django 4.2 with Django REST Framework
- **Database**: SQLite (development) / PostgreSQL (production)
- **Authentication**: JWT with SimpleJWT (access + refresh tokens)
- **Dependencies**: 
  - `django-allauth` for authentication
  - `django-cors-headers` for CORS
  - `djangorestframework-simplejwt` for JWT
  - `psycopg[binary]` for PostgreSQL
  - `django-ratelimit` for rate limiting

### Frontend
- **Framework**: React 18 with Vite
- **Routing**: React Router DOM
- **State Management**: React Context API
- **Maps**: Leaflet + MapLibre GL Leaflet + MarkerCluster
- **UI**: Material-UI (MUI) components
- **Styling**: CSS Modules + Tailwind CSS
- **Mobile**: Capacitor for native app support
- **Geocoding**: OpenCage API

## Backend Architecture (Django)

### Database Models

```python
# Custom User Model
class User(AbstractUser):
    """Custom user extending Django's AbstractUser"""
    pass

# User Profile with work schedule tracking
class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='profile')
    timetable = models.JSONField(default=dict, blank=True, null=True)  # Weekly schedule
    remote_days_count = models.IntegerField(default=0)
    remote_days = models.JSONField(default=dict, blank=True, null=True)  # Remote work days
    vacation_days_remaining = models.IntegerField(default=0)
    vacation_start = models.DateField(null=True, blank=True)
    vacation_end = models.DateField(null=True, blank=True)
    looking_for = models.TextField(blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

# Address model for event locations
class Address(models.Model):
    address_line = models.CharField(max_length=255)
    city = models.CharField(max_length=100, blank=True, null=True)
    state = models.CharField(max_length=100, blank=True, null=True)
    country = models.CharField(max_length=100, blank=True, null=True)
    postal_code = models.CharField(max_length=20, blank=True, null=True)
    latitude = models.FloatField()
    longitude = models.FloatField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    owners = models.ManyToManyField(User, through='UserAddress', related_name='addresses', blank=True)

# User-Address relationship with labels
class UserAddress(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    address = models.ForeignKey(Address, on_delete=models.CASCADE)
    label = models.CharField(max_length=100, blank=True, null=True)  # e.g., Home, Work
    class Meta:
        unique_together = ('user', 'address')

# Tags for categorization
class Tag(models.Model):
    name = models.CharField(max_length=100, unique=True)

# Friend circles for organizing users
class Circle(models.Model):
    name = models.CharField(max_length=100)
    creator = models.ForeignKey(User, on_delete=models.SET_NULL, null=True, related_name='created_circles')
    members = models.ManyToManyField(User, related_name='circles', blank=True)
    categories = models.ManyToManyField(Tag, related_name='circles', blank=True)

# Main event/project model
class Event(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True, null=True)
    address = models.ForeignKey(Address, on_delete=models.SET_NULL, related_name='events', blank=True, null=True)
    start_time = models.DateTimeField()
    end_time = models.DateTimeField(blank=True, null=True)
    creator = models.ForeignKey(User, on_delete=models.CASCADE, related_name='created_events')
    circles = models.ManyToManyField(Circle, related_name='events', blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    shareable_link = models.BooleanField(default=True)

# Event participation tracking
class EventParticipation(models.Model):
    event = models.ForeignKey(Event, on_delete=models.CASCADE, related_name='participants')
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='event_participations')
    created_at = models.DateTimeField(auto_now_add=True)
    class Meta:
        unique_together = ('event', 'user')

# Event invitations for sharing
class EventInvitation(models.Model):
    event = models.ForeignKey(Event, on_delete=models.CASCADE, related_name='invitations')
    email = models.EmailField()
    token = models.UUIDField(default=uuid.uuid4, editable=False, unique=True)
    created_at = models.DateTimeField(auto_now_add=True)
    accepted = models.BooleanField(default=False)
    accepted_at = models.DateTimeField(null=True, blank=True)
```

### API Endpoints

#### Authentication
- `POST /api/register/` - User registration
- `POST /api/token/` - Login (get access + refresh tokens)
- `POST /api/token/refresh/` - Refresh access token
- `POST /api/token/blacklist/` - Logout (blacklist refresh token)

#### Events
- `GET /api/events/event/` - List user's events (grouped by created/invited)
- `POST /api/events/event/` - Create new event
- `GET /api/events/event/{id}/` - Get event details
- `PUT /api/events/event/{id}/` - Update event (creator only)
- `PATCH /api/events/event/{id}/` - Partial update event (creator only)
- `DELETE /api/events/event/{id}/` - Delete event (creator only)
- `POST /api/events/markers/` - Get markers for map display (with tag filtering)

#### Circles
- `GET /api/events/circles/` - List user's circles
- `POST /api/events/circles/` - Create new circle
- `GET /api/events/circles/{id}/` - Get circle details
- `PUT /api/events/circles/{id}/` - Update circle (creator only)
- `PATCH /api/events/circles/{id}/` - Partial update circle (creator only)
- `DELETE /api/events/circles/{id}/` - Delete circle (creator only)
- `POST /api/events/circles/{id}/add_members/` - Add members to circle
- `POST /api/events/circles/{id}/remove_members/` - Remove members from circle
- `POST /api/events/circles/members/` - Get members from multiple circles

#### Profiles
- `GET /api/events/profile/me/` - Get current user's profile
- `PATCH /api/events/profile/me/` - Update current user's profile
- `GET /api/events/users/{username}/profile/` - Get user profile by username

#### Addresses
- `GET /api/events/user/addresses/` - List user's saved addresses
- `POST /api/events/user/addresses/` - Add new address
- `PATCH /api/events/user/addresses/{id}/` - Update address label
- `DELETE /api/events/user/addresses/{id}/` - Delete address

#### Tags & Locations
- `GET /api/events/tags/` - List all tags
- `GET /api/events/my/locations/` - Get user's saved locations for map
- `GET /api/events/users/` - List all users (for adding to circles)

#### Invitations
- `GET /api/events/invitations/` - List event invitations
- `POST /api/events/invitations/` - Create event invitation
- `DELETE /api/events/invitations/{id}/` - Delete invitation
- `GET /api/events/verify-invitation/` - Verify invitation token
- `POST /api/events/accept-invitation/` - Accept invitation
- `POST /api/events/event-share-token/` - Generate share token


## Frontend Architecture (React)

### Project Structure
```
FRONTEND/zigzag/
├── src/
│   ├── api/
│   │   └── api.js                 # API client with JWT handling
│   ├── assets/
│   │   ├── customMarkers.jsx      # Custom map markers
│   │   └── marker.png
│   ├── components/
│   │   ├── Circles/               # Circle management
│   │   │   ├── CircleDetailsView.jsx
│   │   │   ├── CirclesSidebar.jsx
│   │   │   ├── MainCircles.jsx
│   │   │   └── UserProfileView.jsx
│   │   ├── EventViewMap/          # Event display
│   │   │   ├── DirectEventLinkView.jsx
│   │   │   └── EventView/
│   │   │       └── EventView.jsx
│   │   ├── FilterMenu/            # Map filtering
│   │   │   ├── FilterMenu.jsx
│   │   │   └── Geosearch.jsx
│   │   ├── Header/
│   │   │   └── Header.jsx
│   │   ├── LeftMenu/
│   │   │   └── LeftMenu.jsx
│   │   ├── Login/                 # Authentication
│   │   │   ├── AccountCreation.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Login.module.css
│   │   ├── Map/
│   │   │   └── Map.jsx
│   │   ├── MarkersMap.jsx         # Main map component
│   │   ├── Profile/               # User profiles
│   │   │   ├── AddAddressPopup.jsx
│   │   │   ├── AddressItem.jsx
│   │   │   ├── Profile.jsx
│   │   │   ├── Profile.module.css
│   │   │   ├── ProfileItem.jsx
│   │   │   └── ProfilePage.jsx
│   │   ├── Project/               # Event management
│   │   │   ├── CircleMembersPopup.jsx
│   │   │   ├── CreateEventForm.jsx
│   │   │   ├── EditEventForm.jsx
│   │   │   ├── EventCard.jsx
│   │   │   ├── Project.jsx
│   │   │   └── Project.module.css
│   │   └── TimelineBar/           # Date filtering
│   │       ├── TimelineBar.jsx
│   │       ├── TimelineBarMobile.jsx
│   │       └── TimelineToggle.jsx
│   ├── contexts/
│   │   ├── AuthProvider.jsx       # Authentication context
│   │   ├── Callback.jsx
│   │   └── MapContext.jsx         # Map state context
│   ├── App.jsx                    # Main app component
│   ├── main.jsx                   # App entry point
│   ├── index.css                  # Global styles
│   ├── config.js                  # API keys and config
│   └── config.example.js
├── package.json
├── vite.config.js
├── capacitor.config.json
└── manifest.json
```

## Some Key Code Patterns

### JWT Token Refresh Pattern
```javascript
// Automatic token refresh on 401 errors
const refreshAccessToken = async () => {
  const refreshToken = localStorage.getItem("refresh_token");
  const response = await axios.post(API_BASE_URL + "token/refresh/", {
    refresh: refreshToken,
  });
  const newAccessToken = response.data.access;
  localStorage.setItem("access_token", newAccessToken);
  return newAccessToken;
};
```

```javascript
// api.js - Axios interceptor for automatic token refresh
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    const { config, response } = error;
    
    if (response?.status === 401 && !config?.skipAuthRefresh) {
      const newAccessToken = await refreshAccessToken();
      if (newAccessToken) {
        config.headers["Authorization"] = `Bearer ${newAccessToken}`;
        return axios(config);
      }
    }
    return Promise.reject(error);
  }
);
```

#### Authentication System
```javascript
// AuthProvider.jsx - JWT authentication context
const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [isConnected, setIsConnected] = useState(false);
  const [isLoading, setIsLoading] = useState(true);

  const initializeAuth = async () => {
    const isValidToken = await validateAccessToken();
    if (isValidToken) {
      setIsConnected(true);
    } else {
      const newAccessToken = await refreshAccessToken();
      setIsConnected(!!newAccessToken);
    }
  };



### Map Marker Clustering Pattern
```javascript
// Separate cluster groups for different marker types
const projectClusterGroup = L.markerClusterGroup({
  maxClusterRadius: 50,
  spiderfyOnMaxZoom: true,
  showCoverageOnHover: false,
  zoomToBoundsOnClick: true,
});
```

### Timeline Filtering Pattern
```javascript
// Filter events by date range
const filterMarkersByTimeframe = (events, timeframe) => {
  return events.filter(event => {
    const eventStart = new Date(event.start_date);
    const eventEnd = new Date(event.end_date);
    return (eventStart >= timeframe.start && eventStart <= timeframe.end) ||
           (eventEnd >= timeframe.start && eventEnd <= timeframe.end);
  });
};
```

