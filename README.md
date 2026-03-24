# ToDoList

Structure du projet cohérente mais incomplète. Normalisation, relations, contraintes et flux manquants. Plan corrigé.

---

## 1. Modèle de données (corrigé)

### `users`

* id
* nom
* prenom
* email (unique)
* tel
* role (enum: admin, user)
* password
* created_at
* updated_at

---

### `todos`

* id
* user_id (FK → users)
* title
* content
* due_date
* is_active (bool, default true)
* created_at
* updated_at

---

### `group_todos`

* id
* owner_id (FK → users)
* name
* share_code (unique)
* created_at

---

### `group_todo_user` (pivot)

relation many-to-many (users ↔ groups)

* id
* user_id
* group_id
* role (owner, member)

---

### `group_todo_items` (pivot todos ↔ groups)

* id
* group_id
* todo_id
* activation_time (datetime)

---

### `posts` (community)

* id
* user_id
* title
* content
* created_at

CONTRAINTE:

* 1 post / 24h (logique backend)

---

### `comments`

* id
* user_id
* post_id
* content
* created_at

---

### `notifications`

* id
* user_id (target)
* type (hover_profile, join_group, etc.)
* data (json)
* read_at

---

## 2. Relations clés

* user → todos (1:N)
* user → group_todos (1:N owner)
* user ↔ group_todos (N:N via pivot)
* group_todos ↔ todos (N:N)
* user → posts (1:N)
* post → comments (1:N)

---

## 3. Backend (Laravel)

### Auth

* Laravel Sanctum (API token)

### Routes principales

#### Auth

* POST `/api/register`
* POST `/api/login`
* POST `/api/logout`

#### Todos

* GET `/api/todos`
* POST `/api/todos`
* PUT `/api/todos/{id}`
* DELETE `/api/todos/{id}`

#### Groups

* POST `/api/groups`
* GET `/api/groups`
* POST `/api/groups/join` (share_code)
* GET `/api/groups/{id}`
* POST `/api/groups/{id}/todos`

#### Community

* GET `/api/posts`
* POST `/api/posts` (check 24h)
* POST `/api/posts/{id}/comments`

#### Profile

* GET `/api/profile`
* PUT `/api/profile`

---

## 4. Frontend (React)

### Pages

* Home
  → todos personnels + groupes

* Auth
  → login / register

* Group
  → todos partagés

* Community
  → posts + commentaires

* Profile
  → update + activité

---

### Structure React

```
src/
 ├── pages/
 ├── components/
 ├── services/ (axios config)
 ├── context/ (auth)
 ├── hooks/
```

---

## 5. Logique spécifique

### Partage group

* génération: `UUID` ou code court
* join via search

---

### Limite 24h post

```php
$lastPost = Post::where('user_id', auth()->id())->latest()->first();

if ($lastPost && now()->diffInHours($lastPost->created_at) < 24) {
    return error;
}
```

---

### Notifications (hover / search)

pas réel hover backend → simuler:

* track views → insert notification

---

## 6. Rôles

### User

* CRUD todos
* join/create group
* post (1/24h)

### Admin

* full access
* manage users
* moderate posts

---

## 7. Stack

Backend:

* Laravel
* Sanctum
* MySQL

Frontend:

* React
* Axios
* Tailwind / Bootstrap

---

## 8. Erreurs dans design initial

* absence FK → incohérence
* pas de pivot users/groups
* todos non liés à user
* communauté non reliée aux commentaires
* notifications inexistantes
* sécurité absente

---

## 9. Ordre de développement

1. Auth (API)
2. Users + Profile
3. Todos CRUD
4. Groups + join code
5. Group todos
6. Community
7. Notifications
8. Admin panel

---

Architecture stable, extensible, normalisée.



npm run dev -- --host 0.0.0.0
php artisan serve --host=0.0.0.0 --port=8000