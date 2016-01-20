# Installation & Configuration
A step-by-step guide to setting up Server-Sys.
**This guide is still not complete.**

## Table of Contents
1. [Installation](#installation)
	1. [Step 1](#step-1)
	2. [Step 2](#step-2)
	3. [Step 3](#step-3)
	4. [Step 4](#step-4-optional)
	5. [Step 5](#step-5-optional)
	6. [Step 6](#step-6)
2. [Extras](#extras)
	1. [Custom Plugins & Modules](#custom-plugins--modules)
	2. [Getting Help](#getting-help)

## Installation
### Step 1
[Download](https://github.com/whocodes/serversys/archive/master.zip) the latest version of the repository, or optionally fork it. You have the option to compile it yourself (with the [requirements](https://github.com/whocodes/serversys#requirements), or use the pre-compiled plugin.
### Step 2
Move (extract) all the folders from the archive to your mod directory (the folder that contains materials folder, sounds folder, etc).
### Step 3
Configure your **sourcemod/configs/serversys/*** files.
### Step 4 (Optional)
If you chose to enable databases, import **sourcemod/configs/sql-init-scripts/init.sql** into your desired database. This can be done very easily with **phpMyAdmin** or **SSH**.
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

## Extras
### Custom Plugins / Modules
Anyone can make custom plugins using the natives, forwards, and stocks provided by the files in **scripting/include**. You can also view a (not always up to date) [pawn-docgen](https://github.com/alliedmodders/pawn-docgen) API setup on my website by clicking [here](https://api.whocodes.pw/).


## Getting Help
If you've found an issue with the plugin, start a new Issue. If you need help getting set up, try contacting whocodes or another contributor to the repository and seeking help.