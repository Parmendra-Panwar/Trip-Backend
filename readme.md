# TripLinker – Smart Travel Planning & Social Discovery Platform

TripLinker is a full-stack travel platform that combines intelligent itinerary planning, location-based discovery, business listings, and social networking to create a seamless travel experience.

It helps travelers discover nearby activities and stays, generate optimized travel itineraries, connect with fellow travelers, and explore destinations. Businesses can manage their properties and activities while reaching potential travelers through the platform.

**Live Application:** https://triplinkers.vercel.app

## Features

### 1. Smart Itinerary Generator
- Generates optimized travel itineraries using the **A* Search Algorithm**.
- Considers source, destination, available listings, activities, and daily distance constraints.
- Organizes travel routes into multiple days based on maximum daily travel distance.
- Provides personalized trip-planning experiences.

[Try Itinerary Planner](https://triplinkers.vercel.app/plan-itinerary)

### 2. Location-Based Discovery & Recommendations
- Discover nearby properties, stays, and activities.
- Uses a **Spatial Graph Grid System** for efficient nearby location discovery.
- Integrates Nominatim (OpenStreetMap) for geocoding and coordinate mapping.
- Provides location-based recommendations and map exploration.

[Explore Listings](https://triplinkers.vercel.app/listing/69cd8a650a687c86111f9365) | [Explore Activities](https://triplinkers.vercel.app/activity/69cd907735a4987c125fe91a)

### 3. Dual-Account Ecosystem
Supports two types of users with dedicated experiences:

- **Travelers:** Explore destinations, plan trips, manage itineraries, share travel experiences, and connect with other travelers.
- **Business Owners:** Manage properties, publish activities, and promote travel experiences.

[Create an Account](https://triplinkers.vercel.app/signup)

### 4. Social Networking & Community
- Follow other travelers and build a travel network.
- Share travel stories, photos, and experiences.
- Explore community travel feeds.
- Join interest-based travel groups such as Solo Backpackers and Luxury Seekers.

### 5. Business Listings & Booking Experience
- Discover stays and activities through a unified exploration experience.
- Interactive maps for visualizing locations.
- Property and activity management for business owners.
- Reviews and ratings to help travelers make informed decisions.

### 6. Authentication & Security
- JWT-based stateless authentication.
- Role-Based Access Control (RBAC).
- Secure password hashing using BcryptJS.
- Protected routes and role-specific access.

### 7. Data & Media Management
- MongoDB schemas optimized for efficient data operations.
- Cloudinary integration for image and media storage.
- Automated media and review cleanup during entity deletion.
- Centralized error handling and asynchronous error management.

---

## Tech Stack

| Category | Technologies |
|---|---|
| **Frontend** | React, React Native |
| **State Management** | Redux Toolkit, Context API |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Algorithms** | A* Search Algorithm, Spatial Graph Grid System |
| **Authentication** | JWT, BcryptJS, RBAC |
| **API Communication** | Axios |
| **Media Storage** | Cloudinary, Multer |
| **Geocoding** | Nominatim (OpenStreetMap) |
| **Maps** | Leaflet, Mapbox |
| **Validation** | Joi |
| **Styling** | Tailwind CSS, NativeWind |
| **Animations** | Framer Motion, Reanimated |

---

## Architecture & Technical Highlights

### 1. Intelligent Itinerary Generation – A* Search Algorithm

TripLinker uses the A* Search Algorithm to generate optimized travel routes based on geographical distances and available destinations.

**How it works:**
1. Converts source and destination locations into geographical coordinates.
2. Retrieves relevant spatial grids from MongoDB using bounding-box and vector-based calculations.
3. Loads the required location data into an in-memory JavaScript Map.
4. Executes the A* pathfinding algorithm to determine an optimized route.
5. Segments the generated route into daily itineraries according to maximum distance constraints.

**Itinerary Planning Screenshots**

<div align="center">
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206305/Screenshot_2026-04-03_141443_e65s6n.png" width="48%" />
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775205665/Screenshot_2026-04-03_140858_i7vj5z.png" width="48%" />
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206283/Screenshot_2026-04-03_141607_f1tvfb.png" width="48%" />
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206287/Screenshot_2026-04-03_141555_eoxlxc.png" width="48%" />
</div>

### 2. Spatial Graph Grid System – Nearby Discovery

TripLinker implements a spatial grid-based approach to organize geographical locations and improve nearby activity and listing discovery.

- Converts geographical coordinates into spatial grid representations.
- Retrieves relevant geographical areas for location-based searches.
- Reduces unnecessary database queries by narrowing down the search space.
- Supports nearby activity and property discovery.

**Location Discovery Screenshots**

<div align="center">
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775205671/Screenshot_2026-04-03_030422_a0oteh.png" width="48%" />
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206294/Screenshot_2026-04-03_141425_wo0egm.png" width="48%" />
</div>

### 3. Dual-Account Ecosystem & Review Management

The platform provides different workflows for travelers and business owners while maintaining a unified data model.

- Role-specific account functionality.
- Business listing and activity management.
- Traveler trip creation and social interactions.
- Unified review and rating management across platform entities.

**User & Business Screenshots**

<div align="center">
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775205664/Screenshot_2026-04-03_030347_xldndn.png" width="48%" />
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206304/Screenshot_2026-04-03_141415_ten43s.png" width="48%" />
</div>

### 4. Efficient Image & Media Management

Integrated Cloudinary with Multer to handle image uploads and media management across listings, activities, and travel posts.

- Image uploads during entity creation.
- Media replacement during updates.
- Automatic cleanup of associated media during deletion.

<div align="center">
  <img src="https://res.cloudinary.com/dvvnxb5ow/image/upload/v1775206296/Screenshot_2026-04-03_142017_orny0r.png" width="50%" />
</div>

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Parmendra-Panwar/TripLinkerApp.git
cd TripLinkerApp
```

### 2. Install Dependencies

```bash
npm install
```

Run this command in the respective application directories if the frontend and backend maintain separate dependency configurations.

### 3. Environment Configuration

Create a `.env` file and configure the required environment variables.

Example:

```env
REACT_APP_API_URL=your_backend_url

# Backend Configuration
PORT=8080
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Add any additional API keys required by your configured services.

### 4. Run the Application

Start the backend and frontend using their respective development scripts.

```bash
npm start
```

Refer to the individual package scripts if the project uses separate frontend and backend start commands.

---

## Future Enhancements

- Advanced AI-powered personalized travel recommendations.
- Improved nearby discovery with multi-level spatial grid searches.
- Enhanced booking and reservation workflows.
- Real-time notifications for booking and travel updates.
- More personalized community and travel experiences.

---

## Developer

**Developed by Parmendra (Paras) Pawar**

B.Tech – Computer Science & Engineering (AI & ML) | Software Developer | Ex-SDE Intern at Medorn Ventures | NCC Cadet

