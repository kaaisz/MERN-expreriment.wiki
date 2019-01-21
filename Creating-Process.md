This page is for the tutorials of how to create this web app with MERN stack(MongoDB/Express/React-Redux/Node.js)

# 1. Setup environment

### MongoDB setup with [Mlab](https://mlab.com)
- `npm init`

### install packages

  ```$ npm i express mongoose passport passport-jwt jsonwebtoken body-parser bcryptjs validator```

  - `express` - node.js framework
  - `mongoose` - to connect with mongoDB
  - `passport` - to use for authentication
  - `passport-jwt` - passport-json-web-token - use passport with json web token
  - `jsonwebtoken` - to generate token
  - `body-perser` - to take the data throughout the request
  - `bcryptjs` - to use bcrypt with js (password hashing function - https://en.wikipedia.org/wiki/Bcrypt)
  - `validator` - to use validation

### install nodemon to dev-dependencies

```$ npm i -D nodemon```

\*nodemon is a package for watching updates instead of we'll watch & keep update it manually

# 2. Setup server

[See actual code](https://github.com/suzydp/MERN-expreriment/commit/f163cc040ce76ddd3a4d456655eae6aff9f121e6)

Also, we need to modify `"scripts"` in package.json *to run server.js by using command `$npm start`*
`"start"` is for running node, `"server"` is for watching with nodemon

```
"scripts": {
    "start": "node server.js",
    "server": "nodemon server.js",
  },
```

then, run with `$ npm run server`. server will automatically reload when something has changed.

# 3. Connect with MongoDB

### 1. create `/config/keys.js`, then add code below:

```
module.exports = {
  /*
    this is just a way of making this object available outside of this file 
    because we need to connect to it
  */
  mongoURI: 'mongodb://<dbusername>:<dbpassword>@ds157834.mlab.com:57834/mern-experiment'
}
```

### 2. Modify `server.js`

[See actual code](https://github.com/suzydp/MERN-expreriment/commit/1a95f2726fe93787adbedcd40785d3f836a72164)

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
