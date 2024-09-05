The SecureDrop Client responds to the following keyboard shortcuts:

| Where | When | What | How |
| --- | --- | --- | --- |
| Application-wide | Always | **Quit** | [`QKeySequence.Quit`](https://doc.qt.io/qtforpython-5/PySide2/QtGui/QKeySequence.html) (system-dependent) |
| Source conversation | Source is selected | **Download all submissions** | <kbd>Ctrl</kbd> + <kbd>D</kbd>
| Source conversation | Reply widget has focus | **Send** | <kbd>Ctrl</kbd> + <kbd>Return</kbd>

These are easily auditable via GitHub code search, e.g.:

https://github.com/search?q=repo%3Afreedomofpress%2Fsecuredrop-client+setShortcut&type=code

In the future, we might want to consider some form of linting to detect accidental `setShortcut()` collisions.