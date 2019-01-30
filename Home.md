# Wiki for solenabugs

1. When entering a new Solena bug/issue, do like this:
* Give the topic of your issue a clear and for others findable name, explain the issue as specifically as possible, write what solutions you have already tried, and add a screenshot of the error.
* Assign at least 2 labels:
  1. `bug` to indicate it's a bug.
  2. `manager` to indicate it's an issue with Solena Manager GUI or functionality or `worker` to indicate it's an issue with the actual solena_worker_... doing the processing.
* Assign a milestone, which helps to identify the version of Solena for the bug. This is `Pre-2019 solena workers` for anything up to start of 2019 and `solena_worker_...` (e.g. `solena_worker_201901221329`) for later versions. For bugs labelled as `worker` it should be easy to determine the matching worker version by the name seen in the Worker Output Window. For `manager` bugs you should specify the latest available `solena_worker_...` milestone at the time of creating the issue even if the worker you use in the actual study is perhaps older.

2. If the issue has been posted before but the solution doesn't work, reopen the issue and post your problem in that same thread.

3. And of course, if you have the solution for an issue someone posted, feel free to post the solution.


_Good luck, people!_