# 11. Create Profile model

[See Actual Code](https://github.com/suzydp/MERN-expreriment/commit/2208d85a47130f774711dfdc54d5161a9f07c2d3)

Let's create the model for showing your personal information on your browser...
- Every data type `type: xxx` should be string *except date and boolean which is on current object*.
- Skills suppose to be separate by each comma when user input data to array.
- Education would be array of object.

# 12. Create and update routes for profile

[See Actual Code](https://github.com/suzydp/MERN-expreriment/commit/ab289a4f692f7e0cc114bbcf2d07e849413808c8)

# 13. Create & update profile routes

[See Actual Code](https://github.com/suzydp/MERN-expreriment/commit/23e880ea5bb06784cbd7f1bcbeeaf3ea5fd4c853)

# 14. Profile Field Validations

[See Actual Code](https://github.com/suzydp/MERN-expreriment/commit/89aa6e6c95c0ffa28e1d3f66f838dd544bcd281c)

-  `/validation/profile.js` can copy & modify from `/validation/login.js`.
- If you successfully logged in, you can see your data which you've added on `http://localhost:5000/api/profile`
data appearance will be like below:
```
{
    "social": {
        "twitter": "twitter.com/suzyxdp",
        "facebook": "facebook.com/suzydp"
    },
    "skills": [
        "HTML",
        "CSS",
        "JavaScript",
        "PHP"
    ],
    "_id": "5c47c05e2495b9c5efc9b4e2",
    "user": "5c46f2059eae34bb397ae2f8",
    "handle": "Kaai Suzuki",
    "status": "designer",
    "experience": [],
    "education": [],
    "date": "2019-01-23T01:16:14.015Z",
    "__v": 0,
    "company": "KGC ltd.",
    "website": "https://kgc.co.jp"
}
```
You can modify your data on data table on postman, also you can see how the data changes.


You can see this data modification if the data is successfully shown

```
{
    "social": {
        "facebook": "https://facebook.com/suzydp"
    },
    "skills": [
        "HTML",
        "CSS",
        "JavaScript",
        "PHP"
    ],
    "_id": "5c47c05e2495b9c5efc9b4e2",
    "user": {
        "_id": "5c46f2059eae34bb397ae2f8",
        "name": "Kaai Suzuki",
        "avatar": "//www.gravatar.com/avatar/bbe6536b6f2a7a2abb3e6b06f0e346b5?s=200&r=pg&d=mm"
    },
    "handle": "kaaisuzuki",
    "status": "Designer",
    "experience": [],
    "education": [],
    "date": "2019-01-23T01:16:14.015Z",
    "__v": 0,
    "company": "SZDP",
    "website": "https://suzydp.net"
}
```
↑you can see the additional object data in `"user"`.