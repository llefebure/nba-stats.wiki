This page contains details on the internal data attached to the package. This is only relevant for developers contributing to the package as users cannot access this data.

### endpoints
This data frame has two columns, _Endpoint_ and _Parameter_. The _Endpoint_ column contains all of the possible endpoints that can be queried, and the _Parameter_ column contains the required parameters that must be passed in for the corresponding endpoint. This data frame is used internally by helper functions that let the user quickly look up endpoints and their parameters.