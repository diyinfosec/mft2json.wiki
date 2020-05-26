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
* MFT outlier analysis - based on standard deviation of the MFT record number from that directory. 
* **Number of clusters allocated to a file.**

 
## Analysis of data hiding inside the MFT:
Based on this [excellent article](https://www.forensicfocus.com/articles/analysis-of-hidden-data-in-the-ntfs-file-system/) in forensicfocus.com
* Faked bad clusters - The $BadCluster file has a data attribute with the name $Bad. Does this have any physical clusters on disk?
* Directories having $DATA attribute - this is simple to check. 
To be reviewed:
* Volume slack - Can we use info from $Boot? Does this need MBR/GPT info?  Refer [this](https://jdebp.eu/FGA/bios-parameter-block.html)
* File system slack 
* Additional clusters allocated to a file - Better to do something like NSRL hashset analysis, rather than finding this from the MFT. Allocated size vs. Real size difference can be used??
* File slack - End of the file to the end of the cluster. Can be computed and shown? 
* Modifying $Boot data - also check [this](https://www.dfir.training/windows/mft/340-vorlesung-forensik-ws11-12-kap06-ntfs-handout/file)page 7/62. 


[Also check ](https://sec-consult.com/en/blog/2018/06/pentesters-windows-ntfs-tricks-collection/)

