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