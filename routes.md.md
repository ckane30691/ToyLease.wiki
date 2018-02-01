# Routes

## API Endpoints

### users
  * POST /api/users - Signs a new user up

### session
  * POST /api/session - Logs a user in
  * DELETE /api/session - Logs a user out

### toys
  * POST /api/toys - Creates a new toy
  * GET /api/toys - Returns all toys
  * GET /api/toys/:id - Returns a specific toy
  * DELETE /api/toys/:id - Deletes a toy

### leasings
  * POST /api/leasings - Creates a new leasing
  * GET /api/leasings - Gets all of a user's leasings
  * DELETE /api/todos/:id - Deletes a todo

## Frontend Routes
  * / - Splash page with new user sign up form
  * /login
  * /signup
  * /toys - View all available toys page
  * /toys/new - Create a new toy
  * /toys/:toyId - Toy Show Page [Note: this will also show the leasing form]
  * /toys/:toyId/edit - Edit a toy
  * /leasings - View your lease history