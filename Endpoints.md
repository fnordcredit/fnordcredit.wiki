* **POST** `/user/add` _(Add a new user)_
  * Parameters:
    * username _(Name of new user)_

* **POST** `/user/rename` _(Rename a user)_
  * Parameters:
    * username _(Current name of user)_
    * newname _(Name name of user)_

* **POST** `/user/credit` _(Change credit of user)_
  * Parameters:
    * username _(Name of user)_
    * delta _(Creditdelta (negative values for withdraw; positive values for deposit))_