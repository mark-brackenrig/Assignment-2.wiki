# Data consistency guidelines

Approaches for consistency when coding and accessing data sources.

## Working with data files ...

-> Establish fie naming convention
-> All derived data must be given a new and unique file name
-> Communicate the purpose of each 
-> Gdrive is lock down - back up to parallel folder (Martin & Danny)

## Working in R …

1. Reference Gdrive as "G:\Team Drives\STDS - Assignment 2 - 3MDL\Dataset\AirBnB"
2. Check first for data in Gdrive -> load from here.  If not found, get from external location (eg: google api, url etc)
3. If mucking around on local copies of data files for explorative purposes, caution must be taken if pushing back up to Gdrive.  No files in Gdrive may be overwritten without prior approval from the ENTIRE group.