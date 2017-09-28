For all requests on `/user/` you should provide the `X-User-Pincode` header containing the pincode if the user account is protected.

* **GET** `/user/:id` _(Get user details)_
  * Parameters:

* **POST** `/user/add` _(Add a new user)_
  * Parameters:
    * username _(Name of new user)_

* **POST** `/user/rename` _(Rename a user)_
  * Parameters:
    * id _(Current id of user)_
    * newname _(New name of user)_

* **DELETE** `/user/:id` _(Delete a user)_
  * Parameters

* **POST** `/user/credit` _(Change credit of user)_
  * Parameters:
    * id _(id of user)_
    * delta _(Credit delta (negative values for withdraw; positive values for deposit))_

* **POST** `/user/change-pin` _(Change the pincode of user)_
  * Parameters:
    * id _(id of user)_
    * pincode _(new pincode of user)_

* **GET** `/users/all` _(Get all users)_

* **GET** `/transactions/all` _(Get all transactions)_

* **GET** `/transactions/$name` _(Get all transactions of user with username $name)_