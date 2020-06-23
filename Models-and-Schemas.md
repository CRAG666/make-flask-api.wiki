# Models
The models and schemas are stored in the models folder

![](https://i.ibb.co/F5V4trp/Screen-Capture-select-area-20200622175810.png)

Models are made with [sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)(read for more info), there are only two change in sqlalchemy models. They are inheriting from Standard and creating a method called changes:
* changes method
* inherit from standard

## The models would look like this:

![model](https://i.ibb.co/WfwRznv/Screen-Capture-select-area-20200621222326.png)

## Structure
  
In this line db ([sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/) instance), ma ([marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/) instance) and Standard (Class) are imported

![imports](https://i.ibb.co/gZf5Vmp/Screen-Capture-select-area-20200623122005.png)

Model class must inherit from db.Model(read about [sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)) and Standard

![Modelclas](https://i.ibb.co/g9ZM78D/Screen-Capture-select-area-20200623122925.png)

Create fields ([sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/))

![Fields](https://i.ibb.co/TTcKZwp/Screen-Capture-select-area-20200623123652.png)

The changes method receives a json as a parameter:

![changes](https://i.ibb.co/Gdp1XZx/Screen-Capture-select-area-20200621222542.png)

Json key values ​​are assigned to the columns of the database:

![fields](https://i.ibb.co/9HfhrBq/Screen-Capture-select-area-20200621223333.png)

Take any action on the data, In the example the password is encrypted

The constructor receives as a parameter a json and call the changes method; this to avoid doing repetitive code

![cons](https://i.ibb.co/1QqJLRd/Screen-Capture-select-area-20200621224244.png)

The changes method will serve to insert data in json format both to create a new record (__init__ method) and to modify it (changes method)

### Another model example

![other](https://i.ibb.co/Dw1850V/Screen-Capture-select-area-20200621225658.png)

## Standard Class
The Standard class is found in the file \__int__.py

![Standard](https://i.ibb.co/HPyTfLb/Screen-Capture-select-area-20200623135814.png)

The class helps us to save, update or delete data, all the models created must inherit from it for its correct operation, below it is shown how to use it in different contexts.

# Schemas

The schemes are made with [marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/) (read for more)

## The schemas would look like this:

![schema](https://i.ibb.co/6DRmKmS/Screen-Capture-select-area-20200622173451.png)

In this case the id is not defined in the schema because it is autoincrement,the other fields are defined depending on the type of data they will store, additionally marshmallow provides more varied data types to achieve better validations.

![fields](https://i.ibb.co/KWtWZfY/Screen-Capture-select-area-20200622174329.png)

password will not show in json output for client, that's why load_only is set to True

In the meta class, the fields displayed to the client are defined in the fields variable, but if a field was previously defined as load only, it will not be displayed.

![meta](https://i.ibb.co/HrDpjnm/Screen-Capture-select-area-20200622175211.png)

# Declare model for creation
## The finished model should look something like this

![complete model](https://i.ibb.co/Pc1y8MR/Screen-Capture-select-area-20200622180408.png)

### In the database_int.py file, create a class that inherits from your model's class

![database_init](https://i.ibb.co/s5bgJs9/Screen-Capture-select-area-20200622181107.png)

This process will do for each model you create!

In this example we have 5 models, which are inherited in classes inside database_init.py

![5 class](https://i.ibb.co/9phBM41/Screen-Capture-select-area-20200622181557.png)

# Save, update and delete data

Use in any url context, the examples use the model shown above, but you can use it with any model that follows the structure already stated
## Save

![Save](https://i.ibb.co/ZTvrV72/Screen-Capture-select-area-20200623125933.png)

An object is created from the model, the model is passed as a parameter a json with all the data expected by the model

![ins](https://i.ibb.co/8bpX6YJ/Screen-Capture-select-area-20200623130634.png)

The save method returns true if the data was successfully saved

![save](https://i.ibb.co/qmrvxn7/Screen-Capture-select-area-20200623131222.png)

## Update

![update](https://i.ibb.co/Csrrmj2/Screen-Capture-select-area-20200623135151.png)

the changes method receives as a parameter a json with the new values ​​for the register(put method)

![changes](https://i.ibb.co/sKP8cbd/Screen-Capture-select-area-20200623132906.png)

Save the changes (the save method is already explained in the previous chapter)

![save](https://i.ibb.co/9gJFgJH/Screen-Capture-select-area-20200623132933.png)

## Delete

![delete](https://i.ibb.co/S0HjRRk/Screen-Capture-select-area-20200623135002.png)

The delete method returns true if the data was successfully deleted

![mthdelete](https://i.ibb.co/Tkkgj3k/Screen-Capture-select-area-20200623135033.png)

Note: You may want to validate the json, this is covered in the [Routes](https://github.com/CRAG666/make-flask-api/wiki/Rutes) chapter. For data serialization use marshmallow.



