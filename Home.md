Welcome to the StockExchangeAI wiki!
This page is mainly here to clarify what each file does and what issues it might encounter.

# CheckAndUploadDJ.py
CheckAndUploadDJ.py has as input the CIK dictionary of the companies that want to be investigated. After this it looks up the quarterly reports of the companies and evaluates if they can be accessed via the SEC site. If this is not the case it downloads the .xls file and converts it to a .xlsx file. Once this is done it uploads it to the drive, where it than can be accessed. 

Some known errors of this are excel not closing properly and corrupted files on the SEC site. The first problem can be dealt with by restarting the program and making sure that all other programs are closed. The second one is not solved yet, but could be bypassed to skipping the company in the research (which is not ideal) and hoping that it is some of the last files it needed to upload.

# DriveCleanUp
The DriveCleanUp file gets rid of the smallest files on the drive. These small files exist, because older quarterly reports on the SEC site do not have an uploaded excel file. The excel files created and uploaded on to the drive are thus empty and of no value.