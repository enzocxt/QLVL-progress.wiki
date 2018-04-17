### typetoken
#### Questions
1. ItemFreqManager.make_item_freq(form='word')
Do not provide output file name for this method. Is it better to use the FrequencyDict.save() method to save the FrequencyDict object?
And when saving the FrequencyDict object to file, we have to consider about the file format (default 'json') and encoding format ('UTF-8', etc.). Also when loading the object from file, we have to know the file encoding format beforehand.