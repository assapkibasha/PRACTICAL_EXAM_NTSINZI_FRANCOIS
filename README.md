# PRACTICAL_EXAM_NTSINZI_FRANCOIS

system: name = "Nyabugogo Parking management system"

## Prerequisites (What you need to use be able run this backend make sure to install all these)

- Node.js (recommended: Node 18+) = "this will allow you to run javascript codes serverside and manage dependencies this is the most curcial one"
- MySQL or MariaDB running locally = "myssql is our databse choice you will have first get xampp or mysql workbench to be able to use this it will store our data( all things we will have in our system)"
- A MySQL user you can connect with (example: `root`)=("when we say user it means someone who will be loggwd in to we used root because that is the default if you cahnged root to your name use it change it in .env (this is important)")

- (Optional) VS Code Thunder Client extension for API testing( testing you can use either postman or thunderclient whatever reliable to you but preferlable use thunderclient because it do not require you to be connected to tha internet to access it)

## Project setup (now how will you actually be able to see the wonders of muy api)

1. open the terminal (this is where you will be able to interact with our codes and be able to execute them via command, line in vs code or other editor you can find it in the top bar)
2. go to the project folder (you can go to the project folder via using GUI or going to the termanal and navigate to the project path)

## Environment variables( now environment variables very sensitive, highly vulnerable to threats. if someone has them they can access my databse whic is not good to see the data in databse so protect them, very very high )

The project reads configuration from `.env`.(file where database connection codes are wrote)

Example `.env`:

- `PORT=3000` 
- `DB_HOST=localhost`
- `DB_USER=root`
- `DB_PASSWORD=`
- `DB_NAME=NyabugogoPMS`
- `JWT_SECRET=change_this_to_a_long_random_secret_key`

## port is where our system will be running, this is important because if it is in use our API will not run
## DB_HOST this is to say if our codes are running locally or cloudly
## DB_USER the user of the database as I mentioned above 
## DB_NAME the name we have given the databse that will be storing our data in organized manner and relationa way (rows and columns)
## JWT_SECRET = this us is for securing our json web token for securiy


## Database setup (required) ==> you have to follow this step by step to be able to see the codes running

This API uses MySQL tables and does not auto-create schema from code.
I created table via traditional way not using dependencies that allows us to be define databse schemas via the codes such as PRISMA or SEQUELIZE
I quite missed the traditional way and it is the one of the most familliar to me

1. Create the database:

```sql
CREATE DATABASE IF NOT EXISTS NyabugogoPMS;
```

2. Create tables

Run the schema SQL (use your preferred tool: phpMyAdmin / MySQL Workbench / mysql CLI):

- Import and execute `NyabugogoPMS.sql`

If you get errors like `Unknown database 'nyabugogopms'`, confirm `DB_NAME` in `.env` matches the database you created.

## Install dependencies (without dependencies our NYABUGOGO API would not work well because they are the building block that we can not be able to run our codes without them)

```bash
npm install ( because if we zip nodemodules too it will give you headache in submission i left them and all dependencies are directly stored and manged via package.json so if you type this command: npm install it will go in the package.json and then install dependencies it will see in the dependencies object and there you will find a tone of them)
```

## Run the server == stop the server you can use CTRL + C on windows  and on mac if you use one use COMMAND + . this will send signals that interrupt the process


# this package allows us to automatically re-run the server in any case there are cahnges without explicity doing it (faster for development)
Development (nodemon): 

```bash
npm run dev
```

Production:

```bash
npm start
```

Server starts on `http://localhost:3000` (or `PORT` from `.env`).

Health check:

- `GET /` -> `{ "message": "NCPS API is running" }`

## API testing using Thunder Client (step-by-step)

Base URL (default):
- `http://localhost:3000`: this is where our API is running, remember to always use it when you write all other endpoints in testing the API

### 1) Register a MANAGER (acts as admin)

- **POST** `/api/auth/register`  : POST is the method and "PATH" is /api/auth/register and the "ENDPOINT" is /register
- Body:

```json
{
  "fullName": "System Admin",
  "phone": "0780000001",
  "username": "admin",
  "password": "Pass@1234",
  "role": "MANAGER"
}
```

### 2) Login to get token

- **POST** `/api/auth/login`  POST is the method and "PATH" is /api/auth/login and the "ENDPOINT" is /login
- Body:

```json
{
  "username": "admin",
  "password": "Pass@1234"
}
```

Copy the returned `token`. //this will be shown in your response panel copy it without the strings and go in AUTH choose bearer and paste it there.

# this will remind the Syestem that it is the logged in user who is performing actions otherwise you get UNAUTHORIZED

For protected endpoints add this header:
- `Authorization: Bearer <token>`

### 3) Register a DRIVER

- **POST** `/api/auth/register`   POST is the method and "PATH" is /api/auth/register and the "ENDPOINT" is /register
```json
{
  "fullName": "Driver One",
  "phone": "0780000002",
  "username": "driver1",
  "password": "Pass@1234",
  "role": "DRIVER"
}
```

Keep `userId` returned (driver userId). You will need it for parking entry.

### 4) Parking (MANAGER only)

- **GET** `/api/parking/current` (requires MANAGER token)
- **POST** `/api/parking/entry` (requires MANAGER token)

```json
{
  "plateNumber": "RAB123C",
  "vehicleType": "CAR",
  "userId": 2
}
```

- **PUT** `/api/parking/exit/:recordId` (requires MANAGER token)

Send `{}` as body or omit body.

### 5) Reports (MANAGER only) => reports will be showing every car entered and existed in NYABUGOGO either daily basis or monthly basis

- **GET** `/api/reports/daily?date=YYYY-MM-DD` //daily report

Example:
- `/api/reports/daily?date=2026-01-07`//get report of 7th of january 2026

- **GET** `/api/reports/monthly?year=YYYY&month=MM` // monthly report

Example:
- `/api/reports/monthly?year=2026&month=01`// get the report of january 2026

Note: reports are based on completed parking records (`exitTime` is not null). If you have not recorded an exit yet, totals will be `0`.

### 6) Driver endpoints (DRIVER only) this is where the drivers can be able to see thare parking history 
# you will see GET method because they have only View permission that prohibt them from wrting or updating

Login as driver to get a DRIVER token, then test:

- **GET** `/api/drivers/me/vehicles`// driver will see all their vehicles under their ID ever recorded in our system
- **GET** `/api/drivers/me/parking`// driver will see the vehicle under their ID that is parked in parking : not yet exited
- **GET** `/api/drivers/me/parking/exited`// driver will see the vehicle under their ID that have exited


# when done remember to stop the server by CTRL + C on windows and command + . on macos 

## Credits goes to NTSINZI_FRANCOIS  visit me on ntsinzifrancois.netlify.app and see other good projects