## Phase 0 — Setup

* installer Laravel
* installer React
* config DB (MySQL)
* installer Sanctum (auth API)
* installer Axios + Tailwind

---

## Phase 1 — Auth (Base obligatoire)

Backend:

* migration users
* API:

  * register
  * login
  * logout
* hash password
* token auth (Sanctum)

Frontend:

* pages:

  * login
  * register
* stockage token (localStorage)
* axios interceptor

---

## Phase 2 — Profile

Backend:

* route GET `/profile`
* route PUT `/profile`

Frontend:

* page profile
* update:

  * nom
  * prenom
  * email
  * tel

---

## Phase 3 — Todo (core)

Backend:

* migration todos (user_id obligatoire)
* CRUD كامل

Frontend:

* Home page:

  * afficher todos
  * add / edit / delete
  * toggle active

---

## Phase 4 — GroupToDo

Backend:

* migration group_todos
* pivot group_user
* API:

  * create group
  * join group (share_code)
  * list user groups

Frontend:

* créer group
* input join code
* afficher groups

---

## Phase 5 — Group Todos

Backend:

* pivot group_todo_items
* ajouter todo → group
* récupérer todos d’un group

Frontend:

* page group:

  * afficher todos
  * ajouter todo partagé

---

## Phase 6 — Community

Backend:

* migration posts
* migration comments
* logique:

  * 1 post / 24h

API:

* create post
* list posts
* add comment

Frontend:

* page community:

  * feed posts
  * create post
  * commentaires

---

## Phase 7 — Notifications

Backend:

* migration notifications
* events:

  * join group
  * comment
  * view profile

Frontend:

* icône notification
* dropdown list

---

## Phase 8 — Search & Share

Backend:

* search group by share_code

Frontend:

* input search home
* join direct

---

## Phase 9 — Admin Panel

Backend:

* middleware role=admin
* CRUD:

  * users
  * todos
  * groups
  * posts

Frontend:

* dashboard admin

---

## Phase 10 — Sécurité + Finalisation

* validation (FormRequest)
* protection routes
* CORS
* rate limit
* clean code

---

## Ordre strict d’exécution

1. Auth
2. Profile
3. Todos
4. Groups
5. Group Todos
6. Community
7. Notifications
8. Admin

---

## Structure finale

Backend (Laravel):

* Controllers
* Models
* Policies
* Middleware

Frontend (React):

* pages
* components
* services (axios)
* context (auth)

---

Flux logique complet:
User → Auth → Todos → Groups → Community → Notifications → Admin
