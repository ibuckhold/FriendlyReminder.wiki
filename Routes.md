# Backend Routes

### Users
   * GET `/api/users` -> Returns User Information
   * POST `/api/users` -> Signs User Up
### Session
   * POST `/api/session` -> Log In User
   * DELETE `/api/session` -> Log Out User
### Lists
   * GET `/api/lists` -> Returns Lists User Possesses (filter by recency)
   * GET `/api/lists/:id` -> Returns List with specified ID
   * POST `/api/lists` -> Creates a New List
   * PATCH `/api/lists/:id` -> Edits List with specified ID
   * DELETE `/api/lists/:id` -> Removes List with specified ID

### Tasks
   * GET `/api/tasks/:id` -> Returns Task with specified ID
   * POST `/api/list/:id/tasks` -> Creates a New Task for Specified List
   * PATCH `/api/tasks/:id` -> Edits Task with Specified ID
   * DELETE `/api/tasks/:id` -> Removes Task with Specified ID



# Frontend Routes

### `/` 
   * Splash Page

### `/login`
   * Session Login Form

### `/signup`
   * Session Signup Form

### `/lists`
   * Show Lists

### `/tasks`
   * Show Tasks