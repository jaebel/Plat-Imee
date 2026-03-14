# Plat-Imee — Backend

The backend server for Plat-Imee, built with **Kotlin** and **Spring Boot**. It handles user authentication, anime data management, watchlist operations, and coordinates recommendation requests between the frontend and the Python microservice.

📄 **[Read the Full Project Report](./Plat-Imee_Final_Report.docx))**

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Kotlin 1.9.25 | Primary language |
| Spring Boot 3.4.2 | Web framework & auto-configuration |
| Gradle (Kotlin DSL) | Build system & dependency management |
| Spring Data JPA | Database abstraction layer |
| Spring Security | Authentication & route protection |
| Spring WebFlux | Reactive HTTP client (for microservice calls) |
| Spring Actuator | Health & monitoring endpoints |
| PostgreSQL | Primary production database |
| H2 | In-memory database for testing |
| BCrypt | Password hashing (via Spring Security) |
| JJWT 0.11.5 | JWT token generation & validation |
| OpenCSV | Parsing `anime.csv` for database seeding |
| dotenv-java | Loading environment variables from `.env` |
| Kotest + Mockk | Testing framework |
| Lombok | Boilerplate reduction |

---

## Project Structure

```
spring-platimee/
├── src/main/kotlin/
│   └── com/platimee/
│       ├── anime/              # Anime controller, service, repository, DTOs
│       ├── user/               # User controller, service, repository, DTOs
│       ├── userAnime/          # Watchlist controller, service, repository, DTOs
│       ├── auth/               # Login, JWT generation & validation
│       └── recommendation/     # Forwards recommendation requests to microservice
├── src/main/resources/
│   ├── application.properties  # DB config, JWT secret, server port
│   └── data/
│       └── anime.csv           # Seed data for anime table
├── src/test/                   # Kotest test suites
├── build.gradle.kts
└── .env                        # Environment variables (not committed)
```

---

## Getting Started

### Prerequisites

- Java 21
- PostgreSQL running locally

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Plat-Imee.git
   cd spring-platimee
   ```

2. **Create a `.env` file** in the project root. The app uses dotenv-java to load environment variables — check `application.properties` for the full list of expected keys. At minimum you'll need:
   ```env
   DB_URL=jdbc:postgresql://localhost:5432/platimee
   DB_USERNAME=YOUR_DB_USER
   DB_PASSWORD=YOUR_DB_PASSWORD
   JWT_SECRET=YOUR_JWT_SECRET
   ```

3. **Build and run:**
   ```bash
   ./gradlew bootRun
   ```

   The server starts on `http://localhost:8080` by default. You can override this by adding `PORT=XXXX` to your `.env`.

> **Note:** On first startup, the `AnimeSeeder` bean automatically populates the `anime` and `genre` tables from `anime.csv`. This is skipped if data already exists.

---

## 🔌 API Endpoints

### Anime

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/anime` | Add anime to the local database |
| `GET` | `/api/v1/anime` | Retrieve all anime |
| `GET` | `/api/v1/anime/{malId}` | Retrieve a specific anime |
| `PATCH` | `/api/v1/anime/{malId}` | Update a specific anime |

### Watchlist (User-Anime)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/user-anime` | Add anime to a user's watchlist |
| `GET` | `/api/v1/user-anime/{id}` | Get a specific watchlist entry |
| `GET` | `/api/v1/user-anime?userId={userId}` | Get all entries for a user |
| `PATCH` | `/api/v1/user-anime/{id}` | Update rating, status, or episodes watched |
| `DELETE` | `/api/v1/user-anime/{id}` | Remove an anime from the watchlist |

### Users

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/users` | Register a new user |
| `GET` | `/api/v1/users` | List all users |
| `GET` | `/api/v1/users/{userId}` | Get a specific user |
| `GET` | `/api/v1/users/me` | Get the currently authenticated user (JWT required) |
| `PATCH` | `/api/v1/users/{userId}` | Update user details |
| `DELETE` | `/api/v1/users/{userId}` | Delete a user account |

### Auth

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Authenticate and receive a JWT token |

### Recommendations

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/recs/{userId}` | Get recommendations for a user (optional `safeSearch` param) |
| `GET` | `/api/v1/recs/me` | Get recommendations for the authenticated user (JWT required) |

---

## Database Schema

The schema centres on five tables:

- **`users`** — User accounts (id, username, email, password hash, timestamps)
- **`anime`** — Anime entries seeded from `anime.csv` and supplemented via Jikan
- **`user_anime`** — Join table linking users to anime with rating, status, and episodes watched
- **`genre`** — Normalised genre entries
- **`anime_genre`** — Many-to-many join between anime and genres

---

## Running Tests

```bash
./gradlew test
```

Tests use an in-memory H2 database via `application-test.yml` and mock Spring Security for authenticated endpoint testing. Coverage spans User, Anime, UserAnime, and Recommendation controllers.
