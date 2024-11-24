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

# v1.1.0 (TBD) released at late Dec., 2024

## [`simple.DAG`](workflow/simple)

No new features will be introduced, only bug and security fixes will be made.

## [`standard.DAG`](workflow/standard)

`standard.DAG` provides richer functionality than `simple.DAG` while still maintaining zero external dependencies.

`simple.DAG` is sufficient for most scenarios. Regardless, it is recommended that you start with `simple.DAG`.

Compared with `simple.DAG`, `standard.DAG` supports the following:

* `Cache`: Package cache defines the cache interface and the simplest cache implementation.
* `Channel`: Package channel helps the workflow manage the transit channel.
* `Context`: Package context provides a flexible context implementation for managing cancellations, deadlines, and request-scoped values across Goroutines.
* `Logger`: Package logger provides an event subscriber and a basic log event.
* `Transit`: Package transit focuses on managing workflows with fixed start and end nodes, utilizing an Option pattern for graph initialization, in contrast to the channel package's emphasis on channel-based data flow within directed acyclic graphs.
* `Worker`: Package worker provides a robust and efficient worker pool implementation.
* `Workflow`: Package workflow implements a flexible workflow system based on directed acyclic graphs (DAGs).

The above code packages can be used separately (some code packages are referenced).