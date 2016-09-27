# **PTP-TC-1**: Parallel by methods mode with sequential test suites, no dependencies and no factories or data providers.

## **VERIFIES**:

1. That all methods in one suite are executed before any methods in subsequent suites are executed
2. When the number of threads reaches the specified thread count, that no additional threads are spawned until the thread count drops
3. That when thread count drops below the maximum and there are still methods in the queue, a new method begins execution.
4. That suite-level and test-level events run in the same thread
5. That method-level events (method listener events in addition to the execution of the body of the test method) occur in the same thread for a given method in a given test class instance
6. That test methods and their associated listener events are executed in separate threads
7. The separate threads in which test methods execute are run in true parallel fashion and not in sequential order

## **SCENARIOS**:

1. Single suite with a single test consisting of a single test class with five methods

    * Thread count and parallel mode are specified at the suite level
    * The thread count is equal to the number of test methods, ensuring that no method should have to wait for any other method to complete execution 
    * There are NO configuration methods
    * All test methods pass
    * NO ordering is specified
    * **`group-by-instances`** is NOT set
    * There are no method exclusions

2. Three suites with 1, 2 and 3 tests respectively. One test for a suite shall consist of a single test class while the rest shall consist of more than one test class.

    * For one of the suites, the thread count and parallel mode are specified at the suite level
    * For one of the suites, the thread count and parallel mode are specified at the test level
    * For one of the suites, the parallel mode is specified at the suite level, and the thread counts are specified at the test level (thread counts for each test differ)
    * The thread count is less than the number of test methods for the tests in two of the suites, so some methods will have to wait the active thread count to drop below the maximum thread count before they can begin execution.
    * The thread count is more than the number of test methods for the tests in one of the suites, ensuring that none of the methods in that suite should have to wait for any other method to complete execution
    * There are NO configuration methods
    * All test methods pass
    * NO ordering is specified
    * **`group-by-instances`** is NOT set
    * There are no method exclusions