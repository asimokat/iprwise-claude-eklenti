# Eval cases

Test cases for the skills in this plugin. All names, numbers and tool answers are invented; `mocks/iprwise` stands in for the live service, so a run sends nothing to IPRwise.

Each run calls a model and counts against the account of the person who starts it: every case runs three times with the plugin and three times without it. Run the suite by hand before a release, never in CI:

    claude plugin eval . --no-publish --threshold 0.8 --max-cost-usd 20

One case only, one run, without the comparison:

    claude plugin eval . --case refusal-cn-15-days --runs 1 --ablation none --no-publish

Results go to `evals/results`, which git ignores. A new case needs `prompt.md`, at least one file under `graders`, and a mock for every tool its skill calls: a tool without a mock is missing in the run.
