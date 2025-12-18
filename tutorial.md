# Complete Tutorial: Building a RealWorld Blog Application with Rust, Actix-web, and Diesel

## Introduction

Welcome to this comprehensive tutorial on building a RealWorld blog application using Rust, Actix-web, and Diesel. As the author of this tutorial, I'll guide you through every aspect of this sophisticated web application that implements the RealWorld API specification. This application provides functionality for user registration, authentication, article creation, comments, favorites, and following other users.

<screenshot>The complete project structure showing all Rust files, configuration files, Docker setup, and migration scripts</screenshot>

## Project Architecture Overview

The application follows a clean architecture pattern with distinct layers designed for maintainability and scalability:

1. **Main Entry Point** (`src/main.rs`): Initializes the application and sets up the HTTP server
2. **Application Layer** (`src/app/`): Contains the core application logic
   - **Drivers** (`src/app/drivers/`): Handles HTTP concerns like routing and middleware
   - **Features** (`src/app/features/`): Business logic organized by domain features
3. **Utilities** (`src/utils/`): Common utilities like database connections, token handling, etc.
4. **Core Modules** (`src/constants.rs`, `src/error.rs`, `src/schema.rs`): Configuration, error handling, and database schema

<screenshot>Architecture diagram showing the relationship between layers and modules</screenshot>

## Dependencies Analysis

Let's examine the key dependencies defined in `Cargo.toml`:

```toml
[dependencies]
# Actix Web is a powerful, pragmatic, and extremely fast web framework for Rust
actix-web = { version = "4.3" }

# A safe, extensible ORM and Query Builder for PostgreSQL, SQLite, and MySQL
diesel = { version = "2.1.0", features = [
  "r2d2",
  "postgres",
  "chrono",
  "uuid",
  "serde_json",
] }

# Create and decode JWTs in a strongly typed way.
jsonwebtoken = { version = "8.3" }

# A generic serialization/deserialization framework
serde = { version = "1.0", features = ["derive"] }

# A JSON serialization file format
serde_json = { version = "1.0" }

# A `dotenv` implementation for Rust
dotenv = { version = "0.15" }

# Date and time library for Rust
chrono = { version = "0.4", features = ["serde"] }

# Easily hash and verify passwords using bcrypt
bcrypt = { version = "0.14.0" }

# A lightweight logging facade for Rust
log = { version = "0.4.17" }

# A logging implementation for `log` which is configured via an environment variable.
env_logger = { version = "0.10.0" }

# Flexible concrete Error type built on std::error::Error
anyhow = { version = "1.0" }

# derive(Error)
thiserror = { version = "1.0" }

# An implementation of futures and streams featuring zero allocations, composability, and iteration.
futures = { version = "0.3" }

# Cross-Origin Resource Sharing (CORS) controls for Actix Web
actix-cors = { version = "0.6.4" }

# Convert strings into any case
convert_case = { version = "0.6.0" }

# A library to generate and parse UUIDs.
[dependencies.uuid]
version = "1.3.3"
features = ["serde", "v4"]
```

Each dependency serves a specific purpose:
- `actix-web` handles HTTP server functionality and routing
- `diesel` provides database operations with compile-time checks
- `jsonwebtoken` manages JWT authentication
- `serde` handles serialization/deserialization
- `bcrypt` secures password storage
- `uuid` generates unique identifiers
- `log` and `env_logger` provide application logging
- `anyhow` and `thiserror` handle error management

## Main Application Entry Point

The `src/main.rs` file initializes the application:

```rust
#[macro_use]
extern crate diesel;

#[macro_use]
extern crate log;

use actix_web::middleware::Logger;
use actix_web::{App, HttpServer};
mod app;
mod constants;
mod error;
mod schema;
mod utils;

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("start conduit server...");
    std::env::set_var("RUST_LOG", "actix_web=trace");
    env_logger::init();

    let state = {
        let pool = utils::db::establish_connection();
        use app::drivers::middlewares::state::AppState;
        AppState::new(pool)
    };

    HttpServer::new(move || {
        App::new()
            .wrap(Logger::default())
            .app_data(actix_web::web::Data::new(state.clone()))
            .wrap(app::drivers::middlewares::cors::cors())
            .wrap(app::drivers::middlewares::auth::Authentication)
            .configure(app::drivers::routes::api)
    })
    .bind(constants::BIND)?
    .run()
    .await
}
```

