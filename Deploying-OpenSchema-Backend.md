## Public Repository

The repository can be cloned to work locally using [git](http://git-scm.com/downloads) with the following command:

`git clone https://github.com/magma/openschema.git`

The code can be found inside _/openschema-backend_.

## Prerequisites

OpenSchema ETL runs using [NodeJS](https://nodejs.org/en/).

You can use an IDE like [Visual Studio Code](https://code.visualstudio.com/).

## Configure .env file

1. Create a copy of the file named **.env.template** and rename it to **.env**.

2. Fill the _MONGODB_URI_ field. This should point towards the MongoDB instance you wish to use as your OpenSchema datalake.
    - MongoDB can be installed following the instructions on their [website](https://docs.mongodb.com/manual/administration/install-community/).

    Example: 

    ```
    MONGODB_URI=mongodb://localhost:27017/openschema_datalake
    ```

3. Fill the _AUTH_USERNAME_ and _AUTH_PASSWORD_ fields. These are credentials that will be used for HTTP Basic Auth.
    - You can generate your own values by running the following command: `openssl rand -base64 96`

    Example: 

    ```
    AUTH_USERNAME = "ir8foanSHfN4NcgzB9NwrGHz+6tsEPPVMRnS4H06kuaqK0/OvylGGA+7BKMBfb3ypUlOle5KRwo5p3AL5DdhJOAe1VXtLGF2OB6IzRkrzJ9ZJ1iNrM0JY569UTUXvZmW"
    AUTH_PASSWORD = "R2e/Kql9eudixRPiYvpUckE8qr77tj0l4TOhoKxIqF21MfAxnnqBbYilfideM3fQ9yZsro3vgvSy8AQYJJF/t9nqqG2PIPDKr3+MBeCB+OpuQdUcPPp869HiabfskRYy"
    ```

## Configure HTTPS certificate

1. You can generate your own self-signed certificate by running the following command:

    `openssl req -nodes -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365`

2. Create a _/keys_ folder and add **server.crt** and **server.key** to it.

Make sure you use the same **server.crt** (backend.crt) file when building openschema-android.

## Prepare the NodeJS environment

1. Install all the dependencies:

    `npm install`

2. Run the application:

    `node app.js`