This is a step-by-step guide to contributing to PDDLSIM, taking you from an idea, to actual, merged code. We're glad you're considering contribution! Every contribution, no matter how small, helps. In order to make our job easier in reviewing your contributions, please make sure to follow the steps below carefully.

## Step 1: Review existing issues and pull requests

There is a possibility that someone else is already working on something similar to your idea for contribution, or that your idea is for some reason or another, unneccessary. A good way to check this, is by looking at the [issue tracker](https://github.com/galk-research/pddlsim/issues) and existing [pull requests](https://github.com/galk-research/pddlsim/pulls). This will also give you an idea of what other people are currently working on, and what initiatives are currently taking place, possibly even affecting your contribution idea. Furthermore, if another person is already working on your idea for contribution, you could try and aid them, bringing the idea closer to reality.

Once you are sure the best course of action is to continue contributing yourself, see the next step.

### Limit your scope

Try to keep every single contribution you make, limited in scope, instead of addressing multiple issues in one contribution. This makes contributions smaller, and therefore easier to review, and also means other contributors have less changes to react to, when contributions are merged.

Naturally, it may therefore be a good idea to split your contributions into multiple [pull requests](#final-step-submit-pull-request).

## Step 2: Understand PDDLSIM's architecture

Depending on your contribution, this step may not be neccessary, but in general, for complex contributions, a good understanding of PDDLSIM's architecture is key. You can learn more about PDDLSIM's architecture on the [Architecture](Architecture) page. If you need any help, feel free to ask on the [Discussions](https://github.com/galk-research/pddlsim/discussions) page.

## Step 3: Fork and clone PDDLSIM

To continue, you will need to fork PDDLSIM on your account, by going to [this page](https://github.com/galk-research/pddlsim/fork). Once that is done, clone your newly created repository to work on it locally.

## Step 4: Setup a development environment

The rest of the steps here will assume you have a proper Python development environment setup. This will allow you to run tests, work on the code effectively in your code editor of choice, etc. See [Development Setup](Development-Setup) for information on setting up a development environment. 

## Step 5: Run benchmarks once

Before you switch to a development branch, as described below, first run the following command:

```bash
pytest --benchmark-only
```

This will create a benchmark baseline, so that you can benchmark the codebase again once you finish making your changes, to make sure performance hasn't degraded. Degraded performance isn't neccessarily a blocker, but it should still be considered.

## Step 6: Create a new development branch

To make developing on the project simpler and more coherent, create a new branch to work on your changes in. You can do this using `git` like so:

```bash
git checkout -b <BRANCH_NAME>
```

where `<BRANCH_NAME>` is the name of the branch to create. This command will create a new branch called `<BRANCH_NAME>`, and switch the worktree to it. It is good practice to name your branch based on your contribution idea, instead of giving it a meaningless name.

## Step 7: Make your changes

Now, make your changes as you would do in any other project using Git. Commit often, and make commits that are as explained in [Limit your scope](#limit-your-scope), limited in scope, and "small". This doesn't mean the final contribution needs to be "small" per se, but that every single commit should be responsible for a clear, understandable change. You should ideally also name your commits meaningfully.

This process again makes code reviews easier, makes it easier to split contributions (as explained in [Limit your scope](#limit-your-scope)), easier to locate bugs or other issues, etc.

## Step 8: Test your changes

After making your changes, it is important to make sure the new codebase still works as intended. This means two things:

1. Existing tests should not fail.
2. If any new APIs were added to the codebase, they should assuredly work as intended.

To ensure this, if any new APIs were added, make sure to add appropriate tests to the `tests/` directory. Unit tests are the most important kind of test to add, but for some APIs, integration tests will also make sense. Note that:

- Unit tests should be located in the `tests/unit` folder, either in their own file, or in an existing file, depending on the scope and location of the API to test.
- Integration tests should be located in the `tests/integration` folder, such that each test is in its own file.

Alongside regular tests, PDDLSIM uses [`pytest-benchmark`](https://pytest-benchmark.readthedocs.io/) to run benchmarks, ensuring updates to the codebase don't cause performance degredation. These benchmarks should be located in `tests/benches`, and like unit tests, the choice of creating a new file for the benchmarks, or putting them under an existing file, will depend heavily on the scope and location of the API to be benchmarked.

To create `pytest-benchmark` benchmarks, see [this page](https://pytest-benchmark.readthedocs.io/en/latest/usage.html).

### Running the tests/benchmarks

Once you have finished writing your tests and benchmarks, first, run all of the tests with:

```bash
pytest
```

Then, run all benchmarks using:

```bash
pytest --benchmark-only
```

> [!NOTE]
> This command will default to comparing against the previous benchmark run, which you should have run before, as described in [Step 5](#step-5-run-benchmarks-once).

If you need to, you can also run `pytest` custom arguments. Note however that PDDLSIM has some default CLI parameters applied, to make command simpler. You can find these in the root `pyproject.toml` file, under the `[tool.pytest.ini_options]` table.

## Step 9: Document your changes

Before submitting your contribution for review via a pull request, it is important to document them. For any new, public items you've added, make sure to add PEP-compliant docstrings. If adding features requiring a highly complicated implementation, consider also writing a page about your feature implementation in the wiki, such as the [ASP Based Successor Generation](ASP-Based-Successor-Generation) page. If adding novel PDDL features, consider adding a page to the wiki in the `Usage/PDDL Extensions` folder. If you intend to add a page to the wiki, do read the [Writing The Wiki](Writing-The-Wiki) page.

## Final step: Submit pull request

You are now ready to submit a pull request for your contribution, so that it can be reviewed, and hopefully merged into the repository. First, push your local changes to your PDDLSIM fork. Then, go to [this page](https://github.com/galk-research/pddlsim/compare) to create the pull request, by setting the "compare" part, right of the arrow, to your fork's *development* branch, and then clicking "Create pull request". Once clicked, fill out the pull request's title descriptively, based on your contribution, and fill the description of the pull request based on the format there.

Once you are done, simply click "Create pull request", and you're done! Your pull request will now be reviewed. In many cases, after submitting a contribution, it may require some changes. In these cases, you will be notified by the contributor assigned to your pull request, and will need to change your code. In this case, go back to [Step 7](#step-7-make-your-changes). Once you test your changes again, no need to open a pull request again. Simply push the changes to your PDDLSIM fork.

Eventually, your pull request will most likely be accepted. With this, your contribution is merged, and your work is done! Thank you for taking your time to improve PDDLSIM!