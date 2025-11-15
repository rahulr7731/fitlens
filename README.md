# Street Vendor Arrival & Pre-Booking Platform

## 1. Screen-by-screen wireframe descriptions

### 1.1 Splash & Smart Onboarding
- **Content**: Logo animation, tagline ("Fresh produce arriving to your doorstep").
- **Actions**: Continue button ➜ location + notification permission prompts.
- **Innovations**: Dynamic background gradient adapting to time of day; microcopy in local language + voice narration toggle.

### 1.2 Role Selection & Lightweight Auth
- **Layout**: Card toggle (Vendor / Customer). Each card lists top tasks.
- **Fields**: Phone number, OTP input, name. Vendors also drop a base pin on map.
- **Ease-of-use**: Single screen, auto-reading OTP, progress indicator (3 dots max).

### 1.3 Customer Home (Hyperlocal Map)
- **Top section**: Map heatmap showing nearby incoming vendors and community micro-hubs. Tap zone ➜ sheet with ETA, crowd level.
- **Mid section**: "Vendors arriving today" carousel with trust badges, live status chips, wishlist items.
- **Bottom**: Quick filters (Fruits, Leafy Greens, Dairy). Persistent CTA: "Create community wishlist".

### 1.4 Vendor Dashboard (Predictive Composer)
- **Header**: Today’s route summary (stops, distance, expected revenue).
- **Inventory composer**: Table with recommended quantity + confidence meter (colors). Inline edit, photo attachments, freshness tags.
- **Live controls**: "Start Route", "Arriving at next stop" button, presence assurance counter showing acknowledged customers.

### 1.5 Micro-Hub Scheduler
- **Calendar grid**: Slots per day with availability colors.
- **Detail drawer**: Shows hub amenity info, historical performance, resident wishlist.
- **Actions**: Vendors request slots; residents confirm or reassign.

### 1.6 Collective Ordering & Cart
- **Group progress bar**: Shows pledges vs tier unlocks.
- **Item list**: Rich cards with icons (organic, locally sourced).
- **Checkout**: Delivery window selector, payment preference (Cash, UPI intent), toggle for "Notify when 10 mins away".

### 1.7 Presence Assurance Modal
- **State**: Triggered when vendor hits geo-fence.
- **Customer view**: Live location dot, buttons "I’m coming"/"Please wait"/"Cancel".
- **Vendor view**: Counter of confirmed customers, timer suggestions before moving on.

### 1.8 Sustainability Insights & History
- **Dashboard**: CO₂ saved, waste prevented, repeat customer %, badges unlocked.
- **Timeline**: Completed deliveries, ratings, customer comments with quick-reply templates.
- **Share button**: Export badge to social apps.

---

## 2. Backend architecture & data design

### 2.1 Tech stack
- **Runtime**: Node.js (NestJS + TypeScript) for structured modules.
- **Database**: PostgreSQL + PostGIS for geospatial queries; Redis for ephemeral live presence.
- **Messaging**: Kafka (or lightweight NATS) for event-driven analytics; WebSockets (Socket.IO) for presence assurance.
- **Storage**: S3-compatible bucket for photos.
- **Notifications**: Firebase Cloud Messaging.

### 2.2 Service modules
1. **Auth & Identity** – OTP verification, role-based JWT, profile management.
2. **Vendor & Route Service** – Vendor profiles, coverage radius, micro-hub slot bookings, route optimization hooks (OSRM integration).
3. **Inventory & Forecast Service** – CRUD inventory, store ML recommendations (`forecast_recommendations` table), override logging.
4. **Orders & Collective Pledges** – Pre-book orders, group pledge lifecycle, payment metadata.
5. **Live Presence & Notifications** – Vendor location pings, subscription registry, presence beacon handling, push dispatch.
6. **Insights & Sustainability** – Event consumers generating metrics, badge assignment.

### 2.3 Data model (ERD overview)
- **User** (id, phone, role, locale).
- **Vendor** (id, user_id, display_name, base_location geometry, coverage_radius_km, coop_id, rating).
- **Customer** (id, user_id, home_location geometry, notification_pref).
- **MicroHub** (id, name, location geometry, capacity, amenities JSONB).
- **SlotReservation** (id, hub_id, vendor_id, start_at, end_at, status, max_customers).
- **InventoryItem** (id, vendor_id, name, category, unit, price, quantity, expires_at, forecast_qty, forecast_confidence).
- **ForecastRecommendation** (id, vendor_id, item_id, date, suggested_qty, confidence, source_model).
- **Order** (id, customer_id, vendor_id, hub_id?, status, total_amount, payment_mode, delivery_window, items JSONB).
- **CollectiveOrder** (id, locality_id, item_name, required_qty, pledged_qty, price_tiers JSONB, status).
- **PresenceBeacon** (id, order_id, customer_id, location geometry, expires_at, state).
- **EventLog** (id, entity_type, entity_id, event_type, payload JSONB, created_at) feeding insights.

