This page lists code areas which are more or less covered by unit tests.

# Integration Tests

Files are located under **tests/integration/Erfurt**.

## Store

* Adapter
  * VirtuosoIntegrationTest - Class to handle ODBC requests between Virtuoso server and Erfurt.
     * addMultipleStatements
     * addStatement
     * buildLiteralString
     * buildTripleString
     * __construct
     * countWhereMatches - Counts number of triples for given SPARQL-query
     * *existence* - Means, is class available
     * importRdf
     * listTables
     * splitArray - *(formerly array_split)*