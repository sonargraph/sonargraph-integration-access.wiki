As the central page of this repo indicates, this project provides a Java API to process XML reports generated with Sonargraph.

## Usage
If you want to access the information contained in a Sonargraph XML report, best way to get familiar with the API is to take a look at the JUnit tests. A good starting point is com.hello2morrow.sonargraph.integration.access.apitest.SonargraphSystemControllerTest

The main design idea is that the ControllerFactory is used to initalize an ISonargraphSystemController which is used to read an XML report and is subsequently used to generate IInfoProcessor instances (either on system or module level) that allow access to metrics, issues, etc.

## Generating a Delta
As of version 3.0, it is possible to generate a delta for two XML reports, allowing to check what has been changed.
There is a main program available that can be called with the following command-line and two mandatory arguments: The first being the baseline report and the second the XML report that is compared against the baseline.
If no output file is specified as the third parameter, the info is printed to the console.

`java -cp ../../target/sonargraph-integration-access-3.0.0.jar `
    `com.hello2morrow.sonargraph.integration.access.ReportDiff `
        `<path-to-baseline-report-xml> <path-to-report-xml> <optional: output-file-path>`