### 2.4 API contract highlights
- `POST /auth/request-otp`, `POST /auth/verify-otp`
- `GET /vendors?lat=&lng=&radius=` – list vendors + ETA, trust score.
- `POST /vendors/{id}/inventory` – batch upsert with forecast acknowledgment flag.
- `POST /routes/{id}/start`, `POST /routes/{id}/arrive` – update live status.
- `POST /micro-hubs/{hubId}/slots` – create/update slot reservations.
- `POST /collective-orders/{id}/pledge` – join group order.
- `POST /orders` – create pre-book (supports referencing collective order).
- `POST /orders/{id}/presence` – start/stop beacon.
- `WS /live/{vendorId}` – subscribe to location + presence counters.
- `GET /insights/sustainability?vendorId=` – summary metrics & badges.

### 2.5 Key workflows
1. **Daily planning**: Cron fetches forecast model ➜ stores suggestions ➜ vendor app fetches & displays.
2. **Route start**: Vendor hits "Start" ➜ backend logs start, opens WebSocket room, notifies subscribed customers.
3. **Arrival**: Geofence or manual trigger ➜ presence beacons allowed for configured minutes ➜ vendor waits until threshold satisfied.
4. **Collective order fulfillment**: When pledged qty ≥ required, system notifies vendors in coop, reserves inventory, optionally schedules micro-hub slot.
5. **Insights**: EventLog consumer aggregates daily metrics ➜ writes to `sustainability_metrics` table for dashboards.

---

## 3. Starter project scaffolds

### 3.1 Backend (NestJS + PostgreSQL)
```
server/
├─ package.json (NestJS, TypeORM, class-validator, Socket.IO, Bull for queues)
├─ src/
│  ├─ main.ts (bootstrap, validation pipe, WebSocket adapter)
│  ├─ app.module.ts
│  ├─ common/
│  │  ├─ decorators/
│  │  ├─ filters/
│  │  └─ interceptors/
│  ├─ modules/
│  │  ├─ auth/
│  │  │  ├─ auth.module.ts
│  │  │  ├─ auth.controller.ts
│  │  │  └─ auth.service.ts
│  │  ├─ vendors/
│  │  ├─ customers/
│  │  ├─ inventory/
│  │  ├─ orders/
│  │  ├─ micro-hubs/
│  │  ├─ collective/
│  │  ├─ presence/
│  │  └─ insights/
│  ├─ database/
│  │  ├─ entities/
│  │  ├─ migrations/
│  │  └─ seed/
│  └─ config/
├─ ormconfig.ts
└─ .env.example
```
**Setup steps**
1. `npm install -g @nestjs/cli`
2. `nest new server`
3. Add Postgres & PostGIS via `npm install @nestjs/typeorm typeorm pg`
4. Configure WebSocket gateway in `presence` module, Redis for ephemeral state (e.g., `@nestjs/redis`).
5. Create migration scripts for ERD tables; seed reference data (categories, hubs).

### 3.2 Frontend (Android, Kotlin, Jetpack Compose)
```
app/
├─ build.gradle.kts
├─ settings.gradle.kts
├─ app/src/
│  ├─ main/
│  │  ├─ AndroidManifest.xml
│  │  ├─ java/com/vendorpulse/
│  │  │  ├─ MainActivity.kt
│  │  │  ├─ VendorPulseApp.kt (Navigation host)
│  │  │  ├─ ui/
│  │  │  │  ├─ theme/
│  │  │  │  ├─ screens/
│  │  │  │  │  ├─ onboarding/
│  │  │  │  │  ├─ auth/
│  │  │  │  │  ├─ customer/
│  │  │  │  │  ├─ vendor/
│  │  │  │  │  ├─ microhub/
│  │  │  │  │  └─ insights/
│  │  │  ├─ data/
│  │  │  │  ├─ remote/ (Retrofit APIs)
│  │  │  │  ├─ local/ (Room DB)
│  │  │  │  └─ repository/
│  │  │  ├─ domain/
│  │  │  │  ├─ models/
│  │  │  │  └─ usecases/
│  │  │  └─ utils/
│  │  └─ res/
│  │     ├─ values/ (themes, strings)
│  │     └─ drawable/
```
**Libraries**
- Jetpack Compose, Navigation Compose, Hilt (DI), Retrofit + OkHttp, Kotlinx Serialization, Room, Google Maps Compose, Firebase Cloud Messaging, Coil for images.

