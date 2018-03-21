### typetoken model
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

### tokenclouds model
* R code of tokenclouds model. Transfer it to python and integrate into python tokenclouds.
* The visualization tokenclouds model (working by Thomas) needs right input formats. This would be interfaces between visualization model and python tokenclouds model.