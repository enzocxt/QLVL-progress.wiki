### Install a Python2 kernel in Python3 VENV
[Install Kernels](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)  
[Jupyter Directories](https://jupyter.readthedocs.io/en/latest/projects/jupyter-directories.html)

In every Python virtual environment, you can install a jupyter kernel. With __`--user`__ parameter, the kernels will be installed for the local user. 
```
(PY3_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user
Installed kernelspec python3 in /home/enzocxt/.local/share/jupyter/kernels/python3
(PY3_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user --name PY3_VENV --display-name "Python3(PY3_VENV)"
Installed kernelspec PY3_VENV in /home/enzocxt/.local/share/jupyter/kernels/py3_venv
(PY_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --user --name PY_VENV --display-name "Python2(PY_VENV)"
Installed kernelspec PY_VENV in /home/enzocxt/.local/share/jupyter/kernels/py_venv
```

The __`--prefix`__ parameter will help jupyter create a kernel in the path of `--prefix/share/jupyter/kernels/python3`.  
There is also a path in `/home/enzocxt/Project/VENV/PY3_VENV/share/jupyter/kernels`. So you can use `--prefix` parameter to set the store path of a new kernel to this path.
```
(PY3_VENV) enzocxt@Ubuntu-KUL:~/Projects/VENV/PY3_VENV$ python -m ipykernel install --prefix=/home/enzocxt/Projects/VENV/PY3_VENV/ --name python2 --display-name "Python 2"
Installed kernelspec python2 in /home/enzocxt/Projects/VENV/PY3_VENV/share/jupyter/kernels/python2
```

So a good way to create a Python2 kernel for Python3 virtualenv is: activate Python 2 virtual environment, execute ipykernel command to create a kernel with the Python 3 virtualenv path as the parameter `--prefix`
```
(PY_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --prefix=/home/enzocxt/Projects/VENV/PY3_VENV --name python2 --display-name "Python 2 (PY_VENV)"
Installed kernelspec python2 in /home/enzocxt/Projects/VENV/PY3_VENV/share/jupyter/kernels/python2
```

A jupyter kernel (which is a folder of files) is movable. After installing a kernel and putting it somewhere, you can copy it to the path you want. 
```
~/.local/share/jupyter/kernels$ ls python2
kernel.json  logo-32x32.png  logo-64x64.png
```
So a good way to create a Python2 kernel for Python3 virtualenv could also be: 
```
(PY_VENV) enzocxt@Ubuntu-KUL:~$ python -m ipykernel install --prefix=/home/enzocxt/.local --name python2 --display-name "Python 2 (PY_VENV)"
Installed kernelspec python2 in /home/enzocxt/.local/share/jupyter/kernels/python2
(PY_VENV) enzocxt@Ubuntu-KUL:~$ cp -r ~/.local/share/jupyter/kernels/python2 ~/Projects/VENV/PY3_VENV/share/jupyter/kernels/python2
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

### R Install
#### Install R on local
[`configure: error: zlib library and headers are required`](https://unix.stackexchange.com/questions/343452/how-to-install-r-3-3-1-in-my-own-directory)
```
checking for zlib.h... yes
checking if zlib version >= 1.2.5... no
checking whether zlib support suffices... configure: error: zlib library and headers are required
```
Cannot find a solution!

So using R-2.13.0, configure and make successfully.
```
Warning message:
In getDependencies(pkgs, dependencies, available, lib) :
  package ‘devtools’ is not available (for R version 2.13.0)
```

Download a R source package, and extract it. Enter in and:
```
$ ./configure
...
$ make
...
enzocxt@Ubuntu-KUL:~/.local/packages/R-3.4.4$ ln -s /home/enzocxt/.local/bin/R /home/enzocxt/.local/packages/R-3.4.4/bin/R
```
Then if the path `/home/enzocxt/.local/bin` in the system paths, there is a local R to use.  
Follow steps in [Installation of IRkernel](https://irkernel.github.io/installation/) using this R.  
```
> IRkernel::installspec()
Error in IRkernel::installspec() :
  jupyter-client has to be installed but “jupyter kernelspec --version” exited with code 127.
```
This error came out because there is no `jupyter` existing in your system. Since we only have jupyter in Python virtual environments. But we can create a link file in `/home/enzocxt/.local/bin` or even `/usr/local/bin` (if the previous one is not in system paths) by the jupyter in Python virtualenv.  
Then when we go to R and install jupyter kernelspec again, R will find a jupyter.
```
> IRkernel::installspec()
[InstallKernelSpec] Installed kernelspec ir in /home/enzocxt/.local/share/jupyter/kernels/ir
```
After creation of R kernel, we can move this kernel to our Python virtualenv. And we can use it in Python virtualenv.

### Installation error
#### tar error
On `aardvark` folder in which symlink cannot be created, errors turn out.  
```
root@r2d2:/home/aardvark/tools/.local/packages# tar zxf R-3.4.4.tar.gz 
tar: R-3.4.4/src/library/Recommended/cluster.tgz: Cannot create symlink to `cluster_2.0.6.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/class.tgz: Cannot create symlink to `class_7.3-14.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/survival.tgz: Cannot create symlink to `survival_2.41-3.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/MASS.tgz: Cannot create symlink to `MASS_7.3-49.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/codetools.tgz: Cannot create symlink to `codetools_0.2-15.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/lattice.tgz: Cannot create symlink to `lattice_0.20-35.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/Matrix.tgz: Cannot create symlink to `Matrix_1.2-12.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/nlme.tgz: Cannot create symlink to `nlme_3.1-131.1.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/mgcv.tgz: Cannot create symlink to `mgcv_1.8-23.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/rpart.tgz: Cannot create symlink to `rpart_4.1-13.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/KernSmooth.tgz: Cannot create symlink to `KernSmooth_2.23-15.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/boot.tgz: Cannot create symlink to `boot_1.3-20.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/foreign.tgz: Cannot create symlink to `foreign_0.8-69.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/nnet.tgz: Cannot create symlink to `nnet_7.3-12.tar.gz': Operation not supported
tar: R-3.4.4/src/library/Recommended/spatial.tgz: Cannot create symlink to `spatial_7.3-11.tar.gz': Operation not supported
tar: R-3.4.4/tests/Pkgs/pkgA: Cannot create symlink to `xDir/pkg': Operation not supported
tar: Exiting with failure status due to previous errors
```

```
checking for ICU... yes
checking for X... ./configure: line 38330: conftest.c: No such file or directory
sed: can't read conftest.c: No such file or directory
no
configure: error: --with-x=yes (default) and X11 headers/libs are not available
```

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

In jupyter notebook
```
%load_ext rpy2.ipython
Error in IRkernel::installspec() : 
  jupyter-client has to be installed but “jupyter kernelspec --version” exited with code 127.
```
```
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Error: package or namespace load failed for ‘methods’ in dyn.load(file, DLLpath = DLLpath, ...):
 unable to load shared object '/home/enzocxt/.local/packages/R-3.4.4/library/methods/libs/methods.so':
  /home/enzocxt/.local/packages/R-3.4.4/library/methods/libs/methods.so: undefined symbol: Rf_allocS4Object

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Error: package or namespace load failed for ‘utils’ in dyn.load(file, DLLpath = DLLpath, ...):
 unable to load shared object '/home/enzocxt/.local/packages/R-3.4.4/library/utils/libs/utils.so':
  /home/enzocxt/.local/packages/R-3.4.4/library/utils/libs/utils.so: undefined symbol: R_NilValue

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Error: package or namespace load failed for ‘grDevices’ in dyn.load(file, DLLpath = DLLpath, ...):
 unable to load shared object '/home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so':
  /home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so: undefined symbol: R_NilValue

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Error: package or namespace load failed for ‘graphics’ in dyn.load(file, DLLpath = DLLpath, ...):
 unable to load shared object '/home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so':
  /home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so: undefined symbol: R_NilValue

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Error: package or namespace load failed for ‘stats’ in dyn.load(file, DLLpath = DLLpath, ...):
 unable to load shared object '/home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so':
  /home/enzocxt/.local/packages/R-3.4.4/library/grDevices/libs/grDevices.so: undefined symbol: R_NilValue

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: During startup - 
  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: Warning messages:

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 1: package "methods" in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 2: package ‘utils’ in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 3: package ‘grDevices’ in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 4: package ‘graphics’ in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 5: package ‘stats’ in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
/home/enzocxt/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/rinterface/__init__.py:146: RRuntimeWarning: 6: package ‘methods’ in options("defaultPackages") was not found 

  warnings.warn(x, RRuntimeWarning)
---------------------------------------------------------------------------
LookupError                               Traceback (most recent call last)
<ipython-input-1-fb23c6edefe4> in <module>()
----> 1 get_ipython().run_line_magic('load_ext', 'rpy2.ipython')

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/IPython/core/interactiveshell.py in run_line_magic(self, magic_name, line, _stack_depth)
   2129                 kwargs['local_ns'] = sys._getframe(stack_depth).f_locals
   2130             with self.builtin_trap:
-> 2131                 result = fn(*args,**kwargs)
   2132             return result
   2133 

<decorator-gen-65> in load_ext(self, module_str)

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/IPython/core/magic.py in <lambda>(f, *a, **k)
    185     # but it's overkill for just that one bit of state.
    186     def magic_deco(arg):
--> 187         call = lambda f, *a, **k: f(*a, **k)
    188 
    189         if callable(arg):

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/IPython/core/magics/extension.py in load_ext(self, module_str)
     31         if not module_str:
     32             raise UsageError('Missing module name.')
---> 33         res = self.shell.extension_manager.load_extension(module_str)
     34 
     35         if res == 'already loaded':

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/IPython/core/extensions.py in load_extension(self, module_str)
     83             if module_str not in sys.modules:
     84                 with prepended_to_syspath(self.ipython_extension_dir):
---> 85                     mod = import_module(module_str)
     86                     if mod.__file__.startswith(self.ipython_extension_dir):
     87                         print(("Loading extensions from {dir} is deprecated. "

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/__init__.py in import_module(name, package)
    124                 break
    125             level += 1
--> 126     return _bootstrap._gcd_import(name[level:], package, level)
    127 
    128 

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap.py in _gcd_import(name, package, level)

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap.py in _find_and_load(name, import_)

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap.py in _find_and_load_unlocked(name, import_)

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap.py in _load_unlocked(spec)

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap_external.py in exec_module(self, module)

~/Projects/VENV/PY3_VENV/lib/python3.6/importlib/_bootstrap.py in _call_with_frames_removed(f, *args, **kwds)

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/ipython/__init__.py in <module>()
----> 1 from .rmagic import load_ipython_extension

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/ipython/rmagic.py in <module>()
     52 
     53 import rpy2.rinterface as ri
---> 54 import rpy2.robjects as ro
     55 import rpy2.robjects.packages as rpacks
     56 from rpy2.robjects.conversion import (Converter,

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/robjects/__init__.py in <module>()
     17 import rpy2.rlike.container as rlc
     18 
---> 19 from rpy2.robjects.robject import RObjectMixin, RObject
     20 from rpy2.robjects.vectors import (BoolVector,
     21                                    IntVector,

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/robjects/robject.py in <module>()
     50 
     51 
---> 52 class RObjectMixin(object):
     53     """ Class to provide methods common to all RObject instances. """
     54 

~/Projects/VENV/PY3_VENV/lib/python3.6/site-packages/rpy2/robjects/robject.py in RObjectMixin()
     64     __rclass = rpy2.rinterface.baseenv.get("class")
     65     __rclass_set = rpy2.rinterface.baseenv.get("class<-")
---> 66     __show = rpy2.rinterface.baseenv.get("show")
     67 
     68     __slots = None

LookupError: 'show' not found


IRkernel::installspec()
```
