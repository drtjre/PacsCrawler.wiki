# Welcome

This is the home github of the jPacsCrawler Project.

## Compiling
Sorry, no maven yet, but to compile code just use these commands from the directory with the .java files:

```
javac -cp ./ -d ./ DateUtil.java DcmHeader.java DcmHeaderList.java DcmHeaderListOperator.java DcmtkParser.java JavaSystemCaller.java Log.java ShowResults.java jPCQuery.java jPCdbc.java

jar cvfe jPacsCrawler.jar jPacsCrawler.jPCQuery jPacsCrawler/*.class
 
```

## Usage
```
usage: jPCQuery options
	-aet AET
	-aec AEC IP PORT
	-start YYYYMMDD|today|today+-relativeDays 	# start date for search range 
	-end YYYYMMDD|today|today+-relativeDays	#  end date for search range
	-xDB http://DATABASE_URL:port	# database to send results via http post/json  
	-csv PATH	# store results as CSV file - can be used together with -xDB  
	-mod MODALITY	# modality to use for search may be multiple (ie -mod CT -mod MR -mod CR)  
	-sel DicomTag	# select clause dicom tag to retrieve - may be multiple (ie -sel StudyID -sel StudyDescription...)
	-daily hour24   # repeat daily at hour specified on a 24h format
	-SHOW_ONLY   	# display findscu calls which will be executed but do not execute 
	--help 	# show help
```

## Historic Query
Extracting six years of data to six .csv files (using major modalities)
```
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20100101 -end 20101231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2010.csv -xDB http://localhost:8983/solr/pacs/update
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20110101 -end 20111231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2011.csv -xDB http://localhost:8983/solr/pacs/updatejava
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20120101 -end 20121231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2012.csv -xDB http://localhost:8983/solr/pacs/updatejava
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20130101 -end 20131231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2013.csv  -xDB http://localhost:8983/solr/pacs/updatejava
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20140101 -end 20141231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2014.csv  -xDB http://localhost:8983/solr/pacs/updatejava
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20150101 -end 20151231 -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2015.csv -xDB http://localhost:8983/solr/pacs/updatejava
java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20160101 -end today -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/query2016.csv -xDB http://localhost:8983/solr/pacs/updatejava
```

## Daily Updates

Set jPacsCrawler to run every night at 2AM, updating from last 2 days (start="today-2" end="today"):

```

java -jar jPacsCrawler.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start today-2 -end today -mod CT -mod MR -mod PT -csv /Users/pacs/pacs_crawler/data/daily.csv -xDB http://localhost:8983/solr/pacs3/update -daily 2

```