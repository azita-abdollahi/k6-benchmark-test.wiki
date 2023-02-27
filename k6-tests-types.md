`spike test`:

​	Spike testing is a variation of stress testing instead of increasing the load gradually, it spikes to extreme load over a    	very short period of time.

​	The purpose of this type of load test, is to validate the system under extreme increments and decrements in traffic 	  	over a very short time. The main purpose is to evaluate the behavior of the system to determine recovery time.

​	Running this type of load test, will:

- determine how your system will perform under a sudden spikes of traffic,
- determine if your system will recover.

`smoke test`:

​	Assume you order a book from Amazon. The moment you receive the parcel, the first thing you do is to check that the  	parcel is addressed to you, and then make sure parcel is intact and not torn.

​	Next, you open the parcel and see the book is what you ordered and also make sure it is new, not old.

​	You flip through the pages to make sure everything is good. Right? Well, you just completed your smoke testing 	on  	the parcel.

​	So the same lines when you have a software product or mobile app, you do a round of basic checks to make sure that   	the **software or app** is ready for testing. This kind of testing which is done to make sure that the build is stable   	 	 	enough to undergo regression and [functional testing](https://www.testbytes.net/blog/functional-testing-7-best-practices/) is called Smoke Testing.

​	Smoke test is a regular load test, configured for minimal load. You want to run a smoke test as a sanity check every     	time you write a new script or modify an existing script.

​	You want to run a smoke test to:

​		1. Verify that your test script doesn't have errors.

​		2. Verify that your system doesn't throw any errors when under minimal load.

`soak test`:

​	The purpose of this type of load test, is to validate the system under long-time overload.

​	Running this type of load test, will:

- verify that your system doesn’t suffer from bugs or memory leaks,
- make sure, that your database works under high overload,
- make sure, that your logs works under high overload,
- make sure, that external services you depend on, doesn’t stop under high overload.

​	To run them:

- determine the maximum number of users your system can handle,
- get the 80% of that value,
- run the test in three stages: ramp, stay and cooldown.

`load test`:

​	Load Testing is primarily concerned with assessing the current performance of your system in terms of concurrent   	 	users or requests per second.

​	When you want to understand if your system is meeting the performance goals, this is the type of test you'll run.

`stress test`:

​	Stress testing is one of the many different types of load testing.

​	While [load testing](https://k6.io/docs/test-types/load-testing) is primarily concerned with assessing the systems performance, the purpose of stress testing is to  	assess the availability and stability of the system under heavy load.

​	Stress Testing is a type of load testing used to determine the limits of the system. The purpose of this test is to verify  	the stability and reliability of the system under **extreme conditions**.

​	Running this type of load test, will:

- determine behavior of your system under extreme condition’s,
- determine maximum capacity in terms of users throughput,
- determine the breaking point of your system,
- tell you, if your system will recover without manual intervention after the stress test is over.

## Reference:

[Introduction (k6.io)](https://k6.io/docs/test-types/introduction/)

[What is Load Testing? How to create a Load Test in k6](https://k6.io/docs/test-types/load-testing/)

[What is Stress Testing? How to create a Stress Test in k6](https://k6.io/docs/test-types/stress-testing/)

[What is Smoke Testing? How to create a Smoke Test in k6](https://k6.io/docs/test-types/smoke-testing/)

[What is Soak Testing? How to create a Soak Test in k6](https://k6.io/docs/test-types/soak-testing/)

[Load Testing with K6 | Grio Blog](https://blog.grio.com/2022/04/load-testing-with-k6.html)

[Smoke Testing - Explanation With Example | Testbytes](https://www.testbytes.net/blog/smoke-testing-explanation-example/)

[How to Use k6 for Performance Testing Your Code - SitePen](https://www.sitepen.com/blog/performance-testing-with-k6)

[Load Testing, Spike Testing, and Stress Testing Web Servers with K6 (opengenus.org)](https://iq.opengenus.org/load-spike-and-stress-testing/)

[k6-docs/src/data/markdown/translated-guides/en/05 Test Types at main · grafana/k6-docs · GitHub](https://github.com/grafana/k6-docs/tree/main/src/data/markdown/translated-guides/en/05 Test Types)

[Load testing types: load, stress, soak, spike. Examples in k6 load testing tool | kodziak.com by Przemysław Paczoski](https://www.kodziak.com/blog/load-testing-types-load-stress-soak-spike)