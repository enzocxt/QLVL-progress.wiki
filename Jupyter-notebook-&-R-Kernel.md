### Install a Python2 kernel in Python3 VENV
[Install Kernels](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)  
[Jupyter Directories](https://jupyter.readthedocs.io/en/latest/projects/jupyter-directories.html)
```
(PY3_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user --name PY3_VENV --display-name "Python3(PY3_VENV)"
Installed kernelspec PY3_VENV in /home/enzocxt/.local/share/jupyter/kernels/py3_venv
(PY_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user --name PY_VENV --display-name "Python2(PY_VENV)"
Installed kernelspec PY_VENV in /home/enzocxt/.local/share/jupyter/kernels/py_venv
```
Example of kernel.json
```
{
 "display_name": "Python2(PY_VENV)", 
 "language": "python", 
 "argv": [
  "/home/enzocxt/Projects/VENV/PY_VENV/bin/python", 
  "-m", 
  "ipykernel_launcher", 
  "-f", 
  "{connection_file}"
 ]
}
```

```
(PY3_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user
Installed kernelspec python3 in /home/enzocxt/.local/share/jupyter/kernels/python3
```

The __`--prefix`__ parameter will help jupyter create a kernel in the path of `--prefix/share/jupyter/kernels/python3`
```
(PY3_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --prefix=/home/enzocxt/.local --name python3 --display-name "Python3(PY3_VENV)"
Installed kernelspec python3 in /home/enzocxt/.local/share/jupyter/kernels/python3
```

There is also a path in `/home/enzocxt/Project/VENV/PY3_VENV/share/jupyter/kernels`. So you can use `--prefix` parameter to set the store path of a new kernel to this path.
```
(PY3_VENV) enzocxt@Ubuntu-KUL:~/Projects/VENV/PY3_VENV$ python -m ipykernel install --prefix=/home/enzocxt/Projects/VENV/PY3_VENV/ --name python2 --display-name "Python 2"
Installed kernelspec python2 in /home/enzocxt/Projects/VENV/PY3_VENV/share/jupyter/kernels/python2
```

### R Install
```
make[3]: Leaving directory '/tmp/RtmpXBHWNx/R.INSTALL50d0761b6e41/mgcv/src'
installing to /home/enzocxt/.local/packages/R-3.4.4/library/mgcv/libs
** R
** data
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (mgcv)
make[2]: Leaving directory '/home/enzocxt/.local/packages/R-3.4.4/src/library/Recommended'
make[1]: Leaving directory '/home/enzocxt/.local/packages/R-3.4.4/src/library/Recommended'
make[1]: Entering directory '/home/enzocxt/.local/packages/R-3.4.4/src/library'
'pdflatex' is needed to make vignettes but is missing on your system.
make[1]: Leaving directory '/home/enzocxt/.local/packages/R-3.4.4/src/library'
make[1]: Entering directory '/home/enzocxt/.local/packages/R-3.4.4'
configuring Java ...
Java interpreter : /usr/lib/jvm/java-8-openjdk-amd64//jre/bin/java
Java version     : 1.8.0_181
Java home path   : /usr/lib/jvm/java-8-openjdk-amd64/
Java compiler    : not present
Java headers gen.: 
Java archive tool: 

trying to compile and link a JNI program 
detected JNI cpp flags    : 
detected JNI linker flags : -L$(JAVA_HOME)/jre/lib/amd64/server -ljvm
make[2]: Entering directory '/tmp/Rjavareconf.kEZgH4'
gcc -I/home/enzocxt/.local/packages/R-3.4.4/include -DNDEBUG   -I/usr/local/include   -fpic  -g -O2  -c conftest.c -o conftest.o
conftest.c:1:17: fatal error: jni.h: No such file or directory
compilation terminated.
/home/enzocxt/.local/packages/R-3.4.4/etc/Makeconf:159: recipe for target 'conftest.o' failed
make[2]: *** [conftest.o] Error 1
make[2]: Leaving directory '/tmp/Rjavareconf.kEZgH4'
Unable to compile a JNI program


JAVA_HOME        : /usr/lib/jvm/java-8-openjdk-amd64/
Java library path: 
JNI cpp flags    : 
JNI linker flags : 
Updating Java configuration in /home/enzocxt/.local/packages/R-3.4.4
Done.

make[1]: Leaving directory '/home/enzocxt/.local/packages/R-3.4.4'
```