**Initial commands**
1. `androidStudio` ➜ new Compose project `VendorPulse`.
2. Add required dependencies in Gradle (Maps, Hilt, Retrofit, FCM).
3. Create `designsystem` package for reusable components (cards, gradients, chips).
4. Stub navigation graph with placeholder screens for each wireframe; implement shared ViewModels with Flow states.

### 3.3 DevOps & tooling
- **Environment management**: `.env` for backend secrets, `.env.local` for dev; use Doppler/Vault later.
- **Testing**: Backend – Jest + Supertest; Frontend – Compose UI tests & MockWebServer.
- **CI hint**: GitHub Actions workflow running lint + unit tests, codegen for API client from OpenAPI spec.
- **Observability**: Integrate minimal logging (Winston), structured events for presence workflows; plan for Sentry or Firebase Crashlytics on mobile.

---

## 4. Next immediate tasks
1. Flesh out detailed UI components (Figma) using the above wireframes.
2. Draft OpenAPI spec to auto-generate Retrofit clients.
3. Scaffold repos using the provided folder structures and bootstrap auth + inventory modules first.

---

## 5. UI component specs (for Figma handoff)

### 5.1 Design system primitives
- **Colors**: Primary `#2D9C5D` (fresh green), Secondary `#FF8A34` (ripe orange), Accent `#FFD166`, Neutrals `#0F1B2B` to `#F4F6F8`.
- **Typography**: Display (Poppins SemiBold 28), Title (Poppins Medium 20), Body (Inter Regular 16), Caption (Inter Medium 13).
- **Elevation tokens**: `e1` (soft shadow for cards), `e2` (floating action chips), `e3` (modal overlays).
- **Spacing scale**: 4-8-12-16-24-32 px. Rounded corners 16 px for cards, 24 px for primary buttons.

### 5.2 Global components
1. **Gradient App Bar** – 64 px tall, left-aligned headline, right icon cluster (notifications, profile). Background gradient shifts based on time (sunrise, midday, dusk palettes).
2. **Smart Chips** – Filter chips with icon + label, state colors (default, selected, alert). Use for category filters and status badges.
3. **Info Ribbon** – Edge-to-edge banner for alerts (e.g., “Vendor 5 mins away”). Auto-dismiss after vendor leaves geofence.
4. **Contextual FAB Dock** – Floating dock with up to two actions (e.g., “Go Live”, “Broadcast Offer”). Expands into radial menu on long press.

### 5.3 Screen-level specs

#### Splash & Onboarding
- Full-bleed illustration; center-aligned CTA button with shadow (e2).
- Permission cards stacked vertically with icon + copy + allow button; progress dots along bottom.
- Voice toggle switch anchored near CTA.

#### Role Selection & Auth
- Two selectable cards (Vendor, Customer) with micro-illustrations; selected state scales to 1.05× and casts e2 shadow.
- OTP input: segmented 6 boxes with auto-advance; “Resend” link anchored right.
- Base-location picker: mini map with draggable pin + text field showing resolved address.

#### Customer Home Map
- Top 60% of screen reserved for Map Compose component with heatmap overlay layer.
- Floating layer list button toggles between vendors, micro-hubs, community events.
- Bottom sheet (snap states: 25%, 60%, full) showing vendor cards; cards include avatar, ETA chip, wishlist icon, “Pre-book” button.

#### Vendor Dashboard
- Hero card summarizing today’s plan; includes timeline chips for stops.
- Inventory composer: table-like list where each row is a card with thumbnail, text fields for qty/price, badge for forecast confidence (Low/Med/High color-coded).
- Presence counter pill pinned below header; tap opens modal with customer acknowledgements.

#### Micro-Hub Scheduler
- Week-view strip at top (scrollable). Selecting a day updates slot grid.
- Slot grid uses color coding (Green=Available, Amber=Pending approval, Red=Full). Tap slot ➜ detail drawer with hub photo, amenities icons, CTA buttons.
- Residents see additional “Reassign vendor” option; vendors see “Request slot” primary button.

#### Collective Ordering & Cart
- Progress bar with tier markers (e.g., 20%, 50%, 100%) labelled with discounts.
- Items list uses accordion groups (Fruits, Vegetables, Specials) for quick scanning.
- Cart summary sticky footer with price breakdown and “Place Pre-book” CTA; toggle switch for real-time notification preference.

#### Presence Assurance Modal
- Vendor view: donut chart showing % of customers confirmed, list of names with status (On the way, asked to wait, cancel). Primary action “Last call” triggers reminder push.
- Customer view: map snapshot, countdown timer, buttons (“I’m coming” primary, “Need 5 mins” secondary, “Cancel” tertiary).
- Animations: subtle pulse on countdown, checkmark confetti when vendor hits target confirmations.

#### Sustainability Insights
- Cards for CO₂ saved, waste prevented, repeat customers – each with iconography and sparkline chart.
- Badge carousel (horizontal) with share icon overlay.
- Timeline list showing daily highlights with icons (leaf = sustainability, heart = community wishlist met, star = high rating day).

