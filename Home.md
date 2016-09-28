# Welcome

This is the home github of the jPacsCrawler Project.

## Compiling
Sorry, no maven yet, but to compile code just use these commands from the directory with the .java files:

```
javac -cp ./ -d ./ DateUtil.java DcmHeader.java DcmHeaderList.java DcmHeaderListOperator.java DcmtkParser.java JavaSystemCaller.java Log.java ShowResults.java jPCQuery.java jPCdbc.java

jar cvfe jPacsCrawler.jar jPacsCrawler.jPCQuery jPacsCrawler/*.class
 
```

                                                                   