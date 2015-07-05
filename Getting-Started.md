# Getting Started
A step-by-step guide to setting up Server-Sys.
**This guide is still not complete.**


## Installation
### Step 1
[Download](https://github.com/whocodes/serversys/archive/master.zip) the latest version of the repository, or optionally fork it. You have the option to compile it yourself, or use the pre-compiled plugin.
### Step 2
Move (extract) all the folders from the archive to your **sourcemod** folder (in **addons**).
### Step 3
Configure your **sourcemod/configs/serversys/*** files.
### Step 4 (Optional)
If you chose to enable databases, import **sourcemod/configs/sql-init-scripts/init.sql** into your desired database. This can be done very easily with **phpMyAdmin**, or **SSH**.
### Step 5 (Optional)
If you chose to enable databases, you need to add a key into your **sourcemod/configs/databases.cfg**:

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

(Replace the values with the information used in Step 4)
### Step 6
Start your server and test everything.

## Modification