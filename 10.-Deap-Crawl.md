Query for Image data>

(note where clauses later in command line over-write earlier where clauses, so query is at IMAGE level not SERIES level.  This is useful for recycling an existing base string findscu to SERIES level by simply takking on an IMAGE where). 
```
MC526512:out pacs$ findscu -v -S -k 0008,0052=SERIES  -aet YETI  -aec AE_ARCH2_4PR 10.5.66.74 104 -k AccessionNumber=24422373 -k InstanceNumber=1 -k SeriesNumber=4 -k SOPInstanceUID -k StudyInstanceUID -k SeriesInstanceUID -k 0008,0052=IMAGE
I: Requesting Association
I: Association Accepted (Max Send PDV: 65524)
I: ===================== OUTGOING DIMSE MESSAGE ====================
I: Message Type                  : C-FIND RQ
I: Presentation Context ID       : 1
I: Message ID                    : 1
I: Affected SOP Class UID        : FINDStudyRootQueryRetrieveInformationModel
I: Data Set                      : present
I: Priority                      : low
I: ======================= END DIMSE MESSAGE =======================
I: Find SCU Request Identifiers:
I: 
I: # Dicom-Data-Set
I: # Used TransferSyntax: Unknown Transfer Syntax
I: (0008,0018) UI (no value available)                     #   0, 0 SOPInstanceUID
I: (0008,0050) SH [24422373]                               #   8, 1 AccessionNumber
I: (0008,0052) CS [IMAGE]                                  #   6, 1 QueryRetrieveLevel
I: (0020,000d) UI (no value available)                     #   0, 0 StudyInstanceUID
I: (0020,000e) UI (no value available)                     #   0, 0 SeriesInstanceUID
I: (0020,0011) IS [4]                                      #   2, 1 SeriesNumber
I: (0020,0013) IS [1]                                      #   2, 1 InstanceNumber
I: 
W: ---------------------------
W: Find Response: 1 (Pending)
W: 
W: # Dicom-Data-Set
W: # Used TransferSyntax: Little Endian Explicit
W: (0008,0018) UI [1.3.12.2.1107.5.1.4.83100.30000016010506493743800009966] #  56, 1 SOPInstanceUID
W: (0008,0050) SH [24422373]                               #   8, 1 AccessionNumber
W: (0008,0052) CS [IMAGE ]                                 #   6, 1 QueryRetrieveLevel
W: (0008,0054) AE [AE_ARCH2_4PR]                           #  12, 1 RetrieveAETitle
W: (0008,0056) CS [ONLINE]                                 #   6, 1 InstanceAvailability
W: (0020,000d) UI [1.2.840.113619.6.95.31.0.3.4.1.4285.13.24422373] #  48, 1 StudyInstanceUID
W: (0020,000e) UI [1.3.12.2.1107.5.1.4.83100.30000016010506493743800009965] #  56, 1 SeriesInstanceUID
W: (0020,0011) IS [4 ]                                     #   2, 1 SeriesNumber
W: (0020,0013) IS [1 ]                                     #   2, 1 InstanceNumber
W: 

```

Working Movescu examples:
```
movescu  -v  -S  -aet YETI  -aec AE_ARCH2_4PR 10.5.66.74 104 +P 11112   -k 0008,0052="IMAGE" --output-directory /tmp/m3  -k StudyInstanceUID=1.2.840.113619.6.95.31.0.3.4.1.4285.13.24422373 -k SeriesInstanceUID=1.3.12.2.1107.5.1.4.83100.30000016010506493743800009965 -k SOPInstanceUID=1.3.12.2.1107.5.1.4.83100.30000016010506493743800009966 /Applications/dcmtk/dcm.in


 movescu  -v  -S  -aet YETI  -aec AE_ARCH2_4PR 10.5.66.74 104 +P 11112   -k 0008,0052="IMAGE" --output-directory /tmp/m1  -k StudyInstanceUID="1.2.276.0.18.14.200.2.0.0.20100101.123802.96" -k SeriesInstanceUID="1.3.12.2.1107.5.1.4.49001.30000010010105242148400000475" -k SOPInstanceUID=1.3.12.2.1107.5.1.4.49001.30000010010105242148400000509 /Applications/dcmtk/dcm.in
```


Results of Crawl for CT of 1 month:
```
MC526512:jpc pacs$ echo "DeepQuery JAN2015...";date; java -cp jpc.jar jPacsCrawler.jPCQuery -DEEP  -aet YETI -aec AE_ARCH2_4PR 10.5.66.74 104  -v  -sel PatientName -sel PatientBirthDate -sel PatientID -sel PatientSex -sel StudyID -sel StudyDate -sel Modality -sel AccessionNumber -sel BodyPartExamined -sel StudyDescription -sel SeriesDescription -sel SeriesNumber -sel InstanceNumber -sel ReferringPhysicianName -sel InstitutionName -sel StudyInstanceUID -sel SeriesInstanceUID -start 20150101 -end 20150131 -mod CT   -csv /Users/pacs/pacs_crawler/data/dq2016JANCT.csv > out.txt ; date
DeepQuery JAN2015...
Wed Nov 16 12:56:27 CET 2016
Wed Nov 16 17:21:11 CET 2016

```

