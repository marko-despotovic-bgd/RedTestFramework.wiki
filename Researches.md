### Custom run Configuration of xml file set as default configuration while coding

Idea was to use some custom made xml file as a default run configuration. Came to that when tests started to pile, and I wanted more than one test (work in progress) to be executed, but not all that had been already written. So, grouped in suites, I would run only the group where WIP test is.
After reading several articles, I came to the conclusion that I would not benefit much from creating Run Configuration mechanism. At least for automation coding level. I kept original logic that any CI (i.e. Jenkins) would use my custom suite xml file that would be placed within the project.

[custom xml run file](https://github.com/marko-despotovic-bgd/RedTestFramework/blob/master/resources/runners/testng.xml)
***

### log4j.xml

Using Rolling(File)Appender which extends suggested File Appender.
Benefit - configurable log files' sizes.

**Rolling based on:**
1. File size
2. Date and Time
4. Size and Time
3. Rolling With Automatic Compression

https://www.baeldung.com/java-logging-rolling-file-appenders
***

### Making testng.xml x-browser/x-suites customizable
Idea was to make one file that will be so flexible that we can execute practically 5 x 4 matrix, combination of browser type (supported browsers - chrome and it's headless version, firefox , edge and ie) and suite (priority-based - critical, high, medium, low). Further granularity would make no sense in suites/groups architecture.

https://howtodoinjava.com/testng/testng-parameters/
***

### geckodriver.exec for Windows demands Visual Studio redistributable runtime installed on the system

https://github.com/mozilla/geckodriver/releases

`Windows:`

`You must still have the Microsoft Visual Studio redistributable`
`runtime installed on your system for the binary to run. This`
`is a known bug which we weren't able to fix for this release.`
***

## Database


### JDBC drivers should not be registered via `Class.forName()`

https://community.sonarsource.com/t/jdbc-drivers-should-not-be-registered-via-class-forname/637


## Make connection to the db non-secure
"?useSSL=false&


## Issues with serverTimezone

java.lang.RuntimeException: java.sql.SQLException: The server time zone value 'Central Europe Summer Time' is unrecognized or represents more than one time zone. You must configure either the server or JDBC driver (via the 'serverTimezone' configuration property) to use a more specific time zone value if you want to utilize time zone support.

"useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC"
***
