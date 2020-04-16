### Custom run Configuration of xml file set as default configuration while coding

Idea was to use some custom made xml file as a default run configuration. Came to that when tests started to pile, and I wanted more than one test (work in progress) to be executed, but not all that had been already written. So, grouped in suites, I would run only the group where WIP test is.
After reading several articles, I came to the conclusion that I would not benefit much from creating Run Configuration mechanism. At least for automation coding level. I kept original logic that any CI (i.e. Jenkins) would use my custom suite xml file that would be placed within the project.

**custom xml run file**
`
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
  
<suite name="P1 Suite" verbose="1" >
  <suite-files>
    <suite-file path="suites/p1-tests.xml" />
    <!--suite-file path="suites/p2-tests.xml" /-->
  </suite-files>
</suite>
`
