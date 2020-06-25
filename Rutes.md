# Create Routes
The route files must be saved in the routes folder

![img](https://i.ibb.co/vx9RVxJ/Screen-Capture-select-area-20200622183223.png)

To create a new group of routes it is necessary to first create a [blueprint](https://flask.palletsprojects.com/en/1.1.x/blueprints/)  in the \__init__.py file

![img](https://i.ibb.co/zr5tmWb/Screen-Capture-select-area-20200622183620.png)

so that everything is ordered we create a .py file where the routes will be created

In the file we just created, we import the blueprint, a model and a schema (the imported model and schema will be used to manage your data)

![img](https://i.ibb.co/k47d0KF/Screen-Capture-select-area-20200622184128.png)

From create_routesStandars.py we import create_routes, this function receives as parameters a model, a schema, blueprint and a noun

![create routes](https://i.ibb.co/q1tfSgH/Screen-Capture-select-area-20200622185020.png)

From the noun, create_routes will create basic api endpoints. Uses the model for CRUD processes and the schema for data validation and serialization.

### The created endpoints are as follows
* GET localhost:5000/\<noun>/ -> returns all records
* GET localhost:5000/\<noun>/\<id> -> returns a record passed by id
* GET localhost:5000/\<noun>/?page=<num_page>&size=<records_per_page> -> page all records
* POST localhost:5000/\<noun>/ -> create new record
* PUT localhost:5000/\<noun>/\<id> -> update record for id
* DELETE localhost:5000/\<noun>/\<id> -> delete record for id

Note: \<noun> is replaced by the string passed to create_routes

## Route registration in the context of the application

Register the [blueprint](https://flask.palletsprojects.com/en/1.1.x/blueprints/) in server.py

![register](https://i.ibb.co/j5xnZBp/Screen-Capture-select-area-20200623142102.png)

Import the [blueprint](https://flask.palletsprojects.com/en/1.1.x/blueprints/) from the file where I create the endpoints

![impors](https://i.ibb.co/CKvJzTz/Screen-Capture-select-area-20200623142006.png)

register the [blueprint](https://flask.palletsprojects.com/en/1.1.x/blueprints/)(read about it)

![register](https://i.ibb.co/9sGbb4r/Screen-Capture-select-area-20200623142025.png)

# Security
By default, security is enabled for all endpoints created with create_routes. The security is given by [jwt](https://pyjwt.readthedocs.io/en/latest/), if you want to create a login to get the token, just pass as last true parameter in the create_routes function, please note that the model passed to the function must include name and password as fields.

![login](https://i.ibb.co/YBhfjNJ/Screen-Capture-select-area-20200622192155.png)

The function creates an extra point.
* POST localhost:5000/\<noun>/login -> get token

## Change fields to login
To change the default login fields, open the file api_template.py. Find the method called post.
### The method looks like this
![post](https://i.ibb.co/HT30Qbt/Screen-Capture-select-area-20200622193143.png)

Change all the lines where it says name and password and replace with the fields of your choice.

In this line the password hash match is validated the compare_pasword method is defined in the model.

![img](https://i.ibb.co/C2cVn1x/Screen-Capture-select-area-20200622194413.png)

![img](https://i.ibb.co/XzSpmCx/Screen-Capture-select-area-20200622194850.png)

Modify what you think is convenient to obtain the token.

If you pay attention to api_template.py, you will notice that some methods are decorated by @token_required, this is to allow access only to requests that pass the correct token in the header with the x-access-token key. If you want to see how this is done go to the helpers folder and open the file validations.py, the token_required function is the decorator, please modify it as your need.

![img](https://i.ibb.co/HV50vqc/Screen-Capture-select-area-20200622200635.png)

If you don't need token security just remove or comment out the decorator in api_template.py methods.

## Create custom routes

The routes are created the same as always, but additionally you can use the decorators that are in the project (token_required and validate_json).

### Example

![img](https://i.ibb.co/4g5bGjY/Screen-Capture-select-area-20200625185237.png)

At this point it is not necessary to explain token_required, but if you validate_json. validate_json receives a [marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/) schema as a parameter, with the schema we validate the client's data entry (read [Models and schemas](https://github.com/CRAG666/make-flask-api/wiki/Models-and-Schemas))

If you want to see or modify the operation of validate_json, you can find it in the helpers folder in the file validations.py

![img](https://i.ibb.co/G0bfFxL/Screen-Capture-select-area-20200622205409.png)

