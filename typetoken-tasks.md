### typetoken model
* modify matrix save methods. Save row words to ids mapping, column words to ids mapping and scipy/numpy matrix into one file (currently decided to be json or csv file).
  * csv file format
  * json file format (solve double quotes problem): currently view, json format would be a better choice. Since we could also save meta information into the file as we save the matrix. Those meta information includes _settings_ and _corpus name_. 
  * compare these two file formats. Which one is better for storing matrices (time cost, file size, etc.)?
  * Kris' trick. Sort words by frequency to save space for matrix file.

### tokenclouds model
* R code of tokenclouds model. Transfer it to python and integrate into python tokenclouds.
* The visualization tokenclouds model (working by Thomas) needs right input formats. This would be interfaces between visualization model and python tokenclouds model.