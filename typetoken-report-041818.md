### typetoken
#### Progress
##### 1. Select target words and context words.
In original tutorial:
```shell
$ grep -P "^[a-z][a-z]+/N.*\t\d\d+" Brown_wpr-art.tokfreq > Brown_wpr-art.NounsLowercase.minfreq10.tokfreq
$ grep -P "\w+\t\d\d+" Brown_wpr-art.tokfreq > Brown_wpr-art.minfreq10.tokfreq
$ tail -1239 Brown_wpr-art.minfreq10.tokfreq > Brown_wpr-art.minfreq10.without50mostfreq.tokfreq
```
In new typetoken model:
```python
ifman = ItemFreqManager(corpus_name, settings)
freqDict = ifman.make_item_freq(form=form, prog_bar=False)

# Brown_wpr-art.NounsLowercase.minfreq10.nodefreq
fd1 = freqDict[freqDict.freq >= 10]
fd1 = fd1[freqDict.match('item', '^[a-z][a-z]+/N.*')]
fd1 = freqDict[freqDict.match('item', '^[a-z][a-z]+/N.*'), freqDict.freq >= 10]

# Brown_wpr-art.minfreq10.without50mostfreq.nodefreq
fd2 = freqDict[freqDict.freq >= 10][:50]
```
The model could only provide a few methods to select words. But a pandas DataFrame (built on the frequency dict) is implemented as an attribute of the FrequencyDict class. Then you can get the pandas dataframe, use all methods provided by pandas to get a filtered dataframe, and create a new FrequencyDict object by this new dataframe. The dataframe has two columns, 'item' and 'freq'.
```python
df = freqDict.dataframe
df = df.filter(regex='^[a-z][a-z]+/N.*', axis=0)
df = df[df['freq'] >= 10]
df.head()
           item  freq
0     quote/NN0  3484
1      head/NN0  3243
2      time/NN0  1554
3       man/NN0  1318
4  formulum/NN0  1070

newfreqDict = FrequencyDict(df, encoding=freqDict.encoding)
```
##### 2. Save and load matrix by json format
```python
...
word_fname = ".../Brown_wpr-art.NounsLowercase.minfreq10.nodefreq"
context_fname = ".../Brown_wpr-art.minfreq10.without50mostfreq.nodefreq"
cfman = ColFreqManager(corpus_name, settings, word_fname=word_fname, context_fname=context_fname)
cfman.make_col_freq()
freqWCMX = cfman.make_WCMatrix()
wcmx_fname = ".../Brown_wpr-art.wcmx.freq.json"
freqWCMX.save(wcmx_fname)
...
freqWCMX = SparseMatrix.load(wcmx_fname, encoding=encoding)    # is it better to change 'encoding' to 'coding'?
...
pmi_fname = ".../Brown_wpr-art.wcmx.pmi.json"
pmiMTX = SparseMatrix.load(pmi_fname)
...
cos_fname = ".../Brown_wpr-art.wwmx.cos.json"
cosMTX = SquareMatrix.load(cos_fname)
...
```
File size comparison:

| matrix | dimension | num of digits | size |
| ------ | --------- | ------------- | ---- |
| ..wwmx.cos.json | 3752 X 3752 | 17 | 1.6 G |
| ..wwmx.cos.json | 3742 X 3752 | 8 | 1.1 G |
| ..ccmx.cos.json | 9022 X 9022 | 17 | 289 M |
| ..ccmx.cos.json | 9022 X 9022 | 8 | 201 M |
#### Questions
1. ItemFreqManager.make_item_freq(form='word')
Do not provide output file name for this method. Is it better to use the FrequencyDict.save() method to save the FrequencyDict object?
And when saving the FrequencyDict object to file, we have to consider about the file format (default 'json') and encoding format ('UTF-8', etc.). Also when loading the object from file, we have to know the file encoding format beforehand.