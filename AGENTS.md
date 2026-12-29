# norlab-shell-script-tools (N2ST)

## Description

N2ST is a library of shell script functions and a shell testing tool leveraging both bats-core
and docker. Its purpose is to speed up shell script development and improve code reliability.
Other repositories use it as a git submodule.

## Layout

- `src/function_library/` contains the function libraries, e.g. `general_utilities.bash`,
  `prompt_utilities.bash` and `docker_utilities.bash`.
- `src/utility_scripts/` contains stand-alone utility scripts.
- `import_norlab_shell_script_tools_lib.bash` imports the function libraries.
- `.env.n2st` defines the N2ST environment variables, e.g. `N2ST_PATH`. A script may use them
  for path management.
- `tests/` contains tests files: the bats unit-tests `test_*.bats` and the integration tests
  `test_*.bash`.
- `tests/bats_testing_tools/` contains the bats test runner and its Docker images.
- `tests/tests_template/` is the test directory template that a super project copies.
- `.junie/plans/` contains the plans and `.junie/ai_artifact/reports/` the reports.

## Terminology

- **N2ST**: _norlab-shell-script-tools_, i.e. the current repository.
- **NBS**: the `norlab-build-system` library.
- **Super project**: a repository that uses N2ST as a git submodule.

## Branches and commits

- Bleeding edge: `dev`
- Release: `main`

## YouTrack

- Project key: `NMO`
- Execution-start state: `In Progress`
- Review state: `To Review`

## How to run tests

This repository is N2ST itself: it has no `tests/run_bats_core_test_in_n2st.bash` and no
`tests/tests_bats/` directory. Run the bats tests from the repository root with its own runner:

```shell
# All bats unit tests (in a Docker container)
bash tests/bats_testing_tools/run_bats_tests_in_docker.bash tests
# One bats file
bash tests/bats_testing_tools/run_bats_tests_in_docker.bash tests/<bats-file-name>.bats
# Integration test
bash tests/test_execute_tests_template_script.bash
```

- Put a new bats file and a new integration test script `test_*.bash` in `tests/`.
