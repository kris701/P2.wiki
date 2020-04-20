For MSSQL:
To update the database project (only do this if database is complete):
	1. Remove all old files in the "Database" project
	2. Right-click the project and go to import => database
	3. Connect to the database "sql6009.site4now.net,1433"
	4. Set the authentication to be SQL
	5. Use the admin username and password
	6. REMEMBER TO SET THE "REMEMBER PASSWORD" TO TRUE, OR IT WILL NOT WORK
	7. Start the import
	8. It should now be done

To connect to the database live, and edit it:
	1. Go to View => Server Explore
	2. Right-click "Data Connections"
	3. Clicl "Add Connection"
	4. Use the same credentials as above (step 3 to 6)
	5. You should now be connected to the DB
	6. To edit tables:
		a. Right-click a table
		b. Click "Open Table Definition"
		c. Edit what you want
		d. Click the update button in the top left corner
	7. To edit table data:
		a. Right-click a table
		b. Click "Show Table Data"
		c. Edit what data you want, every time you go to a new row, it automatically updates the database

   For MySQL:
To enable you to use the DB from home:
	1. https://linuxize.com/post/mysql-ssh-tunnel/
	2. You should now be able to run the server like normal.

To connect to the database live, and edit it:
	1. Install MySQL for VS2019 https://dev.mysql.com/downloads/windows/visualstudio/
	2. Follow same steps as for the MSSQL DB
	3. The credentials can be found in the BasicCalls.js file
