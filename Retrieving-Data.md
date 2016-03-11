This page gives an overview of the data retrieval capabilities of this package. For the finer details on how to call these functions, refer to the documentation within the package. Also see the package vignettes for more information (`browseVignettes("rNBA")`). There are two functions for retrieving data in this package.

### getGenericData

This function retrieves a generic data source. You pass in as arguments a data source and a list of the required parameters. The helper functions below show how to fill in these arguments.

###### searchEndpoints

This function lets you browse the available data sources that can be retrieved with getGenericData.

###### getEndpointParams

This function gives you the required parameters for a specific data source that must be passed to getGenericData. Note that once you have the list of required parameters, you must specify values for these parameters when making the call to getGenericData. For example, one parameter is "Season", so you need to specify which season you're interested in. See the wiki page for Endpoint Parameter Format for more information on this.

###### getIDMappings

Two common parameters are "PlayerID" and "TeamID". These are integers identifying unique teams and players. This function returns a mapping between player and team ID's to player and team names.

###### searchIDMappings

This function is a convenient wrapper for searching the mapping returned by getIDMappings. For example, you can use this function to quickly get the ID for your favorite team or player. 

### getPlayerTrackingData

This function retrieves one or more player tracking data sources. Player tracking data contains advanced player stats such as passes made, number of drives per game, average speed on the court, etc. Each player tracking data source is a table with players as rows and stats as columns.

