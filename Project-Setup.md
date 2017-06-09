## Installed applications
1. [XAMPP](https://nodejs.org/en/download/)
2. [MySQL](https://www.mongodb.com/dr/fastdl.mongodb.org/win32/mongodb-win32-x86_64-2008plus-ssl-3.4.4-signed.msi/download)
3. [Phaser](https://robomongo.org/download)
4. [Facebook SDK] (https://github.com/facebook/php-graph-sdk/blob/5.5/docs/getting_started.md)
5. [Composer](https://getcomposer.org/download/)
## Configuration

1. Open a Command Line ( Start->Run-> cmd) and type `npm install -g express-generator`
2. Type `express FunWebAuth` in cmd. This will create the initial project configuration in FunWebAuth folder.

### Example
`C:\Users\Delia C\Desktop>express FunWebAuth`

3. Go in FunWebAuth with the command `cd FunWebAuth`
4. Type `npm install` and hit Enter
5. To execute the application run `npm start`. This will execute the app.js from FunWebAuth root directory.
6. Update the package.json with the dependencies and project configuration.


## MongoDB configuration

1. Add a new field in System Environment Path: `C:\Program Files\MongoDB\Server\3.4\bin`
2. In `cmd` type `mongod.exe --dbpath "c:\Users\Delia C\Desktop\FunWebAuth\db"` for starting the database 
3. Open another cmd and type `mongo`. This will open the MongoDB Console
4. Type `use funwebdb`. This command will switch to the FunWebDB database and it will create it if it doesn't exist. 
5. Type `db.usercollection.insert({ "username" : "delia.cazamir", "email" : "delia.cazamir@gmail.com" })` to insert a username and email in the new table `usercollection`. 
6. If the table doesn't exist then type after inserting data `db.userscollection.find().pretty()`
7. Now you can play with RoboMongo.  A nice looking GUI for MongoDB. Do not forget to start the database before using RoboMongo'(see Step 2)'.

[MongoDB Installation](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)

## Starting the project
1. Run in cmd `mongod.exe --dbpath "c:\Users\Delia C\Desktop\FunWebAuth\db"`
2. Start RoboMongo
3. In cmd `cd Desktop\FunWebAuth` 
4. Run `npm start`
5. In the browser : [localhost](http://localhost:3000/)

## It would be nice to have:
1. MongoDB as a service
2. Bower?! or something that compiles the project