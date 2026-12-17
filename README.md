# ⚡ NearCharge – Decentralized Emergency EV Charging Network

<p align="center">
  **Connecting EV owners with nearby charging resources through a peer-to-peer charging network.**
</p>

<p align="center">
  <a href="https://nearcharge.vercel.app/">Live Demo</a> •
  <a href="https://github.com/sripraneeth09/nearcharge">GitHub Repository</a>
</p>

---

## 🌍 Overview

**NearCharge** is a decentralized, peer-to-peer EV charging platform designed to make electric vehicle charging more accessible, especially during unexpected situations when conventional charging stations are unavailable or difficult to reach.

One of the challenges faced by EV owners is finding an accessible charging option when their vehicle battery is running low. Charging infrastructure may not always be available nearby, particularly in residential areas or locations with limited public charging facilities.

NearCharge addresses this problem by connecting EV owners who need charging assistance with individuals who have an existing charging setup or are willing to provide charging facilities.

Instead of depending entirely on dedicated public charging stations, NearCharge creates a community-driven charging network where homes, shops, and other participating locations can become potential charging points.

The platform enables EV owners to discover nearby hosts, send charging requests, and coordinate charging sessions through a simple digital interface.

**Our vision is simple: Make nearby charging resources accessible whenever and wherever EV owners need them.**

## 🎯 Problem Statement

The adoption of electric vehicles is increasing, but charging accessibility remains a concern.

Some common challenges include:

- **Limited Charging Availability:** Public charging stations may not always be available near the user's current location.
- **Range Anxiety:** EV owners may worry about running out of battery before reaching a charging station.
- **Underutilized Charging Resources:** Individuals and businesses may have charging facilities that are not being used continuously.
- **Emergency Charging Difficulties:** Finding an alternative charging option during unexpected low-battery situations can be challenging.
- **Lack of Local Connectivity:** EV owners and nearby individuals willing to share charging resources may have no convenient platform to connect.

NearCharge aims to bridge this gap by creating a shared charging ecosystem.

## 💡 Our Solution

NearCharge introduces a peer-to-peer charging model that connects EV owners with nearby charging hosts.

The platform provides three different user roles:

### 1. EV Owners

Users who own an electric vehicle and are looking for charging assistance.

They can:

- Register and log in as an EV owner.
- Specify their vehicle type.
- Enter their current and desired battery percentages.
- Choose whether they need a charger or already have their own charging equipment.
- Discover available charging hosts nearby.
- View host locations and charging prices.
- Send charging requests to selected hosts.
- Track request status.
- Receive an OTP after a host accepts their request.
- Navigate to the selected host using Google Maps.
- View their charging history and dashboard statistics.

### 2. Charging Hosts

Individuals or businesses willing to share their charging setup or provide charging facilities.

They can:

- Register as a charging host.
- Submit their location and charging setup information.
- Specify socket and charger details.
- Set their charging price.
- Wait for administrator approval.
- Manage their availability by switching between online and offline.
- View incoming charging requests.
- Accept or reject requests.
- Verify the EV owner's OTP before starting a charging session.
- Monitor their charging activity and earnings through their dashboard.

### 3. Administrator

The administrator manages and monitors the platform.

They can:

- View registered EV owners and charging hosts.
- Review newly submitted host registrations.
- Approve or reject charging host applications.
- Monitor platform users and charging activities.
- View platform statistics, including host approvals and estimated earnings.

---

## 🔄 How NearCharge Works

The following workflow illustrates how an EV owner gets charging assistance through NearCharge.

1. **User Registration:** The EV owner creates an account and logs in.
2. **Charging Preferences:** The user specifies whether they already have a charger or need a charging facility.
3. **Vehicle Information:** The user selects their vehicle type and enters current and target battery percentages.
4. **Location Detection:** NearCharge detects the user's current location using browser geolocation.
5. **Nearby Host Discovery:** The platform retrieves approved and active hosts and identifies eligible hosts within a 5 km radius.
6. **Host Selection:** The EV owner views available hosts, their locations, and charging prices.
7. **Charging Request:** The user sends a charging request to the selected host.
8. **Host Response:** The host receives the request and can accept or reject it.
9. **OTP Verification:** Once accepted, a unique four-digit OTP is generated and shared with the EV owner.
10. **Navigation:** The EV owner can navigate to the host's location using Google Maps.
11. **Session Verification:** The host verifies the OTP when the EV owner arrives, allowing the charging session to start.
12. **Session Completion:** The charging activity is tracked through the platform, and the user can start another search after completion.

---

## 🏗️ System Architecture

NearCharge follows a **three-layer architecture** consisting of a frontend application, backend REST API, and database layer.

### Architecture Diagram

```mermaid
flowchart TD
    U[Users]

    U --> FE[React Frontend]

    FE --> EO[EV Owner Dashboard]
    FE --> H[Host Dashboard]
    FE --> A[Admin Dashboard]

    EO --> API[Express REST API]
    H --> API
    A --> API

    API --> AUTH[Authentication Routes]
    API --> HOST[Host Management Routes]
    API --> REQ[Charging Request Routes]
    API --> STATS[Statistics Routes]
    API --> USER[User Management Routes]

    AUTH --> DB[(MongoDB)]
    HOST --> DB
    REQ --> DB
    STATS --> DB
    USER --> DB

    FE --> MAP[Leaflet and OpenStreetMap]
    FE --> NAV[Google Maps Navigation]
```

### Architecture Components

**1. Presentation Layer – React**

The frontend provides an interactive interface for EV owners, charging hosts, and administrators.

It manages user interactions, dashboards, charging workflows, location detection, and API communication.

**2. Application Layer – Node.js and Express**

The backend handles application logic through RESTful APIs.

It manages registration, login, host discovery, charging requests, OTP verification, host approvals, and platform statistics.

**3. Data Layer – MongoDB**

MongoDB stores application data using Mongoose models.

The primary data entities include:

- Admin
- EV Owner
- Host
- Charging Request

These entities maintain the information required to manage users, charging facilities, and charging sessions.

---

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript |
| Frontend Tooling | Vite |
| Styling | CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| API Communication | Axios, REST APIs |
| Maps | Leaflet.js |
| Map Tiles | OpenStreetMap |
| Route Visualization | Leaflet Routing Machine |
| Navigation | Google Maps |
| Location | Browser Geolocation API |
| Development Tools | VS Code, Git, GitHub |

---

## ✨ Key Features

### 📍 Location-Based Host Discovery

- Detects the EV owner's current geographical coordinates.
- Displays nearby charging hosts on an interactive map.
- Calculates distances using geographical coordinates.
- Filters eligible hosts within a 5 km radius.
- Displays host information and charging prices.

### 🔌 Flexible Charging Options

NearCharge supports two charging preferences:

- **Own Charger:** Find compatible hosts who can provide access to their electrical setup.
- **Need a Charger:** Find hosts who provide charging equipment.

Users can also select supported charger types such as Type 1, Type 2, CCS2, and Bharat.

### 🔐 OTP-Based Charging Verification

- Generates a four-digit OTP when a host accepts a request.
- Shares the OTP with the EV owner.
- Requires the host to verify the OTP before starting the charging session.

This provides an additional verification step between the EV owner and charging host.

### 📊 Dedicated Dashboards

Different dashboards provide relevant information to each user role.

- EV Owner Dashboard – charging activity, spending, and saved hosts.
- Host Dashboard – incoming requests, availability, and earnings.
- Admin Dashboard – user management, host approvals, and platform statistics.

### 🔔 Request Management

Charging requests follow a defined lifecycle:

`Pending → Accepted → Started → Completed`

Requests can also be rejected or cancelled.

### 🗺️ Navigation Support

The platform provides map-based host discovery and route visualization, with an option to open Google Maps for navigation to the selected host.

---

## 📂 Project Structure

```text
NearCharge/
│
├── front/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── modals/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── back/
│   ├── middleware/
│   ├── models/
│   │   ├── Admin.js
│   │   ├── EVOwner.js
│   │   ├── Host.js
│   │   └── Request.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── hosts.js
│   │   ├── requests.js
│   │   ├── stats.js
│   │   └── users.js
│   │
│   ├── server.js
│   ├── seed.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run NearCharge locally.

### Prerequisites

Make sure you have installed:

- Node.js (18 or later recommended)
- npm
- MongoDB (local installation or MongoDB Atlas account)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/sripraneeth09/nearcharge.git

cd nearcharge
```

### 2. Configure the Backend

Navigate to the backend directory:

```bash
cd back
npm install
```

Create a `.env` file inside the `back` directory:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/NearCharge
NODE_ENV=development
```

For MongoDB Atlas, replace the local MongoDB URI with your Atlas connection string.

Start the backend server:

```bash
npm run dev
```

The backend will run on:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/health
```

### 3. Configure the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd front
npm install
```

The frontend API client currently points to the deployed backend:

```text
https://nearcharge-backend.onrender.com
```

To use your local backend, update the `baseURL` in:

`front/src/api/client.js`

Set it to:

```javascript
baseURL: 'http://localhost:5000'
```

Start the frontend development server:

```bash
npm run dev
```

The application will be available at the local URL displayed by Vite, usually:

```text
http://localhost:5173
```

---

## 🔗 API Overview

The backend exposes RESTful endpoints under the `/api` prefix.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/register` | Register a user |
| POST | `/api/login` | Authenticate a user |
| GET | `/api/hosts` | Retrieve available hosts |
| GET | `/api/hosts/pending` | Retrieve pending host applications |
| PATCH | `/api/hosts/toggle-active` | Update host availability |
| PATCH | `/api/hosts/:id/approve` | Approve a host |
| PATCH | `/api/hosts/:id/reject` | Reject a host |
| POST | `/api/requests` | Create a charging request |
| GET | `/api/requests` | Retrieve EV owner's requests |
| GET | `/api/requests/host` | Retrieve host requests |
| GET | `/api/requests/status/:id` | Retrieve request status |
| PATCH | `/api/requests/:id/status` | Update request status |
| PATCH | `/api/requests/:id/verify-otp` | Verify charging OTP |
| GET | `/api/stats` | Retrieve dashboard statistics |
| GET | `/api/user/:id` | Retrieve user information |
| GET | `/api/user/all` | Retrieve registered users |

---

## 🔮 Future Enhancements

NearCharge aims to evolve into a more comprehensive peer-to-peer EV charging ecosystem.

Potential future improvements include:

- **Integrated Payment Gateway:** Enable secure online payments between EV owners and charging hosts.
- **Real-Time Availability:** Provide more accurate, real-time host availability and charging status.
- **Advanced Matching:** Recommend charging hosts based on distance, charger compatibility, availability, and pricing.
- **Ratings and Reviews:** Allow EV owners to rate hosts and share their charging experiences.
- **Push Notifications:** Notify users about request updates, charging confirmations, and other important activities.
- **Enhanced Security:** Introduce secure password hashing, stronger authentication, and role-based authorization.
- **Charging Analytics:** Provide detailed charging history, energy consumption, and transaction reports.
- **Mobile Application:** Extend the platform to Android and iOS for easier access while travelling.

---

## 🌱 Impact

NearCharge is built around the idea that EV charging infrastructure does not always need to depend exclusively on dedicated public charging stations.

By enabling individuals and businesses to share charging resources, the platform aims to:

- Improve access to charging opportunities.
- Reduce range anxiety among EV owners.
- Encourage community participation in EV infrastructure.
- Make better use of existing charging resources.
- Support the wider adoption of electric mobility.

**NearCharge transforms nearby charging resources into a connected, community-driven charging network.**

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Commit your changes.
5. Open a Pull Request.

```bash
git checkout -b feature/your-feature-name

git add .

git commit -m "Add: your feature description"

git push origin feature/your-feature-name
```

---

## 👨‍💻 Author

**Praneeth Chakka**

Computer Science and Engineering Student | Full Stack Developer

- GitHub: [@sripraneeth09](https://github.com/sripraneeth09)
- Project Repository: [NearCharge](https://github.com/sripraneeth09/nearcharge)
- Live Application: [NearCharge](https://nearcharge.vercel.app/)

---

<p align="center">
  **⚡ NearCharge – Charge Together. Move Forward. 🌱**
</p>
