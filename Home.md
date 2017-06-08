
## The following video explains GeMSE's mission, and more videos explaining how to use it, are at [this playlist](https://youtu.be/B0hVsd9SE5Q?list=PLfWxoOMC6swJBgu4nIDgsoXO_sLuGnIqF).

[![GeMSE intro](https://img.youtube.com/vi/75FCAoSmioA/0.jpg)](https://www.youtube.com/watch?v=75FCAoSmioA)

# Documentation
1. [Interface](https://github.com/Genometric/GeMSE/wiki/Interface)
2. [Load data](https://github.com/Genometric/GeMSE/wiki/Load-Data)
3. [Transitions](https://github.com/Genometric/GeMSE/wiki/Transitions)
4. [Dendrogram Panel](https://github.com/Genometric/GeMSE/wiki/Dendrogram-panel)
5. [Pattern Exploration](https://github.com/Genometric/GeMSE/wiki/Pattern-Exploration)
6. [Connect to R](https://github.com/Genometric/GeMSE/wiki/Connect-to-R)


# Requirements 
The GeMSE application is packed with all its dependencies. However, you need to do the following setups: 
- make sure `Java Runtime Environment` (version 8 or newer) is installed. You can download it from [here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).
- [Optional] [configure `R`](https://github.com/Genometric/GeMSE/wiki/Connect-to-R).



# Quick start

1. Download the three dummy files from [this page](https://github.com/Genometric/GeMSE/tree/master/DemoData/Homogeneous-data).
2. [Download](https://github.com/Genometric/GeMSE/blob/master/GeMSE/Build/GeMSE-latest-version.jar) the latest version of GeMSE, and run it by double clicking on the file. 
3. Goto `File > Load`, and in the opened window, browse to the folder in which the files of step #1 are downloaded.
4. Make sure the file type is set to `Browser Extensible Data (BED)`. 
5. Select the three files, and click `Open`. 
6. _Uncheck_ the `Value is numeric, and read the column` check box. 
7. Click `Next Column`.
8. _Check_ the `Value is numeric, and read the column` check box. 
9. Click `OK`.
10. Click `YES`.
11. Click `Create Genometric Space` button. 

See [this video](https://www.youtube.com/watch?v=h9FbXNukdQY) on how to load the files.

 




# Download Sample Data
(_See [this](https://github.com/Genometric/GeMSE/wiki/Load-Data) page on how to load files_) 
- Download three dummy homogeneous files from [here](https://github.com/Genometric/GeMSE/tree/master/DemoData/Homogeneous-data), and three dummy heterogeneous files and a reference sample from [here](https://github.com/Genometric/GeMSE/tree/master/DemoData/Heterogeneous-data) ([what are homogeneous/heterogeneous files?](https://github.com/Genometric/GeMSE/wiki/Load-Data#homogeneous-and-heterogeneous-files)). See [this video](https://youtu.be/h9FbXNukdQY?list=PLfWxoOMC6swJBgu4nIDgsoXO_sLuGnIqF) on how to load these files.

- Download real data and metadata from [this page](https://github.com/Genometric/GeMSE/tree/master/DemoData/A549-Immortalized-Cell-Line). These files were originally downloaded from ENCODE ([links to the source files](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/Refs.md)), then are processed using [MuSERA](https://www.ncbi.nlm.nih.gov/pubmed/27013647) (using [this](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/MuSERA%20batch-mode%20at-Job.xml) at-Job file). See [this video] for how GeMSE facilitates exploring these files.


# Use-case with Real Data
[This video](https://www.youtube.com/watch?v=n2wXoT21o94&index=3&list=PLfWxoOMC6swJBgu4nIDgsoXO_sLuGnIqF) explains GeMSE functionalities using real data. The data used in this video are available from [this page](https://github.com/Genometric/GeMSE/tree/master/DemoData/A549-Immortalized-Cell-Line).
