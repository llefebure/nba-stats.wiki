This page gives an overview of the data retrieval capabilities of this package. For the finer details on how to call these functions, refer to the documentation within the package. There are two functions for retrieving data in this package.

### getGenericData(endpoint, params = list())

This function retrieves a generic data source. Generic data sources include draft info, boxscores, player bio info, etc. See below for more detail on this.

### getPlayerTrackingData(year, type = NULL)

This function retrieves one or more player tracking data sources. Player tracking data contains advanced player stats such as passes made, number of drives per game, average speed on the court, etc. Each player tracking data source is a table with players as rows and stats as columns.

