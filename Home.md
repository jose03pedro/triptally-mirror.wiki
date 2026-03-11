# TripTally – Project Assignment  
_Lab of Software Engineering – 2025/2026_

## 1. Product Vision

### 1.1 Vision Statement

For travelers, backpackers, and small groups 

>**TripTally** is an intelligent travel assistant that helps you plan, organize, and look back your trips with ease. Instead of juggling dozens of apps, spreadsheets, and messages, our simple web app brings everything into one adaptive, proactive system — turning travel planning more organized and stress-free.

### 1.2 Product Goal

> **To make travel stress-free by turning chaotic logistics into an organized, adaptive flow.**

---

| **TARGET GROUP** | **NEEDS** | **PRODUCT** | **BUSINESS GOALS** |
| :--- | :--- | :--- | :--- |
| **The "Planner"**<br>Detail-oriented individuals who organize trips for groups.<br><br>**The "Budget Backpacker"**<br>Travelers needing strict currency conversion and daily spend limits.<br><br>**The "Digital Nomad"**<br>Needs itinerary flexibility and reliable weather/flight data. | **Centralization**<br>Stop switching between Gmail, Excel, and Banking apps.<br><br>**Adaptability**<br>"My flight is delayed, what happens to my dinner reservation?"<br><br>**Financial Clarity**<br>Real-time conversion of foreign expenses to home currency. | **Core Features**<br>• Smart Dashboard<br>• Multi-currency Expense Tracker<br>• Real-time Flight/Weather API integration<br>• Smart Packing List<br><br>**Platform**<br>Responsive Web Application (PWA ready). | **User Acquisition**<br>Reach 1,000 active monthly users within 6 months.<br><br>**Engagement**<br>Average session time > 5 mins during active trips.<br> |

### 1.3 Stakeholders
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/26bda546-dbc4-41ef-a356-967e7bc2a961" />

| Stakeholder | Type | Role | Interest | Power | Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **End Users** | External | Travelers, Backpackers, Group Organizers | **High** | **High** | **Manage Closely:** Conduct frequent feedback loops and beta testing to ensure usability. |
| **Product Owner** | Internal | Vision Keeper & Prioritizer | **High** | **High** | **Collaborate:** Weekly prioritization meetings to align the backlog with business value. |
| **Academic Supervisors** | External | Sponsors / Graders | **High** | **High** | **Satisfy:** Ensure the project meets academic requirements, deadlines, and technical complexity standards. |
| **Development Team** | Internal | Builders (Frontend/Backend/QA) | **High** | **Medium** | **Support:** Provide clear specifications (User Stories) and remove technical blockers. |
| **API Providers** | External | Data Suppliers (AviationStack, ExchangeRate) | **Low** | **High** | **Monitor:** Strictly monitor rate limits and costs; implement fallback strategies if APIs go down. |
| **Legal / Privacy Advisor** | Internal | Compliance (GDPR/Data Protection) | **Low** | **High** | **Keep Satisfied:** Consult on data retention policies, especially for the "Public Trip Page" feature. |
| **Marketing Lead** | Internal | User Acquisition | **High** | **Low** | **Keep Informed:** Demonstrate features that drive the goal of 1,000 active monthly users. |
| **System Administrators** | Internal | DevOps / Infrastructure Maintenance | **Low** | **Medium** | **Monitor:** Ensure hosting environments (e.g., Vercel, AWS) remain within the free tier or budget limits. |
| **Competitors** | External | Market Benchmark (TripIt, Splitwise) | **Low** | **Low** | **Monitor:** Observe their feature releases to maintain the Unique Selling Point (Proactive Rescheduling). |

### 1.4 Value Proposition

- **Automation:** Pulls real-time data from APIs (including weather and transport information).
- **Transparency:** Tracks total expenses and category breakdowns in multiple currencies.  
- **Privacy:** Lets users choose what trip details or prices to share publicly.
- **Convenience:** Combines itinerary, costs, and memories into one dashboard.

### MVP Scope

**Must Have (MVP)**

- User authentication and profile management.
- Trip creation (title, dates, home currency).
- Expense tracking (multi-currency, category-based).
- Real-time flight tracking and delay updates (Timezoned for different fuses).
- Shareable public trip pages with privacy controls.
- Currency conversion via daily exchange rates (ExchangeRate.host, Open Exchange Rates).
- Smart packing list, that adapts to the trip and the weather.
- The system notifies you of what’s next, not just what’s happening now.
- Re-suggests activity times when delays happen.

**Could Have**

- Receipt upload and OCR extraction (The AI automatically detects the amount and categorizes it — no manual entry needed).
- Trip history overview.
- Collaborative trip sharing.
- Advanced analytics (spending per day/location).

**Won’t Have (For Now)**

- Native mobile applications.
- Direct booking or payment integrations.

## 2. User Stories & Requirements

### Epic: Trip Management & Logistics

#### US-01: Create a New Trip Container
**Priority:** High | **Estimate:** 5 SP | **Assignee:** Backend: *Dev A*, Frontend: *Dev B*

**As a** Registered User,  
**I want to** create a new trip with a defined timeframe and home currency,  
**So that** I can start organizing my itinerary and expenses relative to a specific event.

**Acceptance Criteria:**
1.  User can input: Trip Title, Start Date, End Date, Destination(s), and Home Currency (default from profile).
2.  System validates that End Date is not before Start Date.
3.  Upon creation, the user is redirected to the "Trip Dashboard".
4.  The trip appears in the "Upcoming Trips" list.

