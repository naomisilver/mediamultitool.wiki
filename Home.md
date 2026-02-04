> Information on detailed, platform specific Python/pip install instructions, will go here. As I daily Windows, I can only provide accurate instructions for that. In the meantime, check out <a href="https://www.python.org/downloads/">Python download page</a>, and this <a href="https://www.reddit.com/r/MacOS/comments/1azfi6k/pythons_path_on_macos/">thread</a> on adding Python to your path on MacOS.

## Detailed installation instructions

### Windows:
> If you haven't downloaded python 3.11.9 or greater, head <a href="https://www.python.org/downloads/">here</a>.

> Adding `Python` and `git` to your windows **PATH** requires administrator permissions.

**Git**

You will need to add `git` to your windows **PATH**, if you have not done so already, you can download either <a href="https://git-scm.com/install/">`git`</a> or <a href="https://desktop.github.com/download/">GitHub Desktop</a> (git *should* be automatically added to your Windows **PATH**

For **GitHub Desktop**, it often is not automatically added. It's default install location is: `C:\Users\[user]\AppData\Local\GitHubDesktop\app-[ver number]\resources\app\git\cmd`. Take the path of `git.exe` and search for "Enviroment variables", open the top results, double click "Path", click "New" and paste the path to `git.exe` and click OK.

**Python**

To locate Python, you can type the following in powershell/command prompt:

```
python
```

```Py
>>> import sys, os
>>> os.path.dirname(sys.executable)
```

This will show the install location of python, take that path (or navigate to it to find a version >= 3.11.9). Take the path of the root directory of `python311 (or greater)` and search for "Enviroment variables", open the top results, double click "Path", click "New" and paste the path to `python311 (or greater)` and click OK.

Double click the `Path` variable, hit new, and paste that path in there.

---

With this all done, you should now be able to run:
```
pip3 install git+https://github.com/naomisilver/mediamultitool.git@main
```
