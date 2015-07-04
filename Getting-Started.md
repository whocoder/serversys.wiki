# Getting Started
A step-by-step guide to setting up Server-Sys.
**This guide is still not complete.**


## Installation
1. Download the latest version of the repository.
2. Extract it to your addons/sourcemod folder.
3. Configure your **sourcemod/configs/serversys/*** files.
4. Modify your **sourcemod/configs/databases.cfg**:


	````
		"serversys"
		{
			"driver"			"mysql"
			"host"				"localhost"
			"database"			"sm_serversys"
			"user"				"root"
			"pass"				""
			"port"				"3306"
			//"timeout"			"0"
		}
	````


5. Start the server and test everything