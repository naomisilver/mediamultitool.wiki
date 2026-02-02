> Information on detailed, platform specific Python/pip install instructions, will go here. As I daily Windows, I can only provide accurate instructions for that. In the meantime, check out <a href="https://www.python.org/downloads/">Python download page</a>, This <a href="https://www.reddit.com/r/MacOS/comments/1azfi6k/pythons_path_on_macos/">thread</a> on adding Python to your path on MacOS.

## This landing page is here to further assist the installation process. 

### Windows:
> If you haven't downloaded python 3.11.9 or greater, head <a href="https://www.python.org/downloads/">here</a>.

> Adding Python to your windows **PATH** requires administrator permissions.

To locate Python, you can type the following in powershell/command prompt:

```
python
```

```Py
>>> import sys, os
>>> os.path.dirname(sys.executable)
```

This will show the install location of python, take that path (or navigate to it to find a version >= 3.11.9) and type `Environment variables` into your windows search, open and hit `Environment variables` at the bottom. 

Double click the `Path` variable, hit new, and paste that path in there.

---

With this all done, you should now be able to run:
```
pip3 install git+https://github.com/naomisilver/mediamultitool.git@main
```
