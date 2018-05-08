### typetoken model
#### tasks and problems
* automatically load default configuration file which is in the directory of typetoken module.
* Reorder a matrix based 'freq' or 'alpha' sorting order for row or column. This method would help users to reorder the matrix and the rowDict or colDict based on an order 'freq' or 'alpha'.
For example, if the rowDict of a matrix is sorted on 'freq' descending order, then you can use this method to reorder rowDict by 'alpha' order and of course the real matrix by the new rowDict.

* Method: Matrix.is_item_in_row(), Matrix.is_item_in_col().
Check whether an item is in the rowDict or colDict of a matrix.

* modify matrix save methods. Save row words to ids mapping, column words to ids mapping and scipy/numpy matrix into one file (currently decided to be json or csv file).
  * csv file format
  * json file format: currently view, json format would be a better choice. Since we could also save meta information into the file as we save the matrix. If we save _settings_ and _corpus name_ into matrix file, we could derive the settings based on which this matrix was generated. And also we can save row and column item frequency dicts into the file. Based on these data, we could generate the original matrix object.
    * current format:

            {
                "meta-data": {
                    "corpus-name": "Brown_wpr-art",
                    "settings": {...}
                },
                "matrix-data": {
                    "row-dict": {
                        "rowid2item": [...],
                        "row-freq-dict": {...}
                    },
                    "col-dict": {
                        "colid2item": [...],
                        "col-freq-dict": {...}
                    },
                    "matrix": {
                        "1765":{
                            "16606": 2.726213910671469,
                            ...
                        },
                        "3724":{...},
                        ...
                }
            }

    * double quotes problem
    * file size comparison (different indents, float decimal points)
  * compare these two file formats. Which one is better for storing matrices (time cost, file size, etc.)?
  * Kris' trick. Sort words by frequency to save space for matrix file.
#### Questions
1. ItemFreqManager.make_item_freq(form='word')
Do not provide output file name for this method. Is it better to use the FrequencyDict.save() method to save the FrequencyDict object?
And when saving the FrequencyDict object to file, we have to consider about the file format (default 'json') and encoding format ('UTF-8', etc.). Also when loading the object from file, we have to know the file encoding format beforehand.
### tokenclouds model
* R code of tokenclouds model. Transfer it to python and integrate into python tokenclouds.
* The visualization tokenclouds model (working by Thomas) needs right input formats. This would be interfaces between visualization model and python tokenclouds model.