## Example FINDSCU command generated from version 1.01 of PacsCrawler

### Command Line Example - single day (20160101) single modality (CT)
```
java -jar pacscrawler-1.01-SNAPSHOT.jar -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v -SHOW_ONLY -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20160101 -end 20160101 - -mod CT  -csv /Users/pacs/pacs_crawler/data/tmp.csv
DEBUG: jPCQuery ver 0.096.
```
### Generated findscu Calls
```
findscu -to 6000 -v -S -k 0008,0052=SERIES -aec AE_ARCH2_4PR 10.5.66.74 104 -aet YETI -k PatientName -k PatientBirthDate -k PatientID -k PatientSex -k StudyID -k StudyDate -k Modality -k AccessionNumber -k BodyPartExamined -k StudyDescription -k SeriesDescription -k SeriesNumber -k InstanceNumber -k ReferringPhysicianName -k InstitutionName -k StudyInstanceUID -k SeriesInstanceUID -k StudyDate=20160101 -k SeriesDate=20160101 -k Modality=CT -k SeriesTime=000000-115959 

findscu -to 6000 -v -S -k 0008,0052=SERIES -aec AE_ARCH2_4PR 10.5.66.74 104 -aet YETI -k PatientName -k PatientBirthDate -k PatientID -k PatientSex -k StudyID -k StudyDate -k Modality -k AccessionNumber -k BodyPartExamined -k StudyDescription -k SeriesDescription -k SeriesNumber -k InstanceNumber -k ReferringPhysicianName -k InstitutionName -k StudyInstanceUID -k SeriesInstanceUID -k StudyDate=20160101 -k SeriesDate=20160101 -k Modality=CT -k SeriesTime=120000-235959 

```