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


