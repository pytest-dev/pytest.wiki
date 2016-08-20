# pytest 3.0 was released August 19, 2016

try it out:

    pip install -U pytest
    pytest  # Yes - that's no typo #dropthedot :)

See what else is new here: http://blog.pytest.org

## Old checklist (for posterity)

- [X] ``--setup-show``,``--setup-only``, ``--setup-plan`` options
- [X] reporting hooks for fixture setup/teardown (Steffen, Danielle)
- [X] new main entry point pytest (and py.test)
- [X] remove ``py.test-X*`` entrypoints
- [X] display pytest warnings by default
- [X] remove all deprecated command line options for 3.0 (Farmer)
- [X] merged fixtures becomes a doc draft (Raphael, Holger)
- [X] introduce deprecation docs based on lightning talk (Oliver)
- [X] new option ``--override-ini|-o ININAME=INIVALUE`` to overrides ini values from the command line
      so that one can do e.g. ``-o xfail_strict=True``.  We don't change the default (Omar, Ted, Daniel)
- [X] issue deprecation warning for yielding test functions (bruno)
- [X] issue deprecation warning `pytest_funcarg_` fixtures (bruno) ([#1684](https://github.com/pytest-dev/pytest/issues/1684))
- [x] remove reinterpret assert (Floris)
- [X] Issues and PRs for the 3.0 milestone: https://github.com/pytest-dev/pytest/milestone/2  (42 currently!)

## Posptoned to 3.1

- [ ] doc restructuring
- [ ] fixture conftest sharing / fixture namespace control, draft/suggestion document
- [ ] invocation-scope: e.g. monkeypatch and mocker would be useable
      from any scope. Pulled back right before 3.0 due to introducing some subtle regressions.
