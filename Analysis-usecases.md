## Some general questions:
* List of files and directories in a volume 
* What are the attributes found in this NTFS volume?
* What are the top-n largest/smallest files in this volume?
* Which file has the maximum number of attributes?
* Give me a split of in-use vs deleted files
* Windows build number (from the $UpCase:INFO stream)

## Forensics - the usual ones: 
* List deleted files/directories. 
* Which files have Alternate Data Streams?
* URLs of downloaded files (from Zone.Identifier ADS)
* Print contents of resident data attributes. 
* ObjectID analysis - [David Cowen's blog](https://www.hecfblog.com/search/label/objectid)
* List of files that were deleted by emptying the recycle bin. 
* Generate a timeline based on SI and/or FN timestamps
* Most recently changed files in a volume (based on $LogFile sequence number)
 
## Analysis of data hiding inside the MFT:
Based on this [excellent article](https://www.forensicfocus.com/articles/analysis-of-hidden-data-in-the-ntfs-file-system/) in forensicfocus.com
* MFT outlier analysis - based on standard deviation of the MFT record number from that directory. 
