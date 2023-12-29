> SysMods are the top-level objects in a Raft-based application.

The Raft library manages SysMods directly and oversees configuration and servicing.
SysMods are generally statically constructed - i.e. they are constructed outside any C++ program scope - so they exist for the entire lifetime of the application.
SysMods are configured through JSON strings, references to which are passed into the constructor of the SysMod.
Configuration actually occurs during the call to the SysMod's setup() method (and/or the postSetup() method if this is implemented).
After all SysMods have been configured, the application executes by repeatedly calling the service() method of each SysMod in a round-robin (sequenctial and circular) fashion.

## Analogy to Arduino setup() and loop() functions
Each Raft SysMod has the following methods (functions):
* setup() - this performs the same purpose as the setup() function of an Arduino program. It provides the SysMod with the opportunity to configure hardware and other functionality on system start-up
* service() - this performs the same purpose as the loop() function of an Arduino program. It is called as frequently as is possible based on the performance of the microcontroller and the time taken to call the loop() functions of all of the other SysMods.



