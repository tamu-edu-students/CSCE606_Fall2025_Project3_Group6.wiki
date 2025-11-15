# Cinematico Database Schema Documentation  

---

# 1️⃣ USERS & AUTHENTICATION

---

## **1. users**
**Purpose:** Stores all user accounts for authentication and personalization.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| email | string | User’s login email; Devise authentication field. |
| encrypted_password | string | Hashed password stored by Devise. |
| username | string | Display handle; must be unique. |
| profile_public | boolean | If false, profile is hidden from others. |
| xp | integer | Experience points for gamification. |
| banned | boolean | If true, user cannot perform actions. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

## **2. email_preferences**
**Purpose:** Controls which email notifications a user receives.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | bigint FK → users | Owner of the settings. |
| new_follower | boolean | Receive email when someone follows you. |
| review_votes | boolean | Email when reviews receive votes. |
| followed_activity | boolean | Email when followed users log movies or review. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

## **3. user_stats**
**Purpose:** Cached analytics for faster profile stats page.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | bigint FK → users | Owner of the stats. |
| total_movies | integer | Total logs count. |
| total_hours | integer | Sum of movie runtimes. |
| total_reviews | integer | Number of reviews created. |
| total_rewatches | integer | Times user rewatched movies. |
| top_genres_json | json | Precomputed top genres list. |
| top_actors_json | json | Precomputed top actors. |
| top_directors_json | json | Precomputed top directors. |
| heatmap_json | json | Watch activity over time. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

# 2️⃣ MOVIES & METADATA (TMDb Cached)

---

## **4. movies**
**Purpose:** Store minimal TMDb movie data for fast lookup.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| tmdb_id | integer | External TMDb ID. |
| title | string | Movie title. |
| overview | text | Short description from TMDb. |
| poster_path | string | Relative poster path (`/abc123.jpg`). |
| release_date | date | Release date. |
| runtime | integer | Runtime in minutes. |
| popularity | float | TMDb popularity score (optional). |
| cached_at | datetime | When TMDb data was last synced. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

## **5. genres**
**Purpose:** List of movie genres.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| name | string | Genre name (“Action”, “Drama”). |

---

## **6. movie_genres**
**Purpose:** Many-to-many mapping between movies and genres.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| movie_id | FK → movies | Linked movie. |
| genre_id | FK → genres | Linked genre. |

---

## **7. people**
**Purpose:** Stores actors, directors, writers (minimal TMDb person data).

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| tmdb_id | integer | TMDb person ID. |
| name | string | Person name. |
| profile_path | string | TMDb profile image path. |

---

## **8. movie_people**
**Purpose:** Links people to movies + role info.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| movie_id | FK → movies | Movie. |
| person_id | FK → people | Person. |
| role | string | “actor”, “director”, “writer”, etc. |
| character | string | Character name (null for crew). |

---

# 3️⃣ WATCH HISTORY & REVIEWS

---

## **9. logs**
**Purpose:** Stores every time a user watches a movie.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | User who watched. |
| movie_id | FK → movies | Movie watched. |
| watched_on | date | Date of watch. |
| rating | integer | User rating (optional). |
| review_text | text | Quick review (optional). |
| rewatch | boolean | True if this was not the first time. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

## **10. tags**
**Purpose:** User-defined labels for logs (e.g., "nostalgic", "rewatch").

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| name | string | Tag label. |

---

## **11. log_tags**
**Purpose:** Many-to-many mapping of logs ↔ tags.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| log_id | FK → logs | Log entry. |
| tag_id | FK → tags | Tag. |

---

## **12. reviews**
**Purpose:** Longform reviews separate from logs (like Letterboxd reviews).

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | Author. |
| movie_id | FK → movies | Movie reviewed. |
| body | text | Full review text. |
| rating | integer | Review rating. |
| cached_score | integer | Net upvotes-downvotes. |
| reported | boolean | Marked inappropriate. |
| created_at | datetime | Timestamp. |
| updated_at | datetime | Timestamp. |

---

## **13. votes**
**Purpose:** Upvotes/downvotes for reviews.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | Voter. |
| review_id | FK → reviews | Review being voted on. |
| value | integer | +1 or -1. |

---

# 4️⃣ SOCIAL

---

## **14. follows**
**Purpose:** User follow graph.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| follower_id | FK → users | User who follows. |
| followed_id | FK → users | User being followed. |
| created_at | datetime | Timestamp. |

---

## **15. lists**
**Purpose:** User-created movie lists.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | Owner. |
| name | string | List title. |
| description | text | Optional description. |
| public | boolean | If false, list is private. |
| created_at | datetime | Timestamp. |

---

## **16. list_items**
**Purpose:** Movies inside user lists.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| list_id | FK → lists | Parent list. |
| movie_id | FK → movies | Included movie. |
| position | integer | Rank or ordering. |

---

# 5️⃣ NOTIFICATIONS

---

## **17. notifications**
**Purpose:** In-app notifications (polymorphic).

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | Recipient. |
| actor_id | integer → users | User who triggered event. |
| notification_type | string | “follow”, “review_vote”, “list_add”, etc. |
| notifiable_type | string | Polymorphic model name. |
| notifiable_id | integer | Target object ID. |
| read | boolean | True if seen. |
| created_at | datetime | Timestamp. |

---

# 6️⃣ ACHIEVEMENTS / GAMIFICATION

---

## **18. achievements**
**Purpose:** List of all achievable badges.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| code | string | Unique identifier (“first_review”). |
| name | string | Badge name. |
| description | text | What the badge means. |
| icon_url | string | Icon path. |

---

## **19. user_achievements**
**Purpose:** Which users earned which badges.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint | Primary key. |
| user_id | FK → users | User who earned it. |
| achievement_id | FK → achievements | Badge earned. |
| earned_at | datetime | When it was earned. |
