**Translators:**  Please consult the ["Translations" page of the SecureDrop documentation.][securedrop-translations] for specific instructions.  This page gives a technical overview of how the SecureDrop Client is internationalized, localized, and translated.

---

*Read the following workflow diagram from the bottom-right corner up, in order of the numbered steps.  Dashed lines indicate manual actions.  Solid lines indicate automated actions.*

[![Flowchart of the SecureDrop Client translation workflow.](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggQlRcblxuc3ViZ3JhcGggbG9jYWxseVxuZGV2ZWxvcGVycygoXCJ5b3VyPGJyPndvcmtpbmc8YnI-Y29weVwiKSlcbm1ha2UtdXBkYXRlW1wibWFrZSBleHRyYWN0LXN0cmluZ3M8YnI-KG9yIHZpYSBHaXQgcHJlLWNvbW1pdCBob29rKVwiXVxuZW5kXG5cbnN1YmdyYXBoIENpcmNsZUNJXG5tYWtlLWNoZWNrW1wibWFrZSBjaGVjay1zdHJpbmdzXCJdXG5lbmRcblxuV2VibGF0ZSgoV2VibGF0ZSkpXG50cmFuc2xhdG9yc1t0cmFuc2xhdG9yc11cblxuZGV2ZWxvcGVycyAtLlwiMS5cIi4tPiBtYWtlLXVwZGF0ZVxubWFrZS11cGRhdGUgLS5cIjIuIGdpdCBjb21taXRcIi4tPiBkZXZlbG9wZXJzXG5kZXZlbG9wZXJzIC0uXCIzLiBnaXQgcHVzaFwiLi0-IFBSXG5QUiAtLVwiNC5cIi0tPiBtYWtlLWNoZWNrXG5tYWtlLWNoZWNrIC0tXCI1LiBpZiAkPyA9PSAwXCItLT4gUFJcblBSIC0uXCI2LiBvbmNlIG1haW50YWluZXIgYXBwcm92ZXNcIi4tPiBtYWluXG5tYWluIC0tXCI3LiBwdWxsICh0cmlnZ2VyZWQgYnkgd2ViIGhvb2spXCItLT4gV2VibGF0ZVxuV2VibGF0ZSAtLTguIG5vdGlmaWNhdGlvbi0tPiB0cmFuc2xhdG9yc1xudHJhbnNsYXRvcnMgLS05LiB0cmFuc2xhdGUtLT4gV2VibGF0ZVxuV2VibGF0ZSAtLVwiMTAuIHB1c2g8YnI-KGluY2x1ZGluZyB1cHN0cmVhbTxicj5jb21taXRzIGZyb20gc3RlcCA1KVwiLS0-IFdlYmxhdGVNYWluXG5XZWJsYXRlTWFpbiAtLTExLiBQUiAtLT4gbWFpblxuXG5zdWJncmFwaCBHaXRIdWJcbnN1YmdyYXBoIGZyZWVkb21vZnByZXNzL3NlY3VyZWRyb3AtY2xpZW50XG5tYWluW1wibWFpblwiXVxuUFI-XCJicmFuY2gvUFJcIl1cbmVuZFxuXG5zdWJncmFwaCB3ZWJsYXRlLWZwZi9zZWN1cmVkcm9wLWNsaWVudFxuV2VibGF0ZU1haW5bd2VibGF0ZS1zZWN1cmVkcm9wLXNlY3VyZWRyb3AtY2xpZW50XVxuZW5kXG5cbmVuZCIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggQlRcblxuc3ViZ3JhcGggbG9jYWxseVxuZGV2ZWxvcGVycygoXCJ5b3VyPGJyPndvcmtpbmc8YnI-Y29weVwiKSlcbm1ha2UtdXBkYXRlW1wibWFrZSBleHRyYWN0LXN0cmluZ3M8YnI-KG9yIHZpYSBHaXQgcHJlLWNvbW1pdCBob29rKVwiXVxuZW5kXG5cbnN1YmdyYXBoIENpcmNsZUNJXG5tYWtlLWNoZWNrW1wibWFrZSBjaGVjay1zdHJpbmdzXCJdXG5lbmRcblxuV2VibGF0ZSgoV2VibGF0ZSkpXG50cmFuc2xhdG9yc1t0cmFuc2xhdG9yc11cblxuZGV2ZWxvcGVycyAtLlwiMS5cIi4tPiBtYWtlLXVwZGF0ZVxubWFrZS11cGRhdGUgLS5cIjIuIGdpdCBjb21taXRcIi4tPiBkZXZlbG9wZXJzXG5kZXZlbG9wZXJzIC0uXCIzLiBnaXQgcHVzaFwiLi0-IFBSXG5QUiAtLVwiNC5cIi0tPiBtYWtlLWNoZWNrXG5tYWtlLWNoZWNrIC0tXCI1LiBpZiAkPyA9PSAwXCItLT4gUFJcblBSIC0uXCI2LiBvbmNlIG1haW50YWluZXIgYXBwcm92ZXNcIi4tPiBtYWluXG5tYWluIC0tXCI3LiBwdWxsICh0cmlnZ2VyZWQgYnkgd2ViIGhvb2spXCItLT4gV2VibGF0ZVxuV2VibGF0ZSAtLTguIG5vdGlmaWNhdGlvbi0tPiB0cmFuc2xhdG9yc1xudHJhbnNsYXRvcnMgLS05LiB0cmFuc2xhdGUtLT4gV2VibGF0ZVxuV2VibGF0ZSAtLVwiMTAuIHB1c2g8YnI-KGluY2x1ZGluZyB1cHN0cmVhbTxicj5jb21taXRzIGZyb20gc3RlcCA1KVwiLS0-IFdlYmxhdGVNYWluXG5XZWJsYXRlTWFpbiAtLTExLiBQUiAtLT4gbWFpblxuXG5zdWJncmFwaCBHaXRIdWJcbnN1YmdyYXBoIGZyZWVkb21vZnByZXNzL3NlY3VyZWRyb3AtY2xpZW50XG5tYWluW1wibWFpblwiXVxuUFI-XCJicmFuY2gvUFJcIl1cbmVuZFxuXG5zdWJncmFwaCB3ZWJsYXRlLWZwZi9zZWN1cmVkcm9wLWNsaWVudFxuV2VibGF0ZU1haW5bd2VibGF0ZS1zZWN1cmVkcm9wLXNlY3VyZWRyb3AtY2xpZW50XVxuZW5kXG5cbmVuZCIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9)


## Tutorial for developers

Let's say you've made the following string change in the Client's
Python source code:

```sh-session
$ git diff
diff --git a/securedrop_client/app.py b/securedrop_client/app.py
index 6b95eda..13ee15d 100644
--- a/securedrop_client/app.py
+++ b/securedrop_client/app.py
@@ -175,7 +175,7 @@ def prevent_second_instance(app: QApplication, unique_name: str) -> None:
         if e.errno == ALREADY_BOUND_ERRNO:
             err_dialog = QMessageBox()
             err_dialog.setText(
-                _("{application_name} is already running").format(
+                _("{application_name} is already running!").format(
                     application_name=app.applicationName()
                 )
             )
```

When you go to commit, you'll receive the following error:

```sh-session
$ git commit --all --message "changes a string"
[...]
writing PO template file to securedrop_client/locale/messages.pot
Translation catalog is out of date. Please run "make extract-strings" and commit the changes.
make: *** [check-strings] Error 1
```

**NB.**  If you *don't* receive this error above locally, run `make
hooks`.  (Otherwise, you *will* receive this error when your branch
fails linting in CI.)

As prompted, run `make extract-strings` and try again:

```sh-session
$ make extract-strings
[...]
writing PO template file to securedrop_client/locale/messages.pot
$ git diff
diff --git a/securedrop_client/app.py b/securedrop_client/app.py
index 6b95eda..13ee15d 100644
--- a/securedrop_client/app.py
+++ b/securedrop_client/app.py
@@ -175,7 +175,7 @@ def prevent_second_instance(app: QApplication, unique_name: str) -> None:
         if e.errno == ALREADY_BOUND_ERRNO:
             err_dialog = QMessageBox()
             err_dialog.setText(
-                _("{application_name} is already running").format(
+                _("{application_name} is already running!").format(
                     application_name=app.applicationName()
                 )
             )
diff --git a/securedrop_client/locale/messages.pot b/securedrop_client/locale/messages.pot
index 51c95cc..524cdde 100644
--- a/securedrop_client/locale/messages.pot
+++ b/securedrop_client/locale/messages.pot
@@ -16,7 +16,7 @@ msgstr ""
 "Content-Transfer-Encoding: 8bit\n"
 "Generated-By: Babel 2.9.1\n"
 
-msgid "{application_name} is already running"
+msgid "{application_name} is already running!"
 msgstr ""
 
 msgid "The SecureDrop server cannot be reached. Trying to reconnect..."
$ git commit --all --message "changes a string"
[i18n 3637b3d] changes a string
 2 files changed, 2 insertions(+), 2 deletions(-)
```

This check is also performed during linting in CI.  When you open
a pull request for your branch, a maintainer will review your string
changes for their translation impact.


## Overview

The SecureDrop Client is piloting a [continuous translation
workflow](https://docs.weblate.org/en/latest/admin/continuous.html) that
differs from [that of the SecureDrop
Server](https://docs.securedrop.org/en/stable/development/i18n.html):

| Step | SecureDrop | SecureDrop Client |
| --- | --- | --- |
| 1. **Extract strings from `.py` source code → `.pot` catalog template** | [manual via `i18n_tool.py` during release][securedrop-update-strings] | [`make extract-strings`][Makefile] (enforced by [pre-commit hook][pre-commit] and CI) |
| 2. **Merge `.pot` catalog template → `.po` catalogs** | [manual via `i18n_tool.py` during release][securedrop-update-strings] | [Weblate add-on](https://docs.weblate.org/en/weblate-4.6/admin/addons.html#addon-weblate-gettext-msgmerge) |
| 3. **Compile `.po` catalogs → `.mo` machine objects** | [builder playbook via `i18n_tool.py` during release][securedrop-compile-mo] ([`dev-deps` during development][securedrop-dev-deps]) | [Weblate add-on](https://docs.weblate.org/en/weblate-4.6/admin/addons.html#addon-weblate-gettext-mo) |

In this workflow, each party's localization responsibilities are
simplified:

1. **Developers** must use `make extract-strings` to keep the
   [catalog template][messages.pot] up to date with changes they've
   made to UI strings in the Python source code.  Developers are
   encouraged to commit `make extract-strings` changes *along with*
   the source-code changes that caused them, for a cleaner Git history
   to review and (if necessary) `blame` and `revert`.

    * CI will enforce this requirement via `make check-strings` on
      branches pushed to this repository.  Like the other linters,
      this check must pass for a pull request to be approved for
      merge into `main`.

    * Developers can run `make check-strings` locally or have it
      run automatically on every commit by running `make hooks`.
      (`make hooks` is included in `make venv` and `make venv-mac`
      as of [#1348][1348].)

2. **Maintainers** should keep in mind that pull requests they
   review will include changes to the [catalog template][messages.pot]
   for any strings changed in the source code.  They should consider
   the impact and timing of these changes on translators---just as
   they consider the impact and timing of code changes on other
   developers---as part of their review of a pull request prior to
   approving it for merge into `main` and thereby into Weblate.

3. **Translators** can always see the latest strings available to
   translate in [Weblate][weblate].  They can translate new and
   changed strings continuously, as development progresses, and
   they can give feedback on strings well in advance of the release
   period.

3. **Release and localization managers** do not need to do anything special
   outside of [preflight testing][preflight]!  As summarized above, developers are
   responsible for keeping strings up to date; Weblate is responsible for
   keeping the per-language editable `.po` catalogs and loadable `.mo` machine
   objects up to date.

4. **The Client** at startup attempts to load the `.mo` machine object
   corresponding to the value of `$LANG` in the environment and, if successful,
   displays those strings in the GUI.  If `$LANG` is unset, or if there is no
   corresponding `.mo` machine object providing a translation, the application
   falls back to the English source strings.

   Note that this implementation is much simpler than that of the SecureDrop
   Server.  As a Web application, the Server must (a) let each user change their
   preferred language across requests but (b) persist that preference during a
   session.  By contrast, the SecureDrop Client need only load and use the
   translation specified in `$LANG`.

[1348]: https://github.com/freedomofpress/securedrop-client/pull/1348
[Makefile]: https://github.com/freedomofpress/securedrop-client/blob/main/Makefile
[messages.pot]: https://github.com/freedomofpress/securedrop-client/blob/main/securedrop_client/locale/messages.pot
[pre-commit]: https://github.com/freedomofpress/securedrop-client/blob/main/.githooks/pre-commit
[preflight]: https://github.com/freedomofpress/securedrop-client/blob/main/.github/ISSUE_TEMPLATE/release.md
[weblate]: https://weblate.securedrop.org/projects/securedrop/securedrop-client/

[securedrop-dev-deps]: https://github.com/freedomofpress/securedrop/blob/717dc6983e2475086f30aa016bcde496aa8bfefd/securedrop/bin/dev-deps#L112-L113
[securedrop-compile-mo]: https://github.com/freedomofpress/securedrop/blob/develop/install_files/ansible-base/roles/build-securedrop-app-code-deb-pkg/tasks/translations.yml
[securedrop-translations]: https://docs.securedrop.org/en/stable/development/translations.html
[securedrop-update-strings]: https://docs.securedrop.org/en/stable/development/i18n.html?highlight=screenshots#update-strings-to-be-translated