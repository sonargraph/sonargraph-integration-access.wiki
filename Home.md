As the central page of this repo indicates, this project provides a Java API to process XML reports generated with Sonargraph.

As of version 3.0, it is possible to generate a delta for two XML reports, allowing to check what has been changed.
There is a main program available that can be called with the following command-line and two mandatory arguments: The first being the baseline report and the second the XML report that is compared against the baseline.
If no output file is specified as the third parameter, the info is printed to the console.

`java -cp ../../target/sonargraph-integration-access-3.0.0.jar `
    `com.hello2morrow.sonargraph.integration.access.ReportDiff `
        `<path-to-baseline-report-xml> <path-to-report-xml> <optional: output-file-path>`

