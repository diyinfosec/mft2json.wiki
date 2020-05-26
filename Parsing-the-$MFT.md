
## Approach
* Parse as you go - parsing will be an ongoing effort.  
* Don't hide unknowns - at least not wilfully.
* Include MFT record slack space - might find something there. 
* Use an extensible format - [JSON](https://stackoverflow.com/a/41656941) ftw.
* Wanted to use [Kaitai struct](https://doc.kaitai.io/user_guide.html#_kaitai_struct_language) for parsing, but did not  - might reconsider later. 

## References
My main references have been:
1. [Active Disk Editor](https://www.disk-editor.org/index.html)
2. NTFS on-disk structures defined in [layout.h](https://opensource.apple.com/source/ntfs/ntfs-91.20.2/newfs/layout.h.auto.html)
3. Richard Russon's documentation at [flatcap.org](https://flatcap.org/linux-ntfs/ntfs/index.html)