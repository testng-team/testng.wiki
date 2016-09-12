# Parallelization Test Plan

## Parallelization Use Cases

This is a high level description of the parallelization use cases that need to be covered by automated tests. The test plan needs to cover all four modes of parallel execution with and without dependencies. Each of these use cases should be considered a very coarse-grained artifact. There are numerous scenarios that need to be covered for each of the items listed below: Data providers, factories, sequential suite execution, parallel suite execution and whether dependencies are isolated at the class level of if they span test classes or whether meta-dependencies are involved or not. The test matrix that follows this section is a fined-grained breakdown of all the scenarios that need to be covered for each use case.

**Use Case ID** | **Description** 
---| ------------
**PTP-UC-1** | Parallel by _**methods**_ without dependencies. 
**PTP-UC-2** | Parallel by _**methods**_ with dependencies.
**PTP-UC-3** | Parallel by _**tests**_ without dependencies. 
**PTP-UC-4** | Parallel by _**tests**_ with dependencies.
**PTP-UC-5** | Parallel by _**classes**_ without dependencies. 
**PTP-UC-6** | Parallel by _**classes**_ with dependencies. 
**PTP-UC-7** | Parallel by _**instances**_ without dependencies. 
**PTP-UC-8** | Parallel by _**instances**_ with dependencies.

## Parallelization Test Matrix

This test matrix breaks down each of the parallelization use cases into a collection of fine-grained test cases. This table covered the question of what must be tested. It does not address how to test the test cases, what the inputs are or what the expected outcomes are.

### **PTP-UC-1**: Parallel by _**methods**_ without dependencies.

**Test Case ID** | **Suite execution mode** | **Data Provider** | **Factory** | **Dependencies** | 
------------------| ----------------| -------------------------| ------------------| ------------| -----------------|
**PTP-TC-1**| Sequential | No | No | N/A |       
**PTP-TC-2**| Parallel | No | No | N/A |     
**PTP-TC-3**| Sequential | Yes | No | N/A |  
**PTP-TC-4**| Parallel | Yes | No | N/A |  
**PTP-TC-5**| Sequential | No | Yes | N/A |  
**PTP-TC-6**| Parallel | No | Yes | N/A |  
**PTP-TC-7**| Sequential | Yes | Yes | N/A |  
**PTP-TC-8**| Parallel | Yes | Yes | N/A |  