This file sets up:
- Database connection pool
- Application state with dependency injection container
- CORS middleware for cross-origin requests
- Authentication middleware
- API routes configuration
- HTTP server binding to the port specified in constants

## Constants and Configuration

The `src/constants.rs` file defines important application settings:

```rust
pub const BIND: &str = "0.0.0.0:8080";

pub mod env_key {
    pub const DATABASE_URL: &str = "DATABASE_URL";
    pub const JWT_SECRET: &str = "JWT_SECRET";
}

pub const AUTHORIZATION: &str = "authorization";
```

These constants ensure consistent configuration across the application.

## Error Handling System

The `src/error.rs` file implements a comprehensive error handling system using `thiserror`:

```rust
use actix_web::{HttpResponse, ResponseError};
use serde::ser::{Serialize, Serializer};
use serde_json::json;
use std::fmt;

#[derive(Debug)]
pub enum AppError {
    InternalServerError(serde_json::Value),
    Unauthorized(serde_json::Value),
    BadRequest(serde_json::Value),
    NotFound(serde_json::Value),
    Conflict(serde_json::Value),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match *self {
            AppError::InternalServerError(ref err) => write!(f, "Internal Server Error: {}", err),
            AppError::Unauthorized(ref err) => write!(f, "Unauthorized: {}", err),
            AppError::BadRequest(ref err) => write!(f, "Bad Request: {}", err),
            AppError::NotFound(ref err) => write!(f, "Not Found: {}", err),
            AppError::Conflict(ref err) => write!(f, "Conflict: {}", err),
        }
    }
}

impl Serialize for AppError {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: Serializer,
    {
        match *self {
            AppError::InternalServerError(ref err) => err.serialize(serializer),
            AppError::Unauthorized(ref err) => err.serialize(serializer),
            AppError::BadRequest(ref err) => err.serialize(serializer),
            AppError::NotFound(ref err) => err.serialize(serializer),
            AppError::Conflict(ref err) => err.serialize(serializer),
        }
    }
}

impl ResponseError for AppError {
    fn error_response(&self) -> HttpResponse {
        match *self {
            AppError::InternalServerError(_) => {
                HttpResponse::InternalServerError().json(self)
            }
            AppError::Unauthorized(_) => HttpResponse::Unauthorized().json(self),
            AppError::BadRequest(_) => HttpResponse::BadRequest().json(self),
            AppError::NotFound(_) => HttpResponse::NotFound().json(self),
            AppError::Conflict(_) => HttpResponse::Conflict().json(self),
        }
    }
}
```

This implementation ensures consistent error responses throughout the application.

## Database Schema and Migrations

The `src/schema.rs` file defines the database schema using Diesel's macro system:

```rust
table! {
    articles (id) {
        id -> Int4,
        slug -> Varchar,
        title -> Varchar,
        description -> Text,
        body -> Text,
        tag_list -> Array<Text>,
        favorited -> Bool,
        favorites_count -> Int4,
        author_id -> Int4,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

table! {
    comments (id) {
        id -> Int4,
        body -> Text,
        article_id -> Int4,
        author_id -> Int4,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

table! {
    favorites (id) {
        id -> Int4,
        user_id -> Int4,
        article_id -> Int4,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

table! {
    follows (id) {
        id -> Int4,
        follower_id -> Int4,
        followee_id -> Int4,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

table! {
    tags (id) {
        id -> Int4,
        tag -> Varchar,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

table! {
    users (id) {
        id -> Int4,
        email -> Varchar,
        username -> Varchar,
        password -> Varchar,
        bio -> Nullable<Text>,
        image -> Nullable<Varchar>,
        created_at -> Timestamp,
        updated_at -> Timestamp,
    }
}

joinable!(articles -> users (author_id));
joinable!(comments -> articles (article_id));
joinable!(comments -> users (author_id));
joinable!(favorites -> articles (article_id));
joinable!(favorites -> users (user_id));
joinable!(follows -> users (follower_id));
joinable!(follows -> users (followee_id));

allow_tables_to_appear_in_same_query!(
    articles,
    comments,
    favorites,
    follows,
    tags,
    users,
);
```

This schema defines the relationships between all entities in the application.

## Database Connection Management

The `src/utils/db.rs` file manages database connections:

