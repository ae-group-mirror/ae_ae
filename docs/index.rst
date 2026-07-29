
..
    THIS FILE IS EXCLUSIVELY MAINTAINED by the project aedev.namespace_root_tpls v0.3.32

namespace portions documentation
################################

welcome to the documentation of the portions (modules and packages) of this freely extendable
**ae** namespace (:pep:`420`).


.. include:: features_and_examples.rst


code and maintenance guidelines
*******************************


portions code guidelines
========================

    * open source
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

a :pep:`420` namespace splits the codebase of a library or framework into
multiple project repositories, called portions (of the namespace).

.. hint::
    the `aedev` namespace is providing `the project-manager (pjm) tool to
    create and maintain namespace root and its portion projects
    <https://aedev.readthedocs.io/en/latest/man/project_manager.html>`__.

the id of a new namespace has to be available on `PyPI <pypi.org>`__.

the owner name of your namespace (group-name) has to be available on your
git repository server. it defaults to the namespace name plus the suffix ``'-group'``.


register a new namespace portion
================================

follow the steps underneath to add and register a new module portion onto
the **ae** namespace:

1. open a console window and change the current directory to the parent directory
   of your projects root folders.
2. choose a not-existing/unique name for the new portion
   (referred as `<portion-name>` in the next steps).
3. run ``pjm --namespace_name=ae --project_name=ae_<portion_name> new_module``
   to create a new project folder `ae_<portion-name>`,
   and to register the portion name within the namespace.
4. run ``cd ae_<portion-name>`` to change the current to the
   working tree root of the new portion project. within the project folder
   you will find the initial project files created from templates and a
   pre-configured git repository (with the remote already set and the initial
   files unstaged, to be extended, staged and finally committed).
5. optionally run `pyenv local venv_name <https://pypi.org/project/pyenv/>`__
   (or any other similar tool) to create/prepare a local virtual environment.
6. fans of TDD are then coding unit tests in the prepared test module
   `test_ae_<portion-name>.py`, situated within the
   `tests` sub-folder of your new code project folder.
7. extend the file <portion_name>.py situated in the `ae`
   sub-folder to implement the new portion.
8. run ``pjm check-integrity`` to run the linting and unit tests
   (if they fail go one or two steps back).
9. run ``pjm prepare``, then amend the commit message within the
   file `.commit_msg.txt` and run ``pjm commit``.

the registration of a new portion to the **ae** namespace has to
be done by a namespace maintainer. if you have a maintainer role in the
namespace owner group `ae-group` (at https://gitlab.com/ae-group) then you can push and
merge the new portion directly (running ``pjm push`` and ``pjm request``).
otherwise contact one of the maintainers to add it for you.

registered portions will automatically be included into the
`ae namespace documentation`, available at
`ReadTheDocs <https://ae.readthedocs.io>`__.



.. _ae-portions:

registered namespace package portions
*************************************

the following list contains all registered portions of the
**ae** namespace, plus additional modules
of each portion.


.. hint::
    a not on the ordering: portions with no dependencies are at the
    begin of the following list. the portions that are depending on
    other portions of the **ae** namespace
    are listed more to the end.


.. autosummary::
    :toctree: _autosummary
    :nosignatures:
    :exclude-members: get_txt, get_txt_

    ae.base
    ae.app_log
    ae.system
    ae.deep
    ae.django_utils
    ae.notify
    ae.valid
    ae.files
    ae.paths
    ae.cloud_storage
    ae.oaio_model
    ae.oaio_client
    ae.updater
    ae.core
    ae.dynamicod
    ae.i18n
    ae.literal
    ae.console
    ae.shell
    ae.managed_files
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
    ae.gui.app
    ae.gui.tours
    ae.gui.utils
    ae.kivy_glsl
    ae.kivy_dyn_chi
    ae.kivy_relief_canvas
    ae.kivy
    ae.kivy.apps
    ae.kivy.behaviors
    ae.kivy.i18n
    ae.kivy.tours
    ae.kivy.widgets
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
* ``ae`` namespace `projects <https://gitlab.com/ae-group>`__
  and `documentation <https://ae.readthedocs.io>`__
* ``aedev`` namespace `projects <https://gitlab.com/aedev-group>`__
  and `documentation <https://aedev.readthedocs.io>`__
