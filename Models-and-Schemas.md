# Models
The models and schemas are stored in the models folder

![](https://i.ibb.co/F5V4trp/Screen-Capture-select-area-20200622175810.png)

Models are made with [sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)(read for more info), the only change from sqlalchemy models is to create a method:
* changes

## The models would look like this:

![model](https://i.ibb.co/WfwRznv/Screen-Capture-select-area-20200621222326.png)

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