### 5.4 Interaction & motion
- Use 200–300 ms ease-in-out transitions between map states and sheets.
- Haptic feedback on critical vendor actions (start route, send last call).
- Skeleton loaders for data-heavy screens, matching component shapes.

---

## 6. OpenAPI specification (v1 draft)

```yaml
openapi: 3.0.3
info:
  title: VendorPulse API
  version: 1.0.0
servers:
  - url: https://api.vendorpulse.local/v1
tags:
  - name: Auth
  - name: Vendors
  - name: Inventory
  - name: Orders
  - name: MicroHubs
  - name: Collective
  - name: Presence
  - name: Insights
paths:
  /auth/request-otp:
    post:
      tags: [Auth]
      summary: Request OTP for login/register
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                phone:
                  type: string
                role:
                  type: string
                  enum: [vendor, customer]
              required: [phone, role]
      responses:
        '200':
          description: OTP sent
  /auth/verify-otp:
    post:
      tags: [Auth]
      summary: Verify OTP and issue JWT
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                phone:
                  type: string
                code:
                  type: string
                role:
                  type: string
              required: [phone, code]
      responses:
        '200':
          description: Auth success
          content:
            application/json:
              schema:
                type: object
                properties:
                  token:
                    type: string
                  refreshToken:
                    type: string
  /vendors:
    get:
      tags: [Vendors]
      summary: List vendors near a location
      parameters:
        - in: query
          name: lat
          schema:
            type: number
        - in: query
          name: lng
          schema:
            type: number
        - in: query
          name: radius
          schema:
            type: number
          description: Radius in km
      responses:
        '200':
          description: Vendor list
  /vendors/{vendorId}/inventory:
    post:
      tags: [Inventory]
      summary: Batch upsert vendor inventory
      parameters:
        - in: path
          name: vendorId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                items:
                  type: array
                  items:
                    $ref: '#/components/schemas/InventoryItemInput'
      responses:
        '200':
          description: Inventory updated
  /orders:
    post:
      tags: [Orders]
      summary: Create pre-book order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderInput'
      responses:
        '201':
          description: Order created
  /orders/{orderId}/presence:
    post:
      tags: [Presence]
      summary: Start or update presence beacon
      parameters:
        - in: path
          name: orderId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  enum: [on_my_way, need_more_time, cancel]
                location:
                  $ref: '#/components/schemas/GeoPoint'
      responses:
        '200':
          description: Presence updated
  /micro-hubs/{hubId}/slots:
    post:
      tags: [MicroHubs]
      summary: Create or update slot reservations
      parameters:
        - in: path
          name: hubId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SlotReservationInput'
      responses:
        '200':
          description: Slot saved
  /collective-orders/{collectiveId}/pledge:
    post:
      tags: [Collective]
      summary: Pledge quantity toward a collective order
      parameters:
        - in: path
          name: collectiveId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                quantity:
                  type: number
                customerId:
                  type: string
              required: [quantity]
      responses:
        '200':
          description: Pledge recorded
  /insights/sustainability:
    get:
      tags: [Insights]
      summary: Fetch sustainability metrics for vendor
      parameters:
        - in: query
          name: vendorId
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Metrics payload
components:
  schemas:
    GeoPoint:
      type: object
      properties:
        lat:
          type: number
        lng:
          type: number
      required: [lat, lng]
    InventoryItemInput:
      type: object
      properties:
        itemId:
          type: string
        name:
          type: string
        category:
          type: string
        unit:
          type: string
        price:
          type: number
        quantity:
          type: number
        expiresAt:
          type: string
          format: date-time
        forecastAccepted:
          type: boolean
      required: [name, unit, price, quantity]
    OrderItemInput:
      type: object
      properties:
        inventoryItemId:
          type: string
        quantity:
          type: number
      required: [inventoryItemId, quantity]
    OrderInput:
      type: object
      properties:
        customerId:
          type: string
        vendorId:
          type: string
        hubId:
          type: string
          nullable: true
        collectiveOrderId:
          type: string
          nullable: true
        deliveryWindow:
          type: string
        paymentMode:
          type: string
          enum: [cod, upi]
        notifyOnArrival:
          type: boolean
        items:
          type: array
          items:
            $ref: '#/components/schemas/OrderItemInput'
      required: [customerId, vendorId, items]
    SlotReservationInput:
      type: object
      properties:
        vendorId:
          type: string
        startAt:
          type: string
          format: date-time
        endAt:
          type: string
          format: date-time
        status:
          type: string
          enum: [requested, confirmed, rejected]
        maxCustomers:
          type: integer
      required: [vendorId, startAt, endAt]
```