```rust
use crate::constants::env_key;
use diesel::pg::PgConnection;
use diesel::r2d2::{ConnectionManager, Pool, PoolError};
use dotenv::dotenv;
use std::env;

pub type DbPool = Pool<ConnectionManager<PgConnection>>;

fn init_pool(database_url: &str) -> Result<DbPool, PoolError> {
    let manager = ConnectionManager::<PgConnection>::new(database_url);
    Pool::builder().build(manager)
}

pub fn establish_connection() -> DbPool {
    dotenv().ok();
    let database_url = env::var(env_key::DATABASE_URL).expect("DATABASE_URL must be set");
    init_pool(&database_url).expect("Failed to create pool")
}
```

This file creates a connection pool for efficient database access.

## Feature Organization

The application organizes business logic by feature in `src/app/features/`. Each feature contains:

- `controllers.rs`: Handles HTTP requests and responses
- `entities.rs`: Defines data structures and business objects
- `repositories.rs`: Manages database operations
- `usecases.rs`: Implements business logic
- `presenters.rs`: Formats data for API responses
- `requests.rs`: Defines request validation structures

Let's look at the user feature as an example:

### User Feature Structure

The user feature handles authentication and user management:

**Controllers** (`src/app/features/user/controllers.rs`):
```rust
use super::entities::UpdateUser;
use super::requests;
use crate::app::drivers::middlewares::auth;
use crate::app::drivers::middlewares::state::AppState;
use crate::utils::api::ApiResponse;
use actix_web::{web, HttpRequest};

pub async fn signin(state: web::Data<AppState>, form: web::Json<requests::Signin>) -> ApiResponse {
    state
        .di_container
        .user_usecase
        .signin(&form.user.email, &form.user.password)
}

pub async fn signup(state: web::Data<AppState>, form: web::Json<requests::Signup>) -> ApiResponse {
    state.di_container.user_usecase.signup(
        &form.user.email,
        &form.user.username,
        &form.user.password,
    )
}

pub async fn me(state: web::Data<AppState>, req: HttpRequest) -> ApiResponse {
    let current_user = auth::get_current_user(&req)?;
    state.di_container.user_usecase.get_token(&current_user)
}

pub async fn update(
    state: web::Data<AppState>,
    req: HttpRequest,
    form: web::Json<requests::Update>,
) -> ApiResponse {
    let current_user = auth::get_current_user(&req)?;
    state.di_container.user_usecase.update_user(
        current_user.id,
        UpdateUser {
            email: form.user.email.clone(),
            username: form.user.username.clone(),
            password: form.user.password.clone(),
            image: form.user.image.clone(),
            bio: form.user.bio.clone(),
        },
    )
}
```

## Authentication System

The authentication middleware in `src/app/drivers/middlewares/auth.rs` implements JWT-based authentication:

```rust
pub struct Authentication;

impl<S, B> Transform<S, ServiceRequest> for Authentication
where
    S: Service<ServiceRequest, Response = ServiceResponse<B>, Error = Error>,
    S::Future: 'static,
    B: 'static,
{
    type Response = ServiceResponse<EitherBody<B>>;
    type Error = Error;
    type InitError = ();
    type Transform = AuthenticationMiddleware<S>;
    type Future = Ready<Result<Self::Transform, Self::InitError>>;

    fn new_transform(&self, service: S) -> Self::Future {
        ok(AuthenticationMiddleware { service })
    }
}

// Implementation continues...
```

The middleware skips authentication for certain routes like health checks, user registration, and login endpoints.

## Dependency Injection Container

The `src/utils/di.rs` file implements a dependency injection container:

```rust
#[derive(Clone)]
pub struct DiContainer {
    /**
     * User
     */
    pub user_repository: UserRepositoryImpl,
    pub user_usecase: UserUsecase,
    pub user_presenter: UserPresenterImpl,

    /**
     * Profile
     */
    pub profile_repository: ProfileRepositoryImpl,
    pub profile_presenter: ProfilePresenterImpl,
    pub profile_usecase: ProfileUsecase,

    /**
     * Favorite
     */
    pub favorite_repository: FavoriteRepositoryImpl,
    pub favorite_presenter: FavoritePresenterImpl,
    pub favorite_usecase: FavoriteUsecase,

    /**
     * Article
     */
    pub article_repository: ArticleRepositoryImpl,
    pub article_presenter: ArticlePresenterImpl,
    pub article_usecase: ArticleUsecase,

    /**
     * Tag
     */
    pub tag_repository: TagRepositoryImpl,
    pub tag_presenter: TagPresenterImpl,
    pub tag_usecase: TagUsecase,

    /**
     * Comment
     */
    pub comment_repository: CommentRepositoryImpl,
    pub comment_presenter: CommentPresenterImpl,
    pub comment_usecase: CommentUsecase,
}

impl DiContainer {
    pub fn new(pool: &DbPool) -> Self {
        // Repository initialization
        let user_repository = UserRepositoryImpl::new(pool.clone());
        let profile_repository = ProfileRepositoryImpl::new(pool.clone());
        let favorite_repository = FavoriteRepositoryImpl::new(pool.clone());
        let article_repository = ArticleRepositoryImpl::new(pool.clone());
        let tag_repository = TagRepositoryImpl::new(pool.clone());
        let comment_repository = CommentRepositoryImpl::new(pool.clone());

        // Presenter initialization
        let user_presenter = UserPresenterImpl::new();
        let profile_presenter = ProfilePresenterImpl::new();
        let favorite_presenter = FavoritePresenterImpl::new();
        let article_presenter = ArticlePresenterImpl::new();
        let tag_presenter = TagPresenterImpl::new();
        let comment_presenter = CommentPresenterImpl::new();

        // Usecase initialization with dependencies
        let user_usecase = UserUsecase::new(
            Arc::new(user_repository.clone()),
            Arc::new(user_presenter.clone()),
        );
        let profile_usecase = ProfileUsecase::new(
            Arc::new(profile_repository.clone()),
            Arc::new(user_repository.clone()),
            Arc::new(profile_presenter.clone()),
        );
        let favorite_usecase = FavoriteUsecase::new(
            Arc::new(favorite_repository.clone()),
            Arc::new(favorite_presenter.clone()),
            Arc::new(article_repository.clone()),
        );
        let article_usecase = ArticleUsecase::new(
            Arc::new(article_repository.clone()),
            Arc::new(article_presenter.clone()),
        );
        let tag_usecase = TagUsecase::new(
            Arc::new(tag_repository.clone()),
            Arc::new(tag_presenter.clone()),
        );
        let comment_usecase = CommentUsecase::new(
            Arc::new(comment_repository.clone()),
            Arc::new(comment_presenter.clone()),
        );

        Self {
            // User
            user_repository,
            user_usecase,
            user_presenter,

            // Profile
            profile_presenter,
            profile_repository,
            profile_usecase,

            // Favorite
            favorite_repository,
            favorite_presenter,
            favorite_usecase,

            // Article
            article_repository,
            article_presenter,
            article_usecase,

            // Tag
            tag_repository,
            tag_presenter,
            tag_usecase,

            // Comment
            comment_repository,
            comment_presenter,
            comment_usecase,
        }
    }
}
```

This container ensures proper instantiation and dependency management across the application.

## API Routes Configuration

The `src/app/drivers/routes.rs` file defines all API endpoints:

```rust
pub fn api(cfg: &mut web::ServiceConfig) {
    cfg.service(
        web::scope("/api")
            .service(
                web::scope("/healthcheck")
                    .route("", get().to(app::features::healthcheck::controllers::index)),
            )
            .service(
                web::scope("/tags").route("", get().to(app::features::tag::controllers::index)),
            )
            .service(
                web::scope("/users")
                    .route(
                        "/login",
                        post().to(app::features::user::controllers::signin),
                    )
                    .route("", post().to(app::features::user::controllers::signup)),
            )
            .service(
                web::scope("/user")
                    .route("", get().to(app::features::user::controllers::me))
                    .route("", put().to(app::features::user::controllers::update)),
            )
            .service(
                web::scope("/profiles")
                    .route(
                        "/{username}",
                        get().to(app::features::profile::controllers::show),
                    )
                    .route(
                        "/{username}/follow",
                        post().to(app::features::profile::controllers::follow),
                    )
                    .route(
                        "/{username}/follow",
                        delete().to(app::features::profile::controllers::unfollow),
                    ),
            )
            .service(
                web::scope("/articles")
                    .route("/feed", get().to(app::features::article::controllers::feed))
                    .route("", get().to(app::features::article::controllers::index))
                    .route("", post().to(app::features::article::controllers::create))
                    .service(
                        web::scope("/{article_title_slug}")
                            .route("", get().to(app::features::article::controllers::show))
                            .route("", put().to(app::features::article::controllers::update))
                            .route("", delete().to(app::features::article::controllers::delete))
                            .service(
                                web::scope("/favorite")
                                    .route(
                                        "",
                                        post().to(app::features::favorite::controllers::favorite),
                                    )
                                    .route(
                                        "",
                                        delete()
                                            .to(app::features::favorite::controllers::unfavorite),
                                    ),
                            )
                            .service(
                                web::scope("/comments")
                                    .route("", get().to(app::features::comment::controllers::index))
                                    .route(
                                        "",
                                        post().to(app::features::comment::controllers::create),
                                    )
                                    .route(
                                        "/{comment_id}",
                                        delete().to(app::features::comment::controllers::delete),
                                    ),
                            ),
                    ),
            ),
    );
}
```

This file maps HTTP methods and paths to controller functions.

## Docker and Deployment Setup

The `Dockerfile` configures the build environment:

```dockerfile
FROM rust:1.74-slim

WORKDIR /app

COPY . .

# Upgrade the system and install dependencies for PostgreSQL
RUN apt-get update && \
  apt-get upgrade -y -o DPkg::Options::="--force-confold" && \
  apt-get install -y -o DPkg::Options::="--force-confold" \
  curl unzip build-essential pkg-config libssl-dev \
  postgresql-client libpq-dev

# Install cargo-watch
RUN cargo install cargo-watch

# Install diesel_cli for PostgreSQL
RUN cargo install diesel_cli --no-default-features --features "postgres"
```

The `compose.yaml` file orchestrates the application and database:

```yaml
services:
  app:
    container_name: app
    build: .
    command: 'bash -c "diesel setup && cargo watch --exec run"'
    volumes:
      - .:/app
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/realworld-rust-actix-web
  db:
    container_name: db
    image: "postgres:14.0-alpine"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d ${POSTGRES_DB} -U ${POSTGRES_USER}"]
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: realworld-rust-actix-web
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
```

## Running the Application

To run this application, you'll need Docker and docker-compose installed. Simply run:

```bash
docker-compose up
```

The application will be accessible at http://localhost:8080.

For development, the setup uses `cargo watch` to automatically rebuild and restart the application when changes are detected.

## Testing and Endpoints

The application includes extensive API testing capabilities with Postman collection in `e2e/Conduit.postman_collection.json` and OpenAPI specification in `e2e/openapi.yml`.

Key API endpoints include:
- User registration and login
- Article creation, listing, and modification
- Comment functionality
- Following users
- Favoriting articles
- Profile management

<screenshot>Postman collection showing all available API endpoints</screenshot>

## Migration Scripts

The application uses Diesel migrations stored in the `migrations/` directory:
- `00000000000000_diesel_initial_setup/`: Initial Diesel setup
- `2021-10-21-064114_create_users/`: Creates users table
- `2021-10-24-020751_create_follows/`: Creates follows table
- `2021-10-24-230744_create_articles/`: Creates articles table
- `2021-10-25-170453_create_tags/`: Creates tags table
- `2021-10-29-195721_create_comments/`: Creates comments table
- `2021-10-29-224838_create_favorites/`: Creates favorites table

## Utility Functions

The `src/utils/` directory contains various helper modules:
- `api.rs`: API response formatting
- `converter.rs`: Data conversion utilities
- `date.rs`: Date and time utilities
- `hasher.rs`: Password hashing functions
- `token.rs`: JWT token creation and verification
- `uuid.rs`: UUID generation utilities

## Conclusion

This RealWorld blog application demonstrates how to build a robust web API using Rust's safety features and performance while maintaining clean architecture principles. The modular design makes it easy to extend and maintain, with clear separation of concerns between HTTP handling, business logic, and data access.

The application leverages modern Rust tools and patterns, including:
- Async programming with Actix-web
- Type-safe database operations with Diesel
- Clean architecture with dependency injection
- Comprehensive error handling
- JWT-based authentication
- Docker-based deployment

For developers looking to build production-ready Rust web applications, this project serves as an excellent reference for best practices and architectural patterns.