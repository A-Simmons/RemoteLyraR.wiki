**RemoteLyraR** is designed around the philosophy of making QUT's HPC (Lyra) resources more accessible to the average R user. This package allows the user to:
* Run R scripts and projects stored on the HPC file server
* Transfer and run locally stored projects
* Automate batch job submission

You can install the latest version of **RemoteLyraR** with 
````R
devtools::install_github("A-Simmons/RemoteLyraR")
````
If you encounter a clear bug, please file a minimal reproducible example on [github](https://github.com/A-Simmons/RemoteLyraR/issues). 



# Task Lists
- [x] Bash script completely automated. User only needs to edit their .csv file and Rscript for basic needs 
- [ ] Add functionality to load more modules than just R
- [x] Allow headers in CSV
- [ ] Add a quiet mode
