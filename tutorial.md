# Полное руководство: Создание блог-приложения RealWorld с использованием Rust, Actix-web и Diesel

## Введение

Добро пожаловать в это исчерпывающее руководство по созданию блог-приложения RealWorld с использованием Rust, Actix-web и Diesel. Как автор этого руководства, я проведу вас через каждый аспект этого сложного веб-приложения, которое реализует спецификацию RealWorld API. Приложение предоставляет функциональность для регистрации пользователей, аутентификации, создания статей, комментариев, избранного и подписки на других пользователей.

<screenshot>Полная структура проекта, показывающая все файлы Rust, конфигурационные файлы, настройку Docker и скрипты миграции</screenshot>

## Обзор архитектуры проекта

Приложение следует принципам чистой архитектуры с отдельными уровнями, предназначенными для поддержки и масштабируемости:

1. **Главная точка входа** (`src/main.rs`): Инициализирует приложение и настраивает HTTP-сервер
2. **Уровень приложения** (`src/app/`): Содержит основную логику приложения
   - **Драйверы** (`src/app/drivers/`): Обрабатывает вопросы HTTP, такие как маршрутизация и промежуточное ПО
   - **Функции** (`src/app/features/`): Бизнес-логика, организованная по доменным функциям
3. **Утилиты** (`src/utils/`): Общие утилиты, такие как подключения к базе данных, обработка токенов и т.д.
4. **Основные модули** (`src/constants.rs`, `src/error.rs`, `src/schema.rs`): Конфигурация, обработка ошибок и схема базы данных

<screenshot>Диаграмма архитектуры, показывающая отношения между уровнями и модулями</screenshot>

## Анализ зависимостей

Давайте рассмотрим ключевые зависимости, определенные в `Cargo.toml`:

```toml
[dependencies]
# Actix Web - мощный, практичный и чрезвычайно быстрый веб-фреймворк для Rust
actix-web = { version = "4.3" }

# Безопасный, расширяемый ORM и конструктор запросов для PostgreSQL, SQLite и MySQL
diesel = { version = "2.1.0", features = [
  "r2d2",
  "postgres",
  "chrono",
  "uuid",
  "serde_json",
] }

# Создание и декодирование JWT в строго типизированном виде.
jsonwebtoken = { version = "8.3" }

# Общая платформа сериализации/десериализации
serde = { version = "1.0", features = ["derive"] }

# Формат файла JSON сериализации
serde_json = { version = "1.0" }

# Реализация `dotenv` для Rust
dotenv = { version = "0.15" }

# Библиотека даты и времени для Rust
chrono = { version = "0.4", features = ["serde"] }

# Простое хэширование и проверка паролей с помощью bcrypt
bcrypt = { version = "0.14.0" }

# Легкий фасад логирования для Rust
log = { version = "0.4.17" }

# Реализация логирования для `log`, которая настраивается через переменную окружения.
env_logger = { version = "0.10.0" }

# Гибкий конкретный тип ошибки, построенный на std::error::Error
anyhow = { version = "1.0" }

# derive(Error)
thiserror = { version = "1.0" }

# Реализация futures и streams с нулевыми выделениями памяти, композицией и итерацией.
futures = { version = "0.3" }

# Управление совместным использованием ресурсов между источниками (CORS) для Actix Web
actix-cors = { version = "0.6.4" }

# Преобразование строк в любой регистр
convert_case = { version = "0.6.0" }

# Библиотека для генерации и разбора UUID.
[dependencies.uuid]
version = "1.3.3"
features = ["serde", "v4"]
```

Каждая зависимость служит определенной цели:
- `actix-web` обрабатывает функциональность HTTP-сервера и маршрутизацию
- `diesel` обеспечивает операции с базой данных с проверками во время компиляции
- `jsonwebtoken` управляет аутентификацией JWT
- `serde` обрабатывает сериализацию/десериализацию
- `bcrypt` защищает хранение паролей
- `uuid` генерирует уникальные идентификаторы
- `log` и `env_logger` обеспечивают ведение журнала приложения
- `anyhow` и `thiserror` обрабатывают управление ошибками

## Главная точка входа приложения

Файл `src/main.rs` инициализирует приложение:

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

Этот файл настраивает:
- Пул соединений с базой данных
- Состояние приложения с контейнером внедрения зависимостей
- Промежуточное ПО CORS для кросс-доменных запросов
- Промежуточное ПО аутентификации
- Конфигурацию маршрутов API
- Привязку HTTP-сервера к порту, указанному в константах

## Константы и конфигурация

Файл `src/constants.rs` определяет важные настройки приложения:

```rust
pub const BIND: &str = "0.0.0.0:8080";

pub mod env_key {
    pub const DATABASE_URL: &str = "DATABASE_URL";
    pub const JWT_SECRET: &str = "JWT_SECRET";
}

pub const AUTHORIZATION: &str = "authorization";
```

Эти константы обеспечивают согласованную конфигурацию во всем приложении.

## Система обработки ошибок

Файл `src/error.rs` реализует комплексную систему обработки ошибок с использованием `thiserror`:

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
            AppError::InternalServerError(ref err) => write!(f, "Внутренняя ошибка сервера: {}", err),
            AppError::Unauthorized(ref err) => write!(f, "Неавторизованный доступ: {}", err),
            AppError::BadRequest(ref err) => write!(f, "Неверный запрос: {}", err),
            AppError::NotFound(ref err) => write!(f, "Не найдено: {}", err),
            AppError::Conflict(ref err) => write!(f, "Конфликт: {}", err),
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

Эта реализация обеспечивает согласованные ответы об ошибках во всем приложении.

## Схема базы данных и миграции

Файл `src/schema.rs` определяет схему базы данных с использованием макросов Diesel:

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

Эта схема определяет отношения между всеми сущностями в приложении.

## Управление соединением с базой данных

Файл `src/utils/db.rs` управляет соединениями с базой данных:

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

Этот файл создает пул соединений для эффективного доступа к базе данных.

## Организация функций

Приложение организует бизнес-логику по функциям в `src/app/features/`. Каждая функция содержит:

- `controllers.rs`: Обрабатывает HTTP-запросы и ответы
- `entities.rs`: Определяет структуры данных и бизнес-объекты
- `repositories.rs`: Управляет операциями с базой данных
- `usecases.rs`: Реализует бизнес-логику
- `presenters.rs`: Форматирует данные для ответов API
- `requests.rs`: Определяет структуры проверки запросов

Давайте рассмотрим в качестве примера функцию пользователя:

### Структура функции пользователя

Функция пользователя обрабатывает аутентификацию и управление пользователями:

**Контроллеры** (`src/app/features/user/controllers.rs`):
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

## Система аутентификации

Промежуточное ПО аутентификации в `src/app/drivers/middlewares/auth.rs` реализует аутентификацию на основе JWT:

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

// Дальнейшая реализация...
```

Промежуточное ПО пропускает аутентификацию для определенных маршрутов, таких как проверки работоспособности, регистрация пользователей и вход в систему.

## Контейнер внедрения зависимостей

Файл `src/utils/di.rs` реализует контейнер внедрения зависимостей:

```rust
#[derive(Clone)]
pub struct DiContainer {
    /**
     * Пользователь
     */
    pub user_repository: UserRepositoryImpl,
    pub user_usecase: UserUsecase,
    pub user_presenter: UserPresenterImpl,

    /**
     * Профиль
     */
    pub profile_repository: ProfileRepositoryImpl,
    pub profile_presenter: ProfilePresenterImpl,
    pub profile_usecase: ProfileUsecase,

    /**
     * Избранное
     */
    pub favorite_repository: FavoriteRepositoryImpl,
    pub favorite_presenter: FavoritePresenterImpl,
    pub favorite_usecase: FavoriteUsecase,

    /**
     * Статья
     */
    pub article_repository: ArticleRepositoryImpl,
    pub article_presenter: ArticlePresenterImpl,
    pub article_usecase: ArticleUsecase,

    /**
     * Тег
     */
    pub tag_repository: TagRepositoryImpl,
    pub tag_presenter: TagPresenterImpl,
    pub tag_usecase: TagUsecase,

    /**
     * Комментарий
     */
    pub comment_repository: CommentRepositoryImpl,
    pub comment_presenter: CommentPresenterImpl,
    pub comment_usecase: CommentUsecase,
}

impl DiContainer {
    pub fn new(pool: &DbPool) -> Self {
        // Инициализация репозитория
        let user_repository = UserRepositoryImpl::new(pool.clone());
        let profile_repository = ProfileRepositoryImpl::new(pool.clone());
        let favorite_repository = FavoriteRepositoryImpl::new(pool.clone());
        let article_repository = ArticleRepositoryImpl::new(pool.clone());
        let tag_repository = TagRepositoryImpl::new(pool.clone());
        let comment_repository = CommentRepositoryImpl::new(pool.clone());

        // Инициализация презентеров
        let user_presenter = UserPresenterImpl::new();
        let profile_presenter = ProfilePresenterImpl::new();
        let favorite_presenter = FavoritePresenterImpl::new();
        let article_presenter = ArticlePresenterImpl::new();
        let tag_presenter = TagPresenterImpl::new();
        let comment_presenter = CommentPresenterImpl::new();

        // Инициализация юзкейсов с зависимостями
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

Этот контейнер обеспечивает правильную инициализацию и управление зависимостями во всем приложении.

## Конфигурация маршрутов API

Файл `src/app/drivers/routes.rs` определяет все конечные точки API:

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

Этот файл сопоставляет HTTP-методы и пути с функциями контроллера.

## Настройка Docker и развертывания

Файл `Dockerfile` настраивает среду сборки:

```dockerfile
FROM rust:1.74-slim

WORKDIR /app

COPY . .

# Обновление системы и установка зависимостей для PostgreSQL
RUN apt-get update && \
  apt-get upgrade -y -o DPkg::Options::="--force-confold" && \
  apt-get install -y -o DPkg::Options::="--force-confold" \
  curl unzip build-essential pkg-config libssl-dev \
  postgresql-client libpq-dev

# Установка cargo-watch
RUN cargo install cargo-watch

# Установка diesel_cli для PostgreSQL
RUN cargo install diesel_cli --no-default-features --features "postgres"
```

Файл `compose.yaml` управляет приложением и базой данных:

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

## Запуск приложения

Для запуска этого приложения вам понадобится установленный Docker и docker-compose. Просто выполните:

```bash
docker-compose up
```

Приложение будет доступно по адресу http://localhost:8080.

Для разработки настройка использует `cargo watch` для автоматической пересборки и перезапуска приложения при обнаружении изменений.

## Тестирование и конечные точки

Приложение включает в себя обширные возможности тестирования API с коллекцией Postman в `e2e/Conduit.postman_collection.json` и спецификацией OpenAPI в `e2e/openapi.yml`.

Ключевые конечные точки API включают:
- Регистрация и вход пользователя
- Создание, список и изменение статей
- Функциональность комментариев
- Подписка на пользователей
- Добавление статей в избранное
- Управление профилем

<screenshot>Коллекция Postman, показывающая все доступные конечные точки API</screenshot>

## Скрипты миграции

Приложение использует миграции Diesel, хранящиеся в каталоге `migrations/`:
- `00000000000000_diesel_initial_setup/`: Начальная настройка Diesel
- `2021-10-21-064114_create_users/`: Создает таблицу пользователей
- `2021-10-24-020751_create_follows/`: Создает таблицу подписок
- `2021-10-24-230744_create_articles/`: Создает таблицу статей
- `2021-10-25-170453_create_tags/`: Создает таблицу тегов
- `2021-10-29-195721_create_comments/`: Создает таблицу комментариев
- `2021-10-29-224838_create_favorites/`: Создает таблицу избранного

## Вспомогательные функции

Каталог `src/utils/` содержит различные вспомогательные модули:
- `api.rs`: Форматирование ответов API
- `converter.rs`: Утилиты преобразования данных
- `date.rs`: Утилиты даты и времени
- `hasher.rs`: Функции хеширования паролей
- `token.rs`: Создание и проверка токенов JWT
- `uuid.rs`: Утилиты генерации UUID

## Заключение

Это приложение блога RealWorld демонстрирует, как создать надежный веб-API, используя функции безопасности и производительность Rust, при этом сохраняя принципы чистой архитектуры. Модульный дизайн облегчает расширение и обслуживание, с четким разделением ответственности между обработкой HTTP, бизнес-логикой и доступом к данным.

Приложение использует современные инструменты и шаблоны Rust, включая:
- Асинхронное программирование с Actix-web
- Типобезопасные операции с базой данных с Diesel
- Чистую архитектуру с внедрением зависимостей
- Комплексную обработку ошибок
- Аутентификацию на основе JWT
- Развертывание на основе Docker

Для разработчиков, желающих создавать готовые к производству веб-приложения на Rust, этот проект служит отличным примером лучших практик и архитектурных шаблонов.