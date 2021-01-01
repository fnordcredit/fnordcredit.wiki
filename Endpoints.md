### /user
For all requests on `/user/` you should provide the `X-User-Pincode` header containing the pincode if the user account is protected.

* **GET** `/user/:id` _(Get user details)_
  * Header Parameters:
    * X-User-Pincode _(Pincode for the user, if exists)_
  * Returns:
    * user

* **POST** `/user/add` _(Add a new user)_
  * Header Parameters:
    * X-User-Pincode _(Pincode for the user, if exists)_
  * Request Body Parameters:
    * username _(Name of new user)_
  * Returns:
    * all users

* **POST** `/user/rename` _(Rename a user)_
  * Header Parameters:
    * X-User-Pincode _(Pincode for the user, if exists)_
  * Request Body Parameters:
    * id _(Current id of user)_
    * newname _(New name of user)_
  * Returns:
    * all users

* **DELETE** `/user/:id` _(Delete a user)_
  * Header Parameters:
    * X-User-Pincode _(pincode for the user, if exists)_

* **POST** `/user/credit` _(Change credit of user)_
  * Header Parameters:
    * X-User-Pincode _(pincode for the user, if exists)_
  * Request Body Parameters:
    * id _(id of user)_
    * delta _(Credit delta (negative values for withdraw; positive values for deposit))_
    * description _(optional description of the transaction)_
  * Returns:
    * user

* **POST** `/user/change-pin` _(Change the pincode of user)_
  * Header Parameters:
    * X-User-Pincode _(old pincode for the user, if exists)_
  * Parameters:
    * id _(id of user)_
    * pincode _(new pincode of user)_
  * Returns:
    * string "PIN updated successfully"

* **POST** `/user/change-token` _(Change the token of user)_
  * Header Parameters:
    * X-User-Pincode _(old pincode for the user, if exists)_
  * Parameters:
    * id _(id of user)_
    * newtoken _(new token of user)_
  * Returns:
    * string "Tokens updated successfully"

* **POST** `/user/change-gravatar` _(Change the token of user)_
  * Header Parameters:
    * X-User-Pincode _(old pincode for the user, if exists)_
  * Parameters:
    * id _(id of user)_
    * email _(email address of the gravatar account)_
  * Returns:
    * user

### /users
* **GET** `/users/all` _(Get all users)_
  * Returns:
    * all users

### /transactions
* **GET** `/transactions/all` _(Get all transactions)_
  * Returns:
    * all transactions

* **GET** `/transactions/:userid` _(Get all transactions for user with id :userid)_
  * Header Parameters:
    * X-User-Pincode _(Pincode for the user, if exists)_
  * Returns:
    * transaction

* **GET** `/transactions/export/:userid/transactions.qif` _(Get all transactions for the user as a qif file)_
  * Header Parameters:
    * X-User-Pincode _(Pincode for the user, if exists)_
  * Returns:
    * qif file