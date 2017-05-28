# Supported data types

GeMSE operates on genomic features present in an _interval-based_ format, such as ChIP-seq _peaks_. GeMSE takes its input in **data** (e.g., see [this file](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/DEX_005nM_01h_GR.bed)), and **metadata** (e.g., see [this file](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/DEX_005nM_01h_GR.bed.meta)). Data and metadata are two files in the same directory with the metadata file having the same name as the data filename with a `.meta` postfix. For instance, the data file `DEX_005nM_01h_GR.bed` has `DEX_005nM_01h_GR.bed.meta` metadata file. The files are discussed in the following. 


## Metadata
Metadata are the explanatory information of the data. GeMSE reads metadata from a plain text file, where each line in the file is an attribute-value pair. For instance:  

    Treatment	DEX_5nM 1h
    Antibody or target protein	GR (sc-1003)

where `Treatment` and `Antibody or target protein` are the attributes, and respectively `DEX_5nM 1h` and `GR (sc-1003)` are their values.  See [this](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/DEX_005nM_01h_GR.bed.meta) file as a complete example. 

A user does not need to specify a metadata file, or load it separately. If a metadata file is available and following the aforementioned naming convention, then GeMSE loads the metadata files automatically when loading data files. 


## Data 

The data is a set of **intervals** each abstracting a characteristic of a region on the genome (e.g., ChIP-seq peaks in `BED` files, or mutation in `VCF` files). GeMSE loads data from tab-delimited files such as `BED`, ENCODE `broadPeak` and `narrowPeak`, `GTF`, or an arbitrary `CSV` file. For instance, see [this file](https://github.com/Genometric/GeMSE/blob/master/DemoData/A549-Immortalized-Cell-Line/DEX_005nM_01h_GR.bed). The data files can be generally grouped in two categories: `BED`-like and `GTF`. GeMSE reads three required columns `chromosome`, `start`, and `stop`. However, depending on the file type GeMSE reads various values; discussed as follows. 
 
#### `BED`-like; e.g., `BED`, `broadPeak`, `narrowPeak`, and `CSV`. 
  For such file types, GeMSE requires at least one numerical column. When such file types are selected, GeMSE shows the following window.

![Load CSV file](https://github.com/Genometric/GeMSE/blob/master/Tutorial-data/LoadCSV.png)

**Section 1** shows the first few lines (15 lines) of the selected sample. **Section 2** provides an option of specifying the number of header lines which should not be read. **Section 3** provides features for the user to configure the parser on reading any of the **numerical** columns--parser requires the `chromosome`, `start`, and `stop` to be respectively the first, second, and the third columns. In the shown example, the forth column contains names of the p-values; which is not a **numeric** attribute. To avoid this column, the checkbox `Value is numeric, and read the column` should be unchecked. The buttons `Previous Column` and `Next Column` switches between columns. In this example, `Next Column` allows configuring the parser for the fifth column, which is the `X-squared`. This column has the **numeric** attribute of the regions, hence it should be read by checking the `Value is numeric, and read the column` checkbox. Assigning a label to each column is optional. However, since this label is used in GeMSE to refer to the data read from the column, it is recommended to provide a short explanatory label.    

The settings are used for loading all the selected samples. Samples in different formats are loaded separately. Having configured the settings, clicking on `OK` button GeMSE caches the selected samples. Then it reports the process in a window as the following. 


This window provides an overview of `Loaded Samples`, and any error messages in the `Details` tab. The `Load Samples` tab shows the number of lines in each sample, and the number of loaded lines (`Feature count`). If the numbers in the two columns are different, then the line number of the dropped line and a reason for dropping it is available in the `Details` tab. See the following figure.


For instance, as shown on the following figure, _line #1_ of sample `1.bed` is dropped for two reasons: invalid `start`\\`stop` column values, and invalid `Column 5`, which is expected to be `x-squared` (a numeric value) while it is `X-squared` (a string value). The _line #1_ is a header line. Since the number of header lines on **Section 2** was set to `0`, GeMSE attempted parsing it. However, since the _line #1' does not adhere to the defined requirements, GeMSE dropped the line. Accordingly, any line in the sample (at any part of it) which do not adhere to the requirements (e.g., the required `chromosome`, `start`, and `stop` columns) and the user-defined parameters, will not be read. The ignored lines, and the reason for ignoring them is reported. 



#### `GTF`


, and at least one _numerical_ column.

