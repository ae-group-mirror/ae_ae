
..
    THIS FILE IS EXCLUSIVELY MAINTAINED by the project aedev.namespace_root_tpls v0.3.20

namespace portions documentation
################################

welcome to the documentation of the portions (app/service modules and sub-packages) of this freely extendable
ae namespace (:pep:`420`).


.. include:: features_and_examples.rst


code maintenance guidelines
***************************


portions code requirements
==========================

    * pure python
    * fully typed (:pep:`526`)
    * fully :ref:`documented <ae-portions>`
    * 100 % test coverage
    * multi thread save
    * code checks (using pylint and flake8)


design pattern and software principles
======================================

    * `DRY - don't repeat yourself <http://en.wikipedia.org/wiki/Don%27t_repeat_yourself>`__
    * `KIS - keep it simple <http://en.wikipedia.org/wiki/Keep_it_simple_stupid>`__


.. include:: ../CONTRIBUTING.rst


create new namespace
====================

a :pep:`420` namespace splits the codebase of a library or framework into multiple project repositories, called
portions (of the namespace).

.. hint::
    the `aedev` namespace is providing `the grm tool to create and maintain any namespace and its portions
    <https://aedev.readthedocs.io/en/latest/man/git_repo_manager.html>`__.

the id of a new namespace consists of letters only and has to be available on PYPI. the group-name name gets by default
generated from the namespace name plus the suffix ``'-group'``, so best choose an id that results in a group name that
is available on your repository server.


register a new namespace portion
================================

follow the steps underneath to add and register a new module as portion onto the `ae` namespace:

1. open a console window and change the current directory to the parent directory of your projects root folders.
2. choose a not-existing/unique name for the new portion (referred as `<portion-name>` in the next steps).
3. run ``grm --namespace=ae --project=<portion_name> new-module`` to register the portion
   name within the namespace, to create a new project folder `ae_<portion-name>` (providing
   initial project files created from templates) and to get a pre-configured git repository (with the remote
   already set and the initial files unstaged, to be extended, staged and finally committed).
4. run ``cd ae_<portion-name>`` to change the current to the working tree root
   of the new portion project.
5. run `pyenv local venv_name <https://pypi.org/project/pyenv/>`__ (or any other similar tool) to
   create/prepare a local virtual environment.
6. fans of TDD are then coding unit tests in the prepared test module `test_ae_<portion-name>.py`,
   situated within the `tests` sub-folder of your new code project folder.
7. extend the file <portion_name>.py situated in the `ae` sub-folder to implement the new portion.
8. run ``grm check-integrity`` to run the linting and unit tests (if they fail go one or two steps back).
9. run ``grm prepare``, then amend the commit message within the file `.commit_msg.txt`,
   then run ``grm commit`` and ``grm push`` to commit and upload your new portion to your personal
   forked repository onto the origin remote server, and finally run ``grm request`` to request the merge/pull into
   the fork/upstream repository of the user/group `ae-group` (at https://gitlab.com/ae-group).

the registration of a new portion to the ae namespace has to be done by a namespace maintainer.

registered portions will automatically be included into the `ae namespace documentation`, available at
`ReadTheDocs <https://ae.readthedocs.io>`__.



.. _ae-portions:

registered namespace package portions
*************************************

the following list contains all registered portions of the ae namespace, plus additional modules of each
portion.


.. hint::
    a not on the ordering: portions with no dependencies are at the begin of the following list.
    the portions that are depending on other portions of the ae namespace
    are listed more to the end.


.. autosummary::
    :toctree: _autosummary
    :nosignatures:

    ae.base
    ae.deep
    ae.django_utils
    ae.notify
    ae.valid
    ae.files
    ae.paths
    ae.cloud_storage
    ae.oaio_model
    ae.oaio_client
    ae.core
    ae.dynamicod
    ae.i18n
    ae.parse_date
    ae.literal
    ae.updater
    ae.console
    ae.shell
    ae.templates
    ae.dev_ops
    ae.pythonanywhere
    ae.lockname
    ae.progress
    ae.sys_core
    ae.sys_data
    ae.sys_core_sh
    ae.sys_data_sh
    ae.db_core
    ae.db_ora
    ae.db_pg
    ae.transfer_service
    ae.sideloading_server
    ae.gui
    ae.gui.utils
    ae.gui.tours
    ae.gui.app
    ae.kivy_glsl
    ae.kivy_dyn_chi
    ae.kivy_relief_canvas
    ae.kivy
    ae.kivy.widgets
    ae.kivy.tours
    ae.kivy.apps
    ae.kivy.behaviors
    ae.kivy.i18n
    ae.kivy_auto_width
    ae.kivy_file_chooser
    ae.kivy_iterable_displayer
    ae.kivy_qr_displayer
    ae.kivy_sideloading
    ae.kivy_user_prefs
    ae.lisz_app_data
    ae.enaml_app
    ae.enaml_app.functions





indices and tables
******************

* `portion repositories at gitlab.com <https://gitlab.com/ae-group>`__
* :ref:`genindex`
* :ref:`modindex`
* ``ae`` namespace `projects <https://gitlab.com/ae-group>`__ and `documentation <https://ae.readthedocs.io>`__
* ``aedev`` namespace `projects <https://gitlab.com/aedev-group>`__ and `documentation <https://aedev.readthedocs.io>`__
