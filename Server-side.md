To update the server backend code:
1. Connect to "dat2c1-3.p2datsw.cs.aau.dk" in WinSCP
2. Go all the way back to root folder
3. Go to: srv => www => dat2c1-3.p2datsw.cs.aau.dk => data => node
4. Upload files
5. Open Putty
6. Connect to the same IP
7. Go all the way back to root folder (use "cd .." a couple of times)
8. Go to: srv => www => dat2c1-3.p2datsw.cs.aau.dk => data => node
9. Type "node interface.js"
10. The server should now be running

To run Unit-test
1. Right-click "npm" in Solution Explore
2. Click install new packages
3. Install the packages "Mocha", "Chai" and "path"
4. The tests should now show up

If server instance does not stop:
1. Open Putty
2. Type "ps -aux | grep node"
3. Find the PID of the process
4. Type "kill -9 <PID>"
5. The server should now be dead

To start the server "permanently" in the background:
1. Same connection method as with updating code
2. Type: "node interface.js > stdout.txt 2> stderr.txt &"
3. Type: "exit"