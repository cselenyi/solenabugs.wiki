# Wiki for solenabugs

When entering a new Solena bug/issue, do like this:
* assign at least 2 labels:
  1. `bug` to indicate it's a bug.
  2. `manager` to indicate it's an issue with Solena Manager GUI or functionality or `worker` to indicate it's an issue with the actual solena_worker_... doing the processing.
* assign a milestone, which helps to identify the version of Solena for the bug. This is `Pre-2019 solena workers` for anything up to start of 2019 and `solena_worker_...` (e.g. `solena_worker_201901221329`) for later versions. For bugs labelled as `worker` it should be easy to determine the matching worker version by the name seen in the Worker Output Window. For `manager` bugs you should specify the latest available `solena_worker_...` milestone at the time of creating the issue even if the worker you use in the actual study is perhaps older.

_Good luck, people!_