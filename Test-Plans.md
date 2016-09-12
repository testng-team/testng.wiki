# Parallelization Test Plan

## Parallelization Use Cases

This is a high level description of the parallelization use cases that need to be covered by automated tests. The test plan needs to cover all four modes of parallel execution with and without dependencies. Use cases are coarse-grained artifacts. There are numerous scenarios that need to be covered for each of the items listed below: Data providers, factories, sequential suite execution, parallel suite execution and various flavors of dependency conditions. The test matrix that follows this section is a fined-grained breakdown of all the test cases that cover each use case.

**Use Case ID** | **Description** 
---| ------------
**PTP-UC-1** | Parallel by _**methods**_ without dependencies. 
**PTP-UC-2** | Parallel by _**methods**_ with dependencies.
**PTP-UC-3** | Parallel by _**tests**_ without dependencies. 
**PTP-UC-4** | Parallel by _**tests**_ with dependencies.
**PTP-UC-5** | Parallel by _**classes**_ without dependencies. 
**PTP-UC-6** | Parallel by _**classes**_ with dependencies. 
**PTP-UC-7** | Parallel by _**instances**_ without dependencies. 
# **PTP-UC-8** | Parallel by _**instances**_ with dependencies.

## Parallelization Test Matrix

This test matrix breaks down each of the parallelization use cases into a collection of fine-grained test cases. The test matrix is a comprehensive statement _what_ must be tested. It does not address _how_ to implement the test cases, nor does it cover what the inputs are or what the expected outcomes are.

### **PTP-UC-1**: Parallel by _**methods**_ without dependencies.

**Test Case ID** | **Suite execution mode** | **Data Provider** | **Factory** | **Dependencies** |
-----------------| -------------------------| ------------------| ------------| -----------------|
**PTP-TC-1**| Sequential | No | No | N/A |      
**PTP-TC-2**| Parallel | No | No | N/A |            
**PTP-TC-3**| Sequential | Yes | No | N/A |       
**PTP-TC-4**| Parallel | Yes | No | N/A |       
**PTP-TC-5**| Sequential | No | Yes | N/A |       
**PTP-TC-6**| Parallel | No | Yes | N/A |      
**PTP-TC-7**| Sequential | Yes | Yes | N/A |      
**PTP-TC-8**| Parallel | Yes | Yes | N/A |        

### **PTP-UC-2**: Parallel by _**methods**_ with dependencies

**Test Case ID** | **Suite execution mode** | **Data Provider** | **Factory** | **Dependencies**|
-----------------| -------------------------| ------------------| ------------| ----------------|
**PTP-TC-9**| Sequential | No | No | Method |   
**PTP-TC-10**| Sequential | No | No | Intra-class group | 
**PTP-TC-11**| Sequential | No | No | Inter-class group | 
**PTP-TC-12**| Sequential | No | No | Intra-class meta group | 
**PTP-TC-13**| Sequential | No | No | Inter-class meta group | 
**PTP-TC-14**| Sequential | No | No | Inter-suite group | 
**PTP-TC-15**| Sequential | No | No | Inter-suite meta group | 
**PTP-TC-16**| Sequential | No | No | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-17**| Parallel | No | No | Method |   
**PTP-TC-18**| Parallel | No | No | Intra-class group | 
**PTP-TC-19**| Parallel | No | No | Inter-class group | 
**PTP-TC-20**| Parallel | No | No | Intra-class meta group | 
**PTP-TC-21**| Parallel | No | No | Inter-class meta group | 
**PTP-TC-22**| Parallel | No | No | Inter-suite group | 
**PTP-TC-23**| Parallel | No | No | Inter-suite meta group | 
**PTP-TC-24**| Parallel | No | No | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-25**| Sequential | Yes | No | Method |    
**PTP-TC-26**| Sequential | Yes | No | Intra-class group | 
**PTP-TC-27**| Sequential | Yes | No | Inter-class group | 
**PTP-TC-28**| Sequential | Yes | No | Intra-class meta group | 
**PTP-TC-29**| Sequential | Yes | No | Inter-class meta group | 
**PTP-TC-30**| Sequential | Yes | No | Inter-suite group | 
**PTP-TC-31**| Sequential | Yes | No | Inter-suite meta group | 
**PTP-TC-32**| Sequential | Yes | No | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-33**| Parallel | Yes | No | Method |    
**PTP-TC-34**| Parallel  | Yes | No | Intra-class group | 
**PTP-TC-35**| Parallel  | Yes | No | Inter-class group | 
**PTP-TC-36**| Parallel  | Yes | No | Intra-class meta group | 
**PTP-TC-37**| Parallel  | Yes | No | Inter-class meta group | 
**PTP-TC-38**| Parallel  | Yes | No | Inter-suite group | 
**PTP-TC-39**| Parallel  | Yes | No | Inter-suite meta group | 
**PTP-TC-32**| Parallel  | Yes | No | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-33**| Sequential | No | Yes | Method |    
**PTP-TC-34**| Sequential | No | Yes | Intra-class group | 
**PTP-TC-35**| Sequential | No | Yes | Inter-class group | 
**PTP-TC-36**| Sequential | No | Yes | Intra-class meta group | 
**PTP-TC-37**| Sequential | No | Yes | Inter-class meta group | 
**PTP-TC-38**| Sequential | No | Yes | Inter-suite group | 
**PTP-TC-39**| Sequential | No | Yes | Inter-suite meta group | 
**PTP-TC-40**| Sequential | No | Yes | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-41**| Parallel | No | Yes | Method |    
**PTP-TC-42**| Parallel  | No | Yes | Intra-class group | 
**PTP-TC-43**| Parallel  | No | Yes | Inter-class group | 
**PTP-TC-44**| Parallel  | No | Yes | Intra-class meta group | 
**PTP-TC-45**| Parallel  | No | Yes | Inter-class meta group | 
**PTP-TC-46**| Parallel  | No | Yes | Inter-suite group | 
**PTP-TC-47**| Parallel  | No | Yes | Inter-suite meta group | 
**PTP-TC-48**| Parallel  | No | Yes | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-49**| Sequential | Yes | Yes | Method |    
**PTP-TC-50**| Sequential | Yes | Yes | Intra-class group | 
**PTP-TC-51**| Sequential | Yes | Yes | Inter-class group | 
**PTP-TC-52**| Sequential | Yes | Yes | Intra-class meta group | 
**PTP-TC-53**| Sequential | Yes | Yes | Inter-class meta group | 
**PTP-TC-54**| Sequential | Yes | Yes | Inter-suite group | 
**PTP-TC-55**| Sequential | Yes | Yes | Inter-suite meta group | 
**PTP-TC-56**| Sequential | Yes | Yes | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 
**PTP-TC-57**| Parallel | Yes | Yes | Method |    
**PTP-TC-58**| Parallel  | Yes | Yes | Intra-class group | 
**PTP-TC-59**| Parallel  | Yes | Yes | Inter-class group | 
**PTP-TC-60**| Parallel  | Yes | Yes | Intra-class meta group | 
**PTP-TC-61**| Parallel  | Yes | Yes | Inter-class meta group | 
**PTP-TC-62**| Parallel  | Yes | Yes | Inter-suite group | 
**PTP-TC-63**| Parallel  | Yes | Yes | Inter-suite meta group | 
**PTP-TC-64**| Parallel  | Yes | Yes | Method, group (intra-class, inter-class, intra-suite, and inter-suite), meta group (Intra-class, inter-class, intra-suite, and inter-suite) | 