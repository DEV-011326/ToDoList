## Phase 0 — Setup

### Backend Laravel

```bash
composer create-project laravel/laravel todolist-back
cd todolist-back

cp .env.example .env
php artisan key:generate

# config DB f .env

php artisan migrate

# Sanctum
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

---

### Frontend React

```bash
npm create vite@latest todolist-front
cd todolist-front
npm install

npm install axios
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

---

## Phase 1 — Auth

```bash
php artisan make:controller AuthController
```

routes `api.php`

```php
Route::post('/register', [AuthController::class, 'register']);
Route::post('/login', [AuthController::class, 'login']);
Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:sanctum');
```

Frontend:

```bash
mkdir src/pages
touch src/pages/Login.jsx
touch src/pages/Register.jsx
```

---

## Phase 2 — Profile

```bash
php artisan make:controller ProfileController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/profile', [ProfileController::class, 'show']);
    Route::put('/profile', [ProfileController::class, 'update']);
});
```

---

## Phase 3 — Todos

```bash
php artisan make:model Todo -m
```

migration:

```bash
php artisan migrate
```

```bash
php artisan make:controller TodoController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('todos', TodoController::class);
});
```

Frontend:

```bash
touch src/pages/Home.jsx
```

---

## Phase 4 — Groups

```bash
php artisan make:model GroupTodo -m
php artisan make:migration create_group_user_table
```

```bash
php artisan migrate
```

```bash
php artisan make:controller GroupController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/groups', [GroupController::class, 'create']);
    Route::post('/groups/join', [GroupController::class, 'joinByCode']);
    Route::get('/groups', [GroupController::class, 'myGroups']);
});
```

---

## Phase 5 — Group Todos

```bash
php artisan make:migration create_group_todo_items_table
php artisan migrate
```

```bash
php artisan make:controller GroupTodoController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/groups/{id}/todos', [GroupTodoController::class, 'addTodoToGroup']);
    Route::get('/groups/{id}/todos', [GroupTodoController::class, 'getGroupTodos']);
});
```

Frontend:

```bash
touch src/pages/GroupPage.jsx
```

---

## Phase 6 — Community

```bash
php artisan make:model Post -m
php artisan make:model Comment -m
php artisan migrate
```

```bash
php artisan make:controller PostController
php artisan make:controller CommentController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/posts', [PostController::class, 'index']);
    Route::post('/posts', [PostController::class, 'store']);

    Route::post('/posts/{id}/comments', [CommentController::class, 'store']);
});
```

Frontend:

```bash
touch src/pages/Community.jsx
```

---

## Phase 7 — Notifications

```bash
php artisan make:model Notification -m
php artisan migrate
```

```bash
php artisan make:controller NotificationController
```

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/notifications', [NotificationController::class, 'index']);
    Route::post('/notifications/read', [NotificationController::class, 'markAsRead']);
});
```

---

## Phase 8 — Search

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/groups/search/{code}', [GroupController::class, 'search']);
});
```

Frontend:

* input search f Home.jsx

---

## Phase 9 — Admin

```bash
php artisan make:middleware RoleMiddleware
```

register f Kernel

```bash
php artisan make:controller AdminController
```

routes:

```php
Route::middleware(['auth:sanctum','role:admin'])->group(function () {
    Route::get('/admin/users', [AdminController::class, 'users']);
});
```

Frontend:

```bash
touch src/pages/AdminDashboard.jsx
```

---

## Phase 10 — Final

```bash
php artisan make:request StoreTodoRequest
php artisan make:request UpdateProfileRequest
```

---

## Commands résumé

* create project → `composer create-project` / `npm create vite`
* create model → `php artisan make:model -m`
* create controller → `php artisan make:controller`
* create migration → `php artisan make:migration`
* run migration → `php artisan migrate`
* install package → `composer require` / `npm install`

---

كل feature:

1. migration
2. model
3. controller
4. route
5. test (Postman)
6. frontend axios call
