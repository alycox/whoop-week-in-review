WHOOP Week in Review (In progress)

A Node.js and Express backend that integrates with the WHOOP API to retrieve user recovery and daily strain data, calculate personalized strain targets, and generate weekly training balance summaries using OAuth 2.0 authentication.
Project Overview
WHOOP Week in Review is a mobile application in development designed to help athletes better understand their weekly training balance by comparing physiological recovery scores against daily workout strain.

The application uses WHOOP data to calculate personalized daily strain targets based on recovery scores and classify training activity as underreached, within the recommended range, or overreached.
Technologies
- Node.js – Backend runtime environment
- Express.js – Server framework and API routing
- WHOOP Developer API – Access to user recovery, strain, and profile data
- OAuth 2.0 – User authentication and authorization
- Axios – HTTP requests and external API communication
- dotenv – Environment variable and credential management
Backend Functionality
The backend currently contains the following functionality:
1. WHOOP OAuth Authentication
- Redirects users to the WHOOP authorization page.
- Requests permission to access recovery, workout, profile, and cycle data.
- Exchanges the authorization code for an access token.
2. WHOOP API Integration
- Uses Axios to make authenticated requests to the WHOOP API.
- Retrieves user profile information.
- Retrieves recovery records and daily cycle data.
3. Weekly Data Processing
- Retrieves WHOOP records within a rolling seven-day date range.
- Matches recovery records with their corresponding daily cycles using cycle IDs.
- Filters for completed cycles.
- Combines recovery and strain metrics into a weekly summary.
4. Personalized Strain Target Calculations
Uses recovery scores to calculate personalized minimum and maximum daily strain targets through exponential equations.

The current calculations are:
- Minimum strain target: 5.29675 × 1.01047^(recovery score)
- Maximum strain target: 8.26458 × 1.0089^(recovery score)
5. Training Balance Classification
Compares actual daily strain against calculated strain targets and assigns one of three classifications:
Classification	Description
under	Actual strain is below the minimum target
in-zone	Actual strain falls within the recommended range
over	Actual strain exceeds the maximum targetThe backend returns a JSON response containing the date, actual strain, minimum and maximum targets, and training classification for each completed day with matching recovery data.
Project Structure
whoop-week-in-review/
│
└── backend/
    ├── server.js
    ├── package.json
    ├── package-lock.json
    └── privacy.html
Getting Started
Prerequisites
- Node.js
- npm
- WHOOP Developer API credentials
Installation
1. Clone the repository.
2. Navigate to the backend directory.
3. Install dependencies:
npm install
Environment Variables
Create a .env file in the backend directory:
WHOOP_CLIENT_ID=your_client_id
WHOOP_CLIENT_SECRET=your_client_secret
WHOOP_REDIRECT_URI=your_redirect_uri
PORT=3000
Do not commit your .env file or share your API credentials.
Run the Backend
Start the Express server:
npm start
The server runs on port 3000 by default.
Project Status
In Progress

The backend includes an initial implementation of WHOOP OAuth authentication, API data retrieval, and recovery-based strain calculations.

Future development includes:
- Connecting the backend to the mobile frontend.
- Expanding sleep and individual workout data retrieval.
- Developing weekly data visualization.
- Improving token management and persistent user authentication.
- Refining weekly training balance insights.
Project Goals
The long-term goal is to transform wearable fitness data into actionable training insights by helping athletes understand the relationship between recovery and training intensity over time.
