## K6 Metrics

*Metrics* measure how a system performs under test conditions. By default, k6 automatically collects built-in metrics. Besides built-ins, you can also make custom metrics.

Metrics fall into four broad types:

- *Counters* sum values.
- *Gauges* track the smallest, largest, and latest values.
- *Rates* track how frequently a non-zero value occurs.
- *Trends* calculate statistics for multiple values (like mean or mode).

## Built-in metrics

The *built-in* metrics output to stdout when you run the simplest possible k6 test

In that output, all the metrics that start with http, iteration, and vu are *built-in* metrics, which get written to stdout at the end of a test.

k6 always collects the following built-in metrics:

| METRIC NAME        | TYPE    | DESCRIPTION                                                  |
| :----------------- | :------ | :----------------------------------------------------------- |
| vus                | Gauge   | Current number of active virtual users                       |
| vus_max            | Gauge   | Max possible number of virtual users (VU resources are pre-allocated, ensuring performance will not be affected when scaling up the load level) |
| iterations         | Counter | The aggregate number of times the VUs executed the JS script (the default function). |
| iteration_duration | Trend   | The time it took to complete one full iteration, including time spent in setup and teardown. To calculate the duration of the iteration's function for the specific scenario, [try this workaround](https://k6.io/docs/using-k6/workaround-to-calculate-iteration_duration) |
| dropped_iterations | Counter | The number of iterations that weren't started due to lack of VUs (for the arrival-rate executors) or lack of time (expired maxDuration in the iteration-based executors). |
| data_received      | Counter | The amount of received data. [This example covers how to track data for an individual URL](https://k6.io/docs/examples/track-transmitted-data-per-url). |
| data_sent          | Counter | The amount of data sent. [Track data for an individual URL](https://k6.io/docs/examples/track-transmitted-data-per-url) to track data for an individual URL. |
| checks             | Rate    | The rate of successful checks.                               |

## HTTP-specific built-in metrics

These metrics are generated only when the test makes HTTP requests.



| METRIC NAME              | TYPE    | DESCRIPTION                                                  |
| :----------------------- | :------ | :----------------------------------------------------------- |
| http_reqs                | Counter | How many total HTTP requests k6 generated.                   |
| http_req_blocked         | Trend   | Time spent blocked (waiting for a free TCP connection slot) before initiating the request. float |
| http_req_connecting      | Trend   | Time spent establishing TCP connection to the remote host. float |
| http_req_tls_handshaking | Trend   | Time spent handshaking TLS session with remote host          |
| http_req_sending         | Trend   | Time spent sending data to the remote host. float            |
| http_req_waiting         | Trend   | Time spent waiting for response from remote host (a.k.a. “time to first byte”, or “TTFB”). float |
| http_req_receiving       | Trend   | Time spent receiving response data from the remote host. float |
| http_req_duration        | Trend   | Total time for the request. It's equal to http_req_sending + http_req_waiting + http_req_receiving (i.e. how long did the remote server take to process the request and respond, without the initial DNS lookup/connection times). float |
| http_req_failed          | Rate    | The rate of failed requests according to [setResponseCallback](https://k6.io/docs/javascript-api/k6-http/setresponsecallback). |
|                          |         |                                                              |

### Accessing HTTP timings from a script

To access the timing information from an individual HTTP request, the [Response.timings](https://k6.io/docs/javascript-api/k6-http/response) object provides the time spent on the various phases in ms:

- blocked: equals to http_req_blocked.
- connecting: equals to http_req_connecting.
- tls_handshaking: equals to http_req_tls_handshaking.
- sending: equals to http_req_sending.
- waiting: equals to http_req_waiting.
- receiving: equals to http_req_receiving.
- duration: equals to http_req_duration.

# Options reference

Options define test-run behavior. Most options can be passed in multiple places. If an option is defined in multiple places, k6 chooses the value from the highest [order of precedence](https://k6.io/docs/using-k6/k6-options/how-to#order-of-precedence).

## Quick reference of options

Each option has its own detailed reference in a separate section.

| OPTION                                                       | DESCRIPTION                                                  |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| [Address](https://k6.io/docs/using-k6/k6-options/reference#address) | Address of the REST API server                               |
| [Batch](https://k6.io/docs/using-k6/k6-options/reference#batch) | Max number of simultaneous connections of a http.batch() call |
| [Batch per host](https://k6.io/docs/using-k6/k6-options/reference#batch-per-host) | Max number of simultaneous connections of a http.batch() call for a host |
| [Blacklist IP](https://k6.io/docs/using-k6/k6-options/reference#blacklist-ip) | Blacklist IP ranges from being called                        |
| [Block hostnames](https://k6.io/docs/using-k6/k6-options/reference#block-hostnames) | Block any requests to specific hostnames                     |
| [Compatibility mode](https://k6.io/docs/using-k6/k6-options/reference#compatibility-mode) | Support running scripts with different ECMAScript modes      |
| [Config](https://k6.io/docs/using-k6/k6-options/reference#config) | Specify the config file in JSON format to read the options values |
| [Console output](https://k6.io/docs/using-k6/k6-options/reference#console-output) | Redirects logs logged by console methods to the provided output file |
| [Discard response bodies](https://k6.io/docs/using-k6/k6-options/reference#discard-response-bodies) | Specify whether response bodies should be discarded          |
| [DNS](https://k6.io/docs/using-k6/k6-options/reference#dns)  | Configure DNS resolution behavior                            |
| [Duration](https://k6.io/docs/using-k6/k6-options/reference#duration) | A string specifying the total duration of the test run; together with the [vus option](https://k6.io/docs/using-k6/k6-options/reference#vus), it's a shortcut for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [constant VUs executor](https://k6.io/docs/using-k6/scenarios/executors/constant-vus) |
| [Execution segment](https://k6.io/docs/using-k6/k6-options/reference#execution-segment) | Limit execution to a segment of the total test               |
| [Exit on running](https://k6.io/docs/using-k6/k6-options/reference#exit-on-running) | Exits when test reaches the running status                   |
| [Extension options](https://k6.io/docs/using-k6/k6-options/reference#extension-options) | An object used to set configuration options for third-party collectors |
| [Hosts](https://k6.io/docs/using-k6/k6-options/reference#hosts) | An object with overrides to DNS resolution                   |
| [HTTP debug](https://k6.io/docs/using-k6/k6-options/reference#http-debug) | Log all HTTP requests and responses                          |
| [Include system Env vars](https://k6.io/docs/using-k6/k6-options/reference#include-system-env-vars) | Pass the real system environment variables to the runtime    |
| [Insecure skip TLS verify](https://k6.io/docs/using-k6/k6-options/reference#insecure-skip-tls-verify) | A boolean specifying whether should ignore TLS verifications for VU connections |
| [Iterations](https://k6.io/docs/using-k6/k6-options/reference#iterations) | A number specifying a fixed number of iterations to execute of the script; together with the [vus option](https://k6.io/docs/using-k6/k6-options/reference#vus), it's a shortcut for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [shared iterations executor](https://k6.io/docs/using-k6/scenarios/executors/shared-iterations) |
| [Linger](https://k6.io/docs/using-k6/k6-options/reference#linger) | A boolean specifying whether k6 should linger around after test run completion |
| [Local IPs](https://k6.io/docs/using-k6/k6-options/reference#local-ips) | A list of local IPs, IP ranges, and CIDRs from which VUs will make requests |
| [Log output](https://k6.io/docs/using-k6/k6-options/reference#log-output) | Configuration about where logs from k6 should be send        |
| [LogFormat](https://k6.io/docs/using-k6/k6-options/reference#logformat) | Specify the format of the log output                         |
| [Max redirects](https://k6.io/docs/using-k6/k6-options/reference#max-redirects) | The maximum number of HTTP redirects that k6 will follow     |
| [Minimum iteration duration](https://k6.io/docs/using-k6/k6-options/reference#minimum-iteration-duration) | Specify the minimum duration for every single execution      |
| [No color](https://k6.io/docs/using-k6/k6-options/reference#no-color) | A boolean specifying whether colored output is disabled      |
| [No connection reuse](https://k6.io/docs/using-k6/k6-options/reference#no-connection-reuse) | A boolean specifying whether k6 should disable keep-alive connections |
| [No cookies reset](https://k6.io/docs/using-k6/k6-options/reference#no-cookies-reset) | This disables resetting the cookie jar after each VU iteration |
| [No summary](https://k6.io/docs/using-k6/k6-options/reference#no-summary) | disables the [end-of-test summary](https://k6.io/docs/results-output/end-of-test/) |
| [No setup](https://k6.io/docs/using-k6/k6-options/reference#no-setup) | A boolean specifying whether setup() function should be run  |
| [No teardown](https://k6.io/docs/using-k6/k6-options/reference#no-teardown) | A boolean specifying whether teardown() function should be run |
| [No thresholds](https://k6.io/docs/using-k6/k6-options/reference#no-thresholds) | Disables threshold execution                                 |
| [No usage report](https://k6.io/docs/using-k6/k6-options/reference#no-usage-report) | A boolean specifying whether k6 should send a usage report   |
| [No VU connection reuse](https://k6.io/docs/using-k6/k6-options/reference#no-vu-connection-reuse) | A boolean specifying whether k6 should reuse TCP connections |
| [Paused](https://k6.io/docs/using-k6/k6-options/reference#paused) | A boolean specifying whether the test should start in a paused state |
| [Quiet](https://k6.io/docs/using-k6/k6-options/reference#quiet) | A boolean specifying whether to show the progress update in the console or not |
| [Results output](https://k6.io/docs/using-k6/k6-options/reference#results-output) | Specify the results output                                   |
| [RPS](https://k6.io/docs/using-k6/k6-options/reference#rps)  | The maximum number of requests to make per second globally (discouraged, use [arrival-rate executors](https://k6.io/docs/using-k6/scenarios/arrival-rate) instead) |
| [Scenarios](https://k6.io/docs/using-k6/k6-options/reference#scenarios) | Define advanced execution scenarios                          |
| [Setup timeout](https://k6.io/docs/using-k6/k6-options/reference#setup-timeout) | Specify how long the setup() function is allow to run before it's terminated |
| [Show logs](https://k6.io/docs/using-k6/k6-options/reference#show-logs) | A boolean specifying whether the cloud logs are printed out to the terminal |
| [Stages](https://k6.io/docs/using-k6/k6-options/reference#stages) | A list of objects that specify the target number of VUs to ramp up or down; shortcut option for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [ramping VUs executor](https://k6.io/docs/using-k6/scenarios/executors/ramping-vus) |
| [Supply environment variable](https://k6.io/docs/using-k6/k6-options/reference#supply-environment-variables) | Add/override environment variable with VAR=value             |
| [System tags](https://k6.io/docs/using-k6/k6-options/reference#system-tags) | Specify which System Tags will be in the collected metrics   |
| [Summary export](https://k6.io/docs/using-k6/k6-options/reference#summary-export) | Output the [end-of-test summary](https://k6.io/docs/results-output/end-of-test) report to a JSON file (discouraged, use [handleSummary()](https://k6.io/docs/results-output/end-of-test/custom-summary) instead) |
| [Summary trend stats](https://k6.io/docs/using-k6/k6-options/reference#summary-trend-stats) | Define stats for trend metrics in the [end-of-test summary](https://k6.io/docs/results-output/end-of-test) |
| [Summary time unit](https://k6.io/docs/using-k6/k6-options/reference#summary-time-unit) | Time unit to be used for *all* time values in the [end-of-test summary](https://k6.io/docs/results-output/end-of-test) |
| [Tags](https://k6.io/docs/using-k6/k6-options/reference#tags) | Specify tags that should be set test-wide across all metrics |
| [Teardown timeout](https://k6.io/docs/using-k6/k6-options/reference#teardown-timeout) | Specify how long the teardown() function is allowed to run before it's terminated |
| [Thresholds](https://k6.io/docs/using-k6/k6-options/reference#thresholds) | Configure under what conditions a test is successful or not  |
| [Throw](https://k6.io/docs/using-k6/k6-options/reference#throw) | A boolean specifying whether to throw errors on failed HTTP requests |
| [TLS auth](https://k6.io/docs/using-k6/k6-options/reference#tls-auth) | A list of TLS client certificate configuration objects       |
| [TLS cipher suites](https://k6.io/docs/using-k6/k6-options/reference#tls-cipher-suites) | A list of cipher suites allowed to be used by in SSL/TLS interactions with a server |
| [TLS version](https://k6.io/docs/using-k6/k6-options/reference#tls-version) | String or object representing the only SSL/TLS version allowed |
| [User agent](https://k6.io/docs/using-k6/k6-options/reference#user-agent) | A string specifying the User-Agent header when sending HTTP requests |
| [Verbose](https://k6.io/docs/using-k6/k6-options/reference#verbose) | A boolean specifying whether verbose logging is enabled      |
| [VUs](https://k6.io/docs/using-k6/k6-options/reference#vus)  | A number specifying the number of VUs to run concurrently    |

## Duration

A string specifying the total duration a test run should be run for. During this time each VU will execute the script in a loop. Available in k6 run and k6 cloud commands.

Together with the [vus option](https://k6.io/docs/using-k6/k6-options/reference#vus), duration is a shortcut for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [constant VUs executor](https://k6.io/docs/using-k6/scenarios/executors/constant-vus).

| ENV         | CLI            | CODE / CONFIG FILE | DEFAULT |
| :---------- | :------------- | :----------------- | :------ |
| K6_DURATION | --duration, -d | duration           | null    |

## Iterations

An integer value, specifying the total number of iterations of the default function to execute in the test run, as opposed to specifying a duration of time during which the script would run in a loop. Available both in the k6 run and k6 cloud commands.

Together with the [vus option](https://k6.io/docs/using-k6/k6-options/reference#vus), iterations is a shortcut for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [shared iterations executor](https://k6.io/docs/using-k6/scenarios/executors/shared-iterations).

By default, the maximum duration of a shared-iterations scenario is 10 minutes. You can adjust that time via the maxDuration option of the scenario, or by also specifying the [duration global shortcut option](https://k6.io/docs/using-k6/k6-options/reference#duration).

**Note that iterations aren't fairly distributed with this option, and a VU that executes faster will complete more iterations than others.** Each VU will try to complete as many iterations as possible, ["stealing"](https://en.wikipedia.org/wiki/Work_stealing) them from the total number of iterations for the test. So, depending on iteration times, some VUs may complete more iterations than others. If you want guarantees that every VU will complete a specific, fixed number of iterations, [use the per-VU iterations executor](https://k6.io/docs/using-k6/scenarios/executors/per-vu-iterations).

| ENV           | CLI              | CODE / CONFIG FILE | DEFAULT |
| :------------ | :--------------- | :----------------- | :------ |
| K6_ITERATIONS | --iterations, -i | iterations         | 1       |



## No connection reuse

A boolean, true or false, specifying whether k6 should disable keep-alive connections. Available in k6 run and k6 cloud commands.

| ENV                    | CLI                   | CODE / CONFIG FILE | DEFAULT |
| :--------------------- | :-------------------- | :----------------- | :------ |
| K6_NO_CONNECTION_REUSE | --no-connection-reuse | noConnectionReuse  | false   |

## Scenarios

Define one or more execution patterns, with various VU and iteration scheduling settings, running different exported functions (besides default!), using different environment variables, tags, and more.

See the [Scenarios](https://k6.io/docs/using-k6/scenarios) article for details and more examples.

Available in k6 run and k6 cloud commands.

| ENV  | CLI  | CODE / CONFIG FILE | DEFAULT |
| :--- | :--- | :----------------- | :------ |
| N/A  | N/A  | scenarios          | null    |

## Stages

A list of VU { target: ..., duration: ... } objects that specify the target number of VUs to ramp up or down to for a specific period. Available in k6 run and k6 cloud commands.

It is a shortcut option for a single [scenario](https://k6.io/docs/using-k6/scenarios) with a [ramping VUs executor](https://k6.io/docs/using-k6/scenarios/executors/ramping-vus). If used together with the [VUs](https://k6.io/docs/using-k6/k6-options/reference#vus) option, the vus value is used as the startVUs option of the executor.

| ENV       | CLI                                                 | CODE / CONFIG FILE | DEFAULT                   |
| :-------- | :-------------------------------------------------- | :----------------- | :------------------------ |
| K6_STAGES | --stage <duration>:<target>, -s <duration>:<target> | stages             | Based on vus and duration |

## Throw

A boolean, true or false, specifying whether k6 should throw exceptions when certain errors occur, or if it should just log them with a warning. Behaviors that currently depend on this option:

- failed [HTTP requests](https://k6.io/docs/javascript-api/k6-http/)
- adding invalid values to [custom metrics](https://k6.io/docs/using-k6/metrics/#custom-metrics)
- setting invalid [per-VU metric tags](https://k6.io/docs/javascript-api/k6-execution/#tags)

Available in k6 run and k6 cloud commands.

| ENV      | CLI         | CODE / CONFIG FILE | DEFAULT |
| :------- | :---------- | :----------------- | :------ |
| K6_THROW | --throw, -w | throw              | false   |

## VUs

An integer value specifying the number of VUs to run concurrently, used together with the [iterations](https://k6.io/docs/using-k6/k6-options/reference#iterations) or [duration](https://k6.io/docs/using-k6/k6-options/reference#options) options. If you'd like more control look at the [stages](https://k6.io/docs/using-k6/k6-options/reference#stages) option or [scenarios](https://k6.io/docs/using-k6/scenarios).

Available in k6 run and k6 cloud commands.

| ENV    | CLI       | CODE / CONFIG FILE | DEFAULT |
| :----- | :-------- | :----------------- | :------ |
| K6_VUS | --vus, -u | vus                | 1       |

## Discard response bodies

Specify if response bodies should be discarded by changing the default value of [responseType](https://k6.io/docs/javascript-api/k6-http/params) to none for all HTTP requests. Highly recommended to be set to true and then only for the requests where the response body is needed for scripting to set [responseType](https://k6.io/docs/javascript-api/k6-http/params) to text or binary. Lessens the amount of memory required and the amount of GC - reducing the load on the testing machine, and probably producing more reliable test results.

| ENV                        | CLI                       | CODE / CONFIG FILE    | DEFAULT |
| :------------------------- | :------------------------ | :-------------------- | :------ |
| K6_DISCARD_RESPONSE_BODIES | --discard-response-bodies | discardResponseBodies | false   |

## Graceful stop

Prior to v0.27.0, k6 would interrupt any iterations in progress when the test duration was reached or when scaling down VUs with the stages option. In some cases this would lead to skewed metrics and unexpected test results. Starting with v0.27.0, this behavior can be controlled through the gracefulStop and gracefulRampDown options.



## References:

[Metrics (k6.io)](https://k6.io/docs/using-k6/metrics/)

[Options reference (k6.io)](https://k6.io/docs/using-k6/k6-options/reference/)

[Graceful stop (k6.io)](https://k6.io/docs/using-k6/scenarios/graceful-stop/)

[What is HTTP Keep Alive | Benefits of Connection Keep Alive | Imperva](https://www.imperva.com/learn/performance/http-keep-alive/)

