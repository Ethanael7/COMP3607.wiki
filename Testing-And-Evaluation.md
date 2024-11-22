# TEST CASES AND SUITE

## Test Cases
1. File Upload Validation
Input: A ZIP file with the correct naming format (12345-assignment.zip).
Expected Output: File is accepted.
Actual Output: Pass/Fail message.

Input: A ZIP file with an incorrect naming format (12345_Assignment.zip or Assignment12345.zip).
Expected Output: Error message indicating incorrect naming format.

Input: A ZIP file with more or less than five files.
Expected Output: Error message specifying file count requirements.

2. File Type Validation
Input: A ZIP file containing five .java files.
Expected Output: File is accepted for extraction and processing.

Input: A ZIP file with non-.java files (e.g., .txt or .docx).
Expected Output: Error message indicating unsupported file types.

3. File Extraction
Input: A valid ZIP file with .java files.
Expected Output: Files are extracted successfully.

Input: A corrupted or invalid ZIP file.
Expected Output: Error message indicating extraction failure.

4. Code Compilation
Input: Valid .java files with correct syntax.
Expected Output: Files compile successfully.

Input: Invalid .java files with syntax errors.
Expected Output: Compilation errors are reported.

5. Evaluation
Correctness Tests:
Input: Programs with valid logic.
Expected Output: Expected results for all test cases.

Boundary Tests:
Input: Programs tested with edge cases (e.g., maximum input size).
Expected Output: Program handles edge cases correctly.

Error Tests:
Input: Programs tested with invalid inputs.
Expected Output: Program provides error messages or handles gracefully.

6. Feedback Generation
Input: Test cases with both correct and incorrect outputs.
Expected Output: Feedback provided for each case, including points for correct results and error suggestions for incorrect ones.


## Test Suite
The TestSuite class serves as a framework for organizing and executing multiple tests systematically. It allows for the dynamic addition of test cases through the `addTest` method, enabling flexibility and extensibility without modifying existing logic. Using the `runTests` method, it iterates over all added tests, executing each one on a specified `ChatBot` instance (or similar object) using the `TestStrategy` interface. The outcomes of these tests, encapsulated as `TestResult` objects, are collected into a list for easy evaluation and reporting. By leveraging the **Strategy Pattern**, where each `TestStrategy` defines a distinct test case, the design promotes modularity, scalability, and adherence to principles like SRP and OCP. This makes the TestSuite a key component for managing and automating test execution within the system.


# DEMO VIDEO LINK
https://youtu.be/db6PNIMA8R4
