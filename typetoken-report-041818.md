## typetoken
### Progress
#### 1. Select target words and context words.
In original tutorial:
```shell
$ grep -P "^[a-z][a-z]+/N.*\t\d\d+" Brown_wpr-art.tokfreq > Brown_wpr-art.NounsLowercase.minfreq10.tokfreq
$ grep -P "\w+\t\d\d+" Brown_wpr-art.tokfreq > Brown_wpr-art.minfreq10.tokfreq
$ tail -1239 Brown_wpr-art.minfreq10.tokfreq > Brown_wpr-art.minfreq10.without50mostfreq.tokfreq
```
In new typetoken model:
```python
ifman = ItemFreqManager(corpus_name, settings)
freqDict = ifman.make_item_freq(form=form)
'''
There is no need to provide sorting order of frequency list. 
The raw frequency dict in FrequencyDict class is a python dictionary. 
And a pandas dataframe is also provided in the class. 
The sorting order (only) relates to the pandas dataframe when selecting items.
So when making frequency list, we can skip the sorting order 
(default order is frequency descending). 
And users can check and reset the order later. 
'''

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
#### 2. Save and load matrix by json format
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
...wcmx.pmi.json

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

...wwmx.cos.json

            {
                "meta-data": {...},
                "matrix-data": {
                    ...
                    "matrix": {
                        "0": [1.00000000000000013, 0.06679550377945664, ...],
                        ...
                    }
                }
            }

...wwmx.cos.json.8digits

            {
                "meta-data": {...},
                "matrix-data": {
                    ...
                    "matrix": {
                        "0": ["1.0", "0.06679550r", ...],
                        ...
                    }
                }
            }

File comparison:

| matrix | dimension | num of digits | size | time cost |
| ------ | --------- | ------------- | ---- | --------- |
| ...wwmx.cos.json | 3752 X 3752 | 17 | 280M | 35s |
| ...wwmx.cos.json | 3742 X 3752 | 8 | 201M | 22s |
| ...wwmx.cos.npy | 3752 X 3752 | - | 108M | 0.1s |
| ...ccmx.cos.json | 9022 X 9022 | 17 | 1.6G | 204s |
| ...ccmx.cos.json | 9022 X 9022 | 8 | 1.1G | 134s |
| ...ccmx.cos.npy | 9022 X 9022 | - | 622M | 1.3s |

##### Questions
1. What would the dimensions of cosine similarity matrices be?  
If the dimension would often be dozens of thousands (x0,000), the size of matrices would be several GB.
2. Would cosine similarity matrices be reused (frequently)? (Are PMI matrices more frequently reused?)  
We could save a cosine matrix as numpy ndarray and store the meta information of including the filename of this _...cos.npy_ matrix into a json file.
