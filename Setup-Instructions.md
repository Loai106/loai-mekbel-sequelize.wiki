# Prerequisites
Before setting up the project locally, ensure that you have the following tools installed:

* Node.js (v16 or higher)
* MySQL (or a MySQL-compatible database)
* npm (Node.js package manager)

# Local Setup
1. Clone the repo to your local machine. 
`git clone https://github.com/Loai106/loai-mekbel-sequelize.git`
`cd loai-mekbel-sequelize `
2. Install project dependencies:
`npm install`
3. Set up environment variables:
* create a .env file in the root of the project
* Add the following variables for db configuration:
` DB_HOST=localhost
 DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=test_db
`
4. run db migrations to set up the schema:
` npm run migrate `

5. start the server:
` npm run serve `


The API will be available at http://localhost:3000.
