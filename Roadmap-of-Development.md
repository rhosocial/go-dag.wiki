# [v1.0.0](https://github.com/rhosocial/go-dag/releases/tag/v1.0.0), released at Feb. 19th, 2024

## [`simple.DAG`](workflow/simple)

- Workflow:
  - No limit to the complexity of a directed acyclic graph.
  - Single input and single output.
  - Canceled at any time during execution.
  - Shipped with any loggers.
- Transit:
  - TransitInterface: Allow custom transits.
  - Any inputs and outputs(except the initial input and final output).
  - The worker accepts the incoming context parameter and allows receiving `Done()` signal.
  - Any worker error will terminate the execution and notify all the loggers to record events, including `panic()` and recover from it.
- Logger:
  - LoggerInterface: Allow custom loggers.
  - Predefined four log levels.
  - Default logger: Log events are output to the standard output and standard error.
  - Error collector: Collect errors generated during workflow execution.

# v1.1.0 (TBD) released at late Aug., 2024

## [`simple.DAG`](workflow/simple)

No new features will be introduced, only bug and security fixes will be made.

## [`standard.DAG`](workflow/standard)

`standard.DAG` provides richer functionality than `simple.DAG` while still maintaining zero external dependencies.

`simple.DAG` is sufficient for most scenarios. Regardless, it is recommended that you start with `simple.DAG`.

Compared with `simple.DAG`, `standard.DAG` supports the following:

### Event

Events refer to a series of behaviors performed under specific conditions or time points during workflow execution.

For example, some actions need to be performed before and after the execution of the workflow, before and after the execution of a certain transit, and after an error is reported.

There are already several predefined event points in `simple.DAG`. Correspondingly, in `standard.DAG`, event points are more abundant.

Some features rely on event features, such as logs, progress tracking, error collection, etc. For details, please refer to the introduction of the corresponding features.

### Context

Context is used to represent the values, signals, etc. used to execute all methods of the context at one time.

Context parameters can be used to pass values. It can be accessed by any method, but it can only be read and added, not be modified and deleted.

### Transit

New features are mainly concentrated in `channel` and `worker`.