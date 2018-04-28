Hello! 

Here are the instructions for running this repository. 

1. Run NPM install to get dependencies
2. To start mysql server, run 'mysql.server start' in the terminal
3. To create the database tables, run 'mysql -u root -p < server/schema.sql'
 - default password for root is empty string so you can just hit enter when prompted for the password, 
 - or the password for root if you have changed it on your computer
4. To run server Integration Tests, run 'mocha server/spec/serverspec.js'
 - make sure the database is dropped first! 
5. To start the socket.io server, run 'npm run-script socket'.
6. To start webpack, run 'webpack -w'.
7. Finally, once Webpack, the server, and the socket server are running, you can access the app via http://localhost:3000/

*** warning - If you update a file while a user is logged in, passport will fail to deserialize the user. If this happens,
go into your dev tools and and clear your cookies. This will manually log out the user.
 




