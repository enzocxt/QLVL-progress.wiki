###
Default `word-line-machine` or `token-line-machine` is:
```
retVal["token-line-machine"] = re.compile(r"""
      ([^\t]+)   \t
      ([^\t(]+)  [(]   ([^\t)]*)  [)]   \t
      ([^\t]+)
      """, re.VERBOSE)
```
Single boundary or left-right boundary
```
retVal["single-boundary-machine"] = re.compile(r"""
      <  [^>\t]+  >
      """, re.VERBOSE)
retVal["left-boundary-machine"]  = re.compile(r"""
        ^  <artikel naam  =  "([^"]+)"   >  $""", re.VERBOSE)
retVal["right-boundary-machine"]  = re.compile(r"""
        ^</artikel>$""", re.VERBOSE)
```
`get` lambdas
```
retVal["get-token"]        = lambda m: m.group(4) + "/" + m.group(2)
retVal["get-colloc"]      = lambda m: m.group(4) + "/" + m.group(2)
retVal["get-node"]        = lambda m: m.group(4) + "/" + m.group(2)
retVal["get-pos"]          = lambda m: m.group(2)
retVal["get-lemma"]        = lambda m: m.group(4)
retVal["get-wordform"]     = lambda m: m.group(1)
```

### COHA
`/home/semmetrix/nepho/COHA55-64` (10814 files in it)

files like `mag_1956_185690.txt` and files like `news_1960_721219.txt`

```
retVal["token-line-machine"] = re.compile(r"""
                   ([^\t]+)   \t
                   ([^\t]+)   \t
                   ([^\t]+)   
      """, re.VERBOSE)
retVal["get-token"]        = lambda m: m.group(2) + "/" + m.group(3)
# [the following two commented out features are not yet used]
#retVal["get-colloc"]      = lambda m: m.group(4) + "/" + m.group(2)
#retVal["get-node"]        = lambda m: m.group(4) + "/" + m.group(2)
retVal["get-pos"]          = lambda m: m.group(3)
retVal["get-lemma"]        = lambda m: m.group(2)
retVal["get-wordform"]     = lambda m: m.group(1)
# ---
retVal["cfiles-enc"]   = "latin1"   # applies to corpus files
```

### LeNC-wpr-art
`BL_19990104_01.wpr`
```
<artikel naam="tempDir/MED1002740_45242421.XML">
<alpino_ds alpinoinputfile="BL00006" linenumber="30" parsed="1">
Geen    det     geen
probleem        noun    probleem
voor    prep    voor
meeste  adj     meest
voetbalvelden   noun    voetbalveld
-       punct   -
Stevaert        name    Stevaert
wil     verb    wil
echter  adv     echter
geen    det     geen
algemene        adj     algemeen
regularisatie   noun    regularisatie
</alpino_ds>
<alpino_ds alpinoinputfile="BL00006" linenumber="31" parsed="0">
HASSELT
-
</alpino_ds>
...
</artikel>
```
Settings
```
retVal["c"] = re.compile(r"""
      ([^\t]+)   \t
      ([^\t(]+)  [(]   ([^\t)]*)  [)]   \t
      ([^\t]+)
      """, re.VERBOSE)
    retVal["boundary-detection-mechanism"] = BOUNDARY_MECH_LEFTRIGHT
    retVal["left-boundary-machine"]  = re.compile(r"""
        ^  <artikel naam  =  "([^"]+)"   >  $""", re.VERBOSE)
    retVal["right-boundary-machine"]  = re.compile(r"""
        ^</artikel>$""", re.VERBOSE)
    retVal["get-token"]        = lambda m: m.group(4) + "/" + m.group(2)
    # [the following two commented out features are not yet used]
    #retVal["get-colloc"]      = lambda m: m.group(4) + "/" + m.group(2)
    #retVal["get-node"]        = lambda m: m.group(4) + "/" + m.group(2)
    retVal["get-pos"]          = lambda m: m.group(2)
    retVal["get-lemma"]        = lambda m: m.group(4)
    retVal["get-wordform"]     = lambda m: m.group(1)
    # ---
    retVal["wordlist-enc"]  = "utf-8"   # default encoding of word lists
                                        # such as lists of stop words etc.
    retVal["colstats-enc"]  = "utf-8"   # applies to all colstats files
                                        # should be set to "latin1" for
                                        # older files.    
    retVal["cfiles-enc"]   = "latin1"   # applies to corpus files

```
### SoNaR
```
retVal["token-line-machine"] = re.compile(r"""
      ([^\t]+)   \t
      ([^\t]+)   \t
      ([^\t]+)
      """, re.VERBOSE)
retVal["get-token"]        = lambda m: m.group(2).lower() + "/" + m.group(1)
# [the following two commented out features are not yet used]
#retVal["get-colloc"]      = lambda m: m.group(2).lower() + "/" + m.group(1)
#retVal["get-node"]        = lambda m: m.group(2).lower() + "/" + m.group(1)
retVal["get-pos"]          = lambda m: m.group(1)
retVal["get-lemma"]        = lambda m: m.group(2).lower()
retVal["get-wordform"]     = lambda m: m.group(3)
# ---
retVal["cfiles-enc"]   = "latin1"   # applies to corpus files
```
### CGN
```
retVal["token-line-machine"] = re.compile(r"""
                   ([^\t]+)   \t
                   ([^\t(]+)  [(]   ([^\t)]*)  [)]   \t
                   ([^\t]+)   
      """, re.VERBOSE)
retVal["get-token"]        = lambda m: m.group(4) + "/" + m.group(2)
# [the following two commented out features are not yet used]
#retVal["get-colloc"]      = lambda m: m.group(4) + "/" + m.group(2)
#retVal["get-node"]        = lambda m: m.group(4) + "/" + m.group(2)
retVal["get-pos"]          = lambda m: m.group(2)
retVal["get-lemma"]        = lambda m: m.group(4)
retVal["get-wordform"]     = lambda m: m.group(1)
# ---
retVal["cfiles-enc"]   = "latin1"   # applies to corpus files
```
