# TEST CASES AND SUITES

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


## Test Suites
1. File Validation Suite
Combines tests for file naming, file count, and file type validation.
Ensures only correctly formatted ZIP files with .java files proceed.

2. Compilation Suite
Includes tests for compiling valid and invalid .java files.
Verifies that the system appropriately reports errors.

3. Evaluation Suite
Covers correctness, boundary, and error tests for submitted programs.
Ensures that the system evaluates programs accurately across all scenarios.

4. Feedback Suite
Tests the generation of feedback messages for passed/failed test cases.
Verifies that suggestions are meaningful and accurate.



# DEMO VIDEO LINK

