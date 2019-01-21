This page is for the tutorials of how to create this web app with MERN stack(MongoDB/Express/React-Redux/Node.js)

# 1. Setup Environment

# 2. Routing & Setup Authentication - Signup & login

# 4. Route files with express router

### 1. Create directory and files for testing routes below:

```
  routes
  └── api
       ├── posts.js
       ├── profile.js
       └── users.js
```

### 2. Route each files with the codes below:

[See actual code](https://github.com/suzydp/MERN-expreriment/commit/d5117c1ba76534231fa1b023f8a8b07f9029d919)

### 3. Test routing on your browser.

If routing has been successfully finished, this message will appear

```
{"msg":"xxx Works"}
```

If not, this message will appear

```
Cannot GET /api/post/test
```

# 5. Creating the user model

### 1. Create `/models` directory
### 2. Create files.
Each file names should be Capital.

[See actual code](https://github.com/suzydp/MERN-expreriment/commit/75ebeb3429c5764039cc33f27742a94547989e26)

# 6. User resistoration & Postman

[POSTMAN](https://www.getpostman.com/) Provides GET & POST (& some other) functions to us.
### try testing for GET in Postman
you can try catching the data in GET requests on Postman!

- install node gravatar to activate gravatar in this app
https://github.com/emerleite/node-gravatar

- write code - [See actual code](https://github.com/suzydp/MERN-expreriment/commit/5c8941ba1bf7b8da899ea1d0ed7c4a7d5ea24d4f)

- be careful about some typo, matching URL with the database server
