Instructions below for how to run this app on your local machine.

1. Clone this repo.
* `git clone git@github.com:Joan-Buck/SnowBnB.git`

2. Install dependencies in the root directory.
* `npm install`

3. Create user in POSTGRESQL with password and create database attributes.
* `CREATE USER <username> WITH CREATEDB PASSWORD 'password';`

4. Create a .env file in the backend directory based on the .env.example found within the respective directory.

5. Enter your username and password information into your .env file, along with your desired database name, secure combination of characters for your JWT_SECRET, and your desired PORT (5000 recommended).

6. Add the following proxy to your package.json file within your frontend directory, replacing or keeping the 5000 port to match your PORT configuration found in your .env file.
* `"proxy":"http://localhost:5000"`

7. Create the Database in your backend folder.
* `npx dotenv sequelize db:create`

8. Migrate and Seeds the models for your database.
* `npx dotenv sequelize db:migrate`
* `npx dotenv sequelize db:seed:all`

9. Start the server in the backend.
* `npm start`

10. State the server in the frontend. This should open the app in the default browser. If not, go to http://localhost:3000.
* `npm start`

11. Feel free to create a new account or log in as the Demo User to use SnowBnB!

