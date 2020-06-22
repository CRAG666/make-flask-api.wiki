# Models
Models are made with [sqlalchemy](https://www.sqlalchemy.org/)(read for more info), the only change from sqlalchemy models is to create a method:
* changes

The models would look like this:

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