**Tasks:**
- [ ] **BE:** Create `Trip` Mongoose schema (title, dates, currency, ownerID).
- [ ] **BE:** Implement `POST /api/trips` endpoint with validation middleware.
- [ ] **FE:** Design `CreateTripModal` component using Formik/Yup for validation.
- [ ] **FE:** Integrate API and handle success/error states (toast notifications).
- [ ] **QA:** Unit test date validation logic.

**UI Mockup Description:**
> **Visual:** A clean modal window overlay.
> *   **Header:** "Start a New Adventure"
> *   **Body:**
>     *   Input Field: "Where to?" (Google Places Autocomplete).
>     *   Date Picker: Range selector (Start -> End).
>     *   Dropdown: "Base Currency" (Pre-filled, e.g., EUR).
> *   **Footer:** "Cancel" (Ghost button) and "Create Trip" (Primary CTA, disabled until valid).

---

#### US-02: Real-time Flight Tracking & Delay Alerts
**Priority:** High | **Estimate:** 8 SP | **Assignee:** Backend: *Dev C*, Frontend: *Dev B*

**As a** Traveler,  
**I want to** enter my flight number and date,  
**So that** the app automatically updates my itinerary with actual departure/arrival times and alerts me of delays.

**Acceptance Criteria:**
1.  User enters Flight Number (e.g., TP102) and Date.
2.  System queries AviationStack (or similar API) to fetch terminal, gate, and scheduled times.
3.  If the API reports a delay > 30 mins, a "Warning" badge appears on the dashboard.
4.  Timezones are handled automatically (Departure time in Origin TZ, Arrival in Destination TZ).

**Tasks:**
- [ ] **BE:** Set up integration service for Flight API (handle API keys securely).
- [ ] **BE:** Create cron job or webhook listener to poll for flight status updates every hour.
- [ ] **FE:** Create `FlightCard` component displaying Origin -> Dest, Times, and Status (On Time/Delayed).
- [ ] **FE:** Implement visual indicator for "Delayed" (Red text/icon).

**UI Mockup Description:**
> **Visual:** A card within the Itinerary Timeline.
> *   **Left:** Airline Logo + Flight Number.
> *   **Center:** Visual path: `LIS (10:00)` ----- `LHR (12:45)`.
> *   **Right:** Status Badge. Green pill "On Time" or Red pill "Delayed +45m".
> *   **Interaction:** Clicking the card expands to show Terminal and Gate info.

---

### Epic: Financial Transparency

#### US-03: Add Multi-Currency Expense
**Priority:** High | **Estimate:** 5 SP | **Assignee:** Full Stack: *Dev A*

**As a** Budget Backpacker,  
**I want to** log an expense in the local currency (e.g., JPY) but see it deducted from my budget in my home currency (e.g., USD),  
**So that** I know exactly how much I am spending in real terms.

**Acceptance Criteria:**
1.  User inputs amount and selects currency (defaults to current location's currency if available, otherwise trip default).
2.  System fetches the daily exchange rate for the date of the expense.
3.  System saves both the `originalAmount` (JPY) and `convertedAmount` (USD).
4.  Expense is categorized (Food, Transport, Accommodation).

**Tasks:**
- [ ] **BE:** Integrate ExchangeRate.host API to fetch historical rates for specific dates.
- [ ] **BE:** Create `Expense` schema linking to `Trip`.
- [ ] **FE:** Build `AddExpenseForm` with a dynamic currency converter preview (e.g., "1000 JPY ≈ $6.75 USD").
- [ ] **QA:** Verify conversion accuracy with mock API responses.

**UI Mockup Description:**
> **Visual:** A floating action button (+) opens a bottom sheet (mobile view) or modal (desktop).
> *   **Top:** Large input for Amount.
> *   **Row 1:** Currency Dropdown (Left) -> Arrow Icon -> Converted Amount (Read-only, Right).
> *   **Row 2:** Category Icons (Burger for Food, Bus for Transport, Bed for Hotel). Selectable chips.
> *   **Row 3:** "Date" picker (defaults to today).
> *   **Action:** "Save Expense".

---

#### US-04: Smart Packing List Generation
**Priority:** Medium | **Estimate:** 3 SP | **Assignee:** Frontend: *Dev B*

**As a** User,  
**I want** a suggested packing list based on my destination's weather forecast,  
**So that** I don't forget essential items like an umbrella or sunscreen.

**Acceptance Criteria:**
1.  System checks the weather forecast for the trip duration/location.
2.  If rain is forecast > 40%, "Umbrella/Raincoat" is added.
3.  If temp < 10°C, "Thermal wear" is added.
4.  User can check off items or manually add/remove items.

**Tasks:**
- [ ] **BE:** Create logic map: Weather Condition -> Item List.
- [ ] **FE:** Fetch weather data from existing weather service integration.
- [ ] **FE:** Render `Checklist` component with "Suggested" section and "Custom" section.
- [ ] **FE:** Persist checked state to local storage or DB.

**UI Mockup Description:**
> **Visual:** A sidebar or dedicated tab "Backpack".
> *   **Header:** "Weather in London: Rainy"
> *   **Section:** "Recommended for Rain"
>     *   [ ] Umbrella
>     *   [ ] Waterproof Shoes
> *   **Section:** "Essentials"
>     *   [ ] Passport
>     *   [ ] Charger
> *   **Interaction:** Items cross out and fade when clicked.