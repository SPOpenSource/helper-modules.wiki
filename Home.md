# Welcome to the python-modules wiki!
Note: Your use of this Software is pursuant to the Silver Peak Disclaimer - see the README page for details.

This repository contains sample python modules and scripts to help customers learn how to use Silver Peak's Orchestrator REST API.
The REST API is a fully featured north- and south-bound API that supports multiple operations on the SD-WAN. To get started, a basic module "sp_orchhelper.py" is provided that supports login/logout capabilities and functions for performing basic GET/POST/PUT/DELETE operations.

## To use this class:
 - import the OrchHelper class in your own python client code
 - instantiate an OrchHelper instance with 3 optional input parameters
 - Once the class object is instantiated, call either the login() or mfa_login() functions to intiate an authenticated session to Orchestrator
 - From the client code, you can issue any Orchestrator REST API calls (see the Swagger API documentation on your specific Orchestrator instance for details).  A sample wrapper function to retrieve the inventory of all appliances is included for learning purposes.
 - when completed, issue a logout() request on the class object instance to close out the session.

## Releases Supported:
 - This base class supports all currently GA releases of Orchestrator

## Code Impact Assessment
This module has no direct functions that can change the configuration of an SD-WAN. It provides basic operations to authenticate a user and establish a communication session to the specified Orchestrator



