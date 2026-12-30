.. _NEWS:

News
####

See :gh:`pyEDAA.OutputFilter Release Pages <edaa-org/pyEDAA.OutputFilter/releases>` for detail release notes on every
release.


Version 0.19.0 (2026)
*********************

.. topic:: :gh:`v0.19.0 - unreleased <edaa-org/pyEDAA.OutputFilter/releases/v0.19.0>`

   .. rubric:: Changes

   * pyTooling 10.11 is required.
   * An unknown command prints an error message naming the known commands, and exits with code 2. Up to pyTooling 10.8,
     printing the message failed.

   .. rubric:: Documentation

   * The documentation is built with pyTooling.Sphinx 1.4 and its common style. The dependency tables read the license
     overrides shared by every repository.


Version 0.18.0 (2026)
*********************

.. topic:: :gh:`v0.18.0 - 03.12.2026 <edaa-org/pyEDAA.OutputFilter/releases/v0.18.0>`

   .. rubric:: Breaking Changes

   * ⚠️ ``pyEDAA.OutputFilter.CLI.Configuration.ConfigurationException`` is renamed to ``ConfigurationError``, without
     alias (#105).

   .. rubric:: Changes

   * pyTooling 10.3 is required (#133, #138); the documentation uses sphinx_design 0.8.
   * ⚠️ ``ConfigurationError`` derives from ``OutputFilterException`` and pyTooling's
     :exc:`~pyTooling.Exceptions.ConfigurationError`: ``except OutputFilterException`` still catches it (#105).

   .. rubric:: Bug Fixes

   * A ``synth_design`` log with non-default options, like ``-fsm_extraction one_hot``, failed with an empty
     ``ProcessorException``: Vivado reports these options as ``INFO`` messages before ``Starting synth_design``. They
     are messages of the command now (#136).
   * The Vivado processors' exceptions name the expected line and its line number, and quote the line found, instead
     of having no message.
   * ``Synth_Design.HasLatches``, ``HasBlackboxes``, ``Blackboxes`` and ``Cells`` raised :exc:`TypeError`: they indexed
     the list of found sections with a section class. ``HasLatches`` counts every latch primitive (``LD``, ``LDCE``,
     ``LDPE``, ...), not only ``LD`` (#114).
   * The configuration parser (``pyEDAA.OutputFilter.CLI.Configuration``) continued after a reported problem: a tool
     section, which isn't a dictionary, was parsed character by character or raised :exc:`TypeError`; a rule set's
     action, which isn't a string or is unknown, returned ``None``. It returns the default action now, like for other
     actions (#113).

   .. rubric:: Documentation

   * The documentation prolog relies on pyTooling.Sphinx 1.1 for docutils' substitutions like ``|rarr|`` (#135).
   * The warnings and critical warnings of the Vivado log parsers are documented: which parser reports which warning,
     and that a critical warning must be collected by a :class:`~pyTooling.Warning.WarningCollector` (#112).


Version 0.17.0 (2026)
*********************

.. topic:: :gh:`v0.17.0 - 30.10.2026 <edaa-org/pyEDAA.OutputFilter/releases/v0.17.0>`

   .. rubric:: Changes

   * pyTooling 10.1 is required; Python 3.11 to 3.15 are supported.
   * The program :program:`pyedaa-outputfilter` starts again; v0.16.0 failed at every invocation.
   * The CLI's headline is the class variable ``HEADLINE`` (was ``programTitle``).
   * Durations of the Vivado processors are pyTooling ``Duration`` objects instead of a ``float`` in seconds.
   * The copyright holder is *Electronic Design Automation Abstraction (EDA²)*.

   .. rubric:: Documentation

   * The documentation is built with pyTooling.Sphinx: dependency tables, and report pages per testsuite, source file
     and module.
