# DESIGN
## DESIGN PATTERNS USED
While multiple were used, the main pattern was:
Strategy - This is a behavioral design pattern that enables a system to define a family of algorithms, encapsulate each one, and make them interchangeable. This automated judge system implements this pattern to handle different evaluation strategies for Java programs, such as testing correct outputs, edge cases, and error handling.

Moreover, the following three were used as supporting patterns:
Factory Pattern
Singleton Pattern
Template Method Pattern

The **Strategy Pattern** provides significant benefits to the automated judge system by enhancing flexibility, maintainability, and scalability. It allows different evaluation strategies, such as correctness tests, boundary tests, and error handling, to be encapsulated in separate classes, enabling the system to dynamically select and apply the appropriate strategy without modifying existing code. The _Factory Pattern_ complements this by centralizing the creation of these strategies, ensuring consistency and reducing duplication in object creation. The _Singleton Pattern_ ensures a single instance of critical components, such as configuration managers or test result aggregators, promoting efficient resource utilization. Additionally, the _Template Method_ Pattern streamlines evaluation processes by defining the testing workflow in a base class while allowing specific steps to be overridden. Together, these patterns adhere to SOLID principles, keeping the system modular, extensible, and robust while simplifying future enhancements and debugging.

## CONFORMANCE TO SOLID PRINCIPALS
Single Responsibility Principle (SRP):
Each class in the system is designed to perform a specific function, such as handling file validation, managing file extraction, or running test strategies. This ensures a clear separation of concerns and makes the code easier to maintain.

Open/Closed Principle (OCP):
The use of the Strategy Pattern allows the system to introduce new evaluation strategies, such as additional test types, without altering existing code. This enhances the extensibility of the system.

Liskov Substitution Principle (LSP):
All evaluation strategies implement the TestStrategy interface, allowing them to be used interchangeably. This ensures that the substitution of one strategy for another does not affect the system's functionality.

Interface Segregation Principle (ISP):
Interfaces like TestStrategy are tailored to specific needs, containing only the methods required for their function. This ensures that implementing classes are not burdened with unnecessary methods.

Dependency Inversion Principle (DIP):
High-level components rely on abstractions, such as the TestStrategy interface, rather than concrete implementations. This promotes flexibility, reduces coupling, and allows the system to adapt to changes in lower-level components seamlessly.

## CLASS DIAGRAM
https://drive.google.com/file/d/1qhjJ6wwm7tDBMVdV9XcDekGjpYpcRtya/view

## CODE APPLICATION SNIPPETS
The following shows our most prominent design pattern being used; the strategy pattern. There is also supporting code to showcase the functionality of the file acceptance and processing aspect of the project.

### Strategy Interface      Done by Ethanael St John
Interface to run tests
public interface TestStrategy {
    TestResult runTest(ChatBot bot);
}

### Concrete Strategies      Done by Ethanael St John
Snippet 1
Add chatbots that is the same as being generated.
public class ChatBotPlatformTest implements TestStrategy {
    private static final String EXPECTED_FILES[] = {"ChatBotPlatform.java"};

    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();
        ChatBotPlatform platform = new ChatBotPlatform();

        platform.addChatBot(1);  
        platform.addChatBot(2);  
        platform.addChatBot(3);  

        String extractedDir = "output_dir";
        File file = new File(extractedDir, EXPECTED_FILES[0]);

        if (file.exists() &&
            platform.getChatBotList().stream().anyMatch(b -> b.getLLMCode() == 1) &&
            platform.getChatBotList().stream().anyMatch(b -> b.getLLMCode() == 2)) {
            
            result.setSuccess(true);
            result.setMessage("ChatBotPlatform management test passed. Required file was found.");
            result.setMarks(20);
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBotPlatform management test failed. Required file is missing.");
            result.setMarks(0);
        }

        return result;
    }
}

    


Snippet 2
Takes all chatbot files and ensures all are present.
public class ChatBotSimulationTest implements TestStrategy {
    
    private static final String EXPECTED_FILES[] = {"ChatBot.java", "ChatBotPlatform.java", "ChatBotGenerator.java"};
    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();

        String extractedDir = "output_dir";
        boolean allFilesFound = true;
        StringBuilder missingFiles = new StringBuilder();
        

        for (String fileName : EXPECTED_FILES) {
            File file = new File(extractedDir, fileName);
            if (!file.exists()) {
                allFilesFound = false;
                missingFiles.append(fileName).append(", ");
            }
        }

        if (allFilesFound) {
            result.setSuccess(true);
            result.setMessage("ChatBot simulation test passed. All expected files were found.");
            result.setMarks(12);
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBot simulation test failed. Missing files: " + missingFiles.toString());
            result.setMarks(0);
        }

        return result;
    }
}

Snippet 3
Generates the tests to assign marks
public class ChatBotGeneratorTest implements TestStrategy {
    private static final String EXPECTED_FILES[] = {"ChatBotGenerator.java"};

    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();
        String extractedDir = "output_dir";
        File file = new File(extractedDir, EXPECTED_FILES[0]);

        if (file.exists() &&
            ChatBotGenerator.generateChatBotLLM(1).equals("LLaMa") &&
            ChatBotGenerator.generateChatBotLLM(2).equals("Mistral7B") &&
            ChatBotGenerator.generateChatBotLLM(3).equals("Bard") &&
            ChatBotGenerator.generateChatBotLLM(4).equals("Claude") &&
            ChatBotGenerator.generateChatBotLLM(5).equals("Solar")) {
            
            result.setSuccess(true);
            result.setMessage("ChatBotGenerator passed all tests. Required file was found.");
            result.setMarks(7);
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBotGenerator failed. Required file is missing or tests failed.");
            result.setMarks(0);
        }

        return result;
    }
}

Snippet 4
Testing the chatbots
public class ChatBotTest implements TestStrategy {
    private static final String EXPECTED_FILES[] = {"ChatBot.java"}; 

    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();


        String extractedDir = "output_dir"; 

        
        for (String fileName : EXPECTED_FILES) {
            File file = new File(extractedDir, fileName);
            if (!file.exists()) {
                result.setSuccess(false);
                result.setMessage("Required file " + fileName + " is missing.");
                result.setMarks(0);
                return result;
            }
        }

        String expectedChatBotName = "ChatGPT-3.5"; 
        int expectedLLMCode = 1; 
        int expectedMessageLimit = 10;  

  
        if (bot != null) {
            
            if (bot.getName().equals(expectedChatBotName)) {
                result.setMarks(10); 
            } else {
                result.setMarks(0);
                result.setMessage("ChatBot name does not match the expected value.");
                return result;
            }

        
            if (bot.getLLMCode() == expectedLLMCode) {
                result.setMarks(5); 
            } else {
                result.setMarks(0);
                result.setMessage("ChatBot LLMCode does not match the expected value.");
                return result;
            }

           
            if (ChatBot.messageLimit == expectedMessageLimit) {
                result.setMarks(5); 
            } else {
                result.setMarks(0);
                result.setMessage("ChatBot messageLimit does not match the expected value.");
                return result;
            }

            
            String response = bot.generateResponse();
            if (response != null && response.contains("Response from " + bot.getName()) && response.contains("Message 1")) {
                result.setMarks(5); 
            } else {
                result.setMarks(0);
                result.setMessage("generateResponse() method did not work correctly.");
                return result;
            }

            // If all tests pass
            result.setSuccess(true);
            result.setMessage("ChatBot runs correctly, and all tests passed.");
            result.setMarks(36);
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBot object is null.");
            result.setMarks(0);
        }

        return result;
    }
}

### Context Class      Done by Ethanael St John
public class TestResult {
    private boolean success;
    private String message;
    private int marks;

    public TestResult(){
        this.success = false;
        this.message = "";
        this.marks = 0;
    }

    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public int getMarks(){
        return marks;
    }

    public void setMarks(int marks){
        this.marks = marks;
    }
}

### Client Class     Done by : Ethanael St John, Tamia Williams, Shaynelle Edwards
Test to ensure project works
public class Main {
    public static void main(String[] args) {
        ChatBotPlatform platform = new ChatBotPlatform();

        Scanner scanner = new Scanner(System.in);
        System.out.print( "Enter student ID: ");
        String studentID = scanner.nextLine();

        System.out.print( "Enter student name: ");
        String name = scanner.nextLine();
     

        platform.addChatBot(1);  
        platform.addChatBot(2);  
        platform.addChatBot(3);  

        FileProcessor processor = new FileProcessor();
        processor.processFiles();

        SubmissionHandler submissionHandler = new SubmissionHandler();
        submissionHandler.runAllTests(new ChatBot(1), platform);

        

        submissionHandler.generateFeedbackReport(studentID, name, "Assignment 1", submissionHandler.getFeedback(), submissionHandler.getTotalScore());
        
    }
}


### File Functionality

Snippet 1
Handles submissions using the score calculator and Report Generator classes
public class SubmissionHandler {      Done by Ethanael St John

    private ScoreCalculator scoreCalculator;
    private ReportGenerator reportGenerator;
    private int totalMark;

    public SubmissionHandler() {
        this.scoreCalculator = new ScoreCalculator();
        this.reportGenerator = new ReportGenerator();
    }

    public void runAllTests(ChatBot bot, ChatBotPlatform platform) {
        
        List<TestStrategy> chatBotTests = Arrays.asList(
            new ChatBotTest(), 
            new ChatBotGeneratorTest(), 
            new ChatBotSimulationTest()
        );


        
        int totalChatBotMarks = 0;
        for (TestStrategy test : chatBotTests) {
            TestResult result = test.runTest(bot);  
            System.out.println(result.getMessage());
            totalChatBotMarks += result.getMarks();
        }
        System.out.println("Total ChatBot Marks: " + totalChatBotMarks);

        
        int totalPlatformMarks = 0;
        TestStrategy platformTestStrategy = new ChatBotPlatformTest();  
        TestResult platformResult = platformTestStrategy.runTest(bot);  
        System.out.println(platformResult.getMessage());
        totalPlatformMarks += platformResult.getMarks();

        System.out.println("Total ChatBotPlatform Marks: " + totalPlatformMarks);

        totalMark = (totalChatBotMarks + totalPlatformMarks);

        System.out.println("Total Marks: " + totalMark);


    }

Snippet 2
Extracts zipped files
public class FileExtractor {     Done By Tamia Williams

    public void extractZipFile(String zipFilePath, String destDir) throws IOException {
        File destDirectory = new File(destDir);
        if (!destDirectory.exists()) {
            destDirectory.mkdirs();
        }

        try (ZipInputStream zipInputStream = new ZipInputStream(new FileInputStream(zipFilePath))) {
            ZipEntry entry;
            while ((entry = zipInputStream.getNextEntry()) != null) {
                File outputFile = new File(destDir, entry.getName());
                if (entry.isDirectory()) {
                    outputFile.mkdirs();
                } else {
                    try (BufferedOutputStream bufferedOutputStream = new BufferedOutputStream(new FileOutputStream(outputFile))) {
                        byte[] buffer = new byte[1024];
                        int length;
                        while ((length = zipInputStream.read(buffer)) != -1) {
                            bufferedOutputStream.write(buffer, 0, length);
                        }
                    }
                }
                zipInputStream.closeEntry();
            }
        }
    }
}

Snippet 3
Utilizes file extractor functionality and java file validator 
public class FileProcessor {   Done by Tamia Williams

    private FileExtractor zipFileExtractor;
    private JavaFileValidator javaFileValidator;

    public FileProcessor() {
        this.zipFileExtractor = new FileExtractor();
        this.javaFileValidator = new JavaFileValidator();
    }

    public void processFiles() {
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.print("Enter the path to your zip file: ");
            String zipFilePath = scanner.nextLine();
            System.out.print("Enter the destination directory to extract files: ");
            String destDir = scanner.nextLine();

            try {
                // Extract the zip file
                zipFileExtractor.extractZipFile(zipFilePath, destDir);
                System.out.println("Zip file extracted successfully!");

                // Validate Java files
                File folder = new File(destDir);
                if (!javaFileValidator.validateJavaFiles(folder)) {
                    System.out.println("Invalid files detected. Make sure all files are .java files.");
                    return;
                }

            } catch (IOException e) {
                System.out.println("An error occurred while processing the files: " + e.getMessage());
            }
        }
    }
}

Snippet 4  Done by Ethanael St John
Ensure the java files are passing
public class FileExtractorTest {

    public static void main(String[] args) {
        
        TestData testData = new TestData(
            "Check Java Files",
            Arrays.asList("invalid.java", "missing.txt"), 
            Arrays.asList("Student1.java", "Student2.java") 
        );

       
        String zipFilePath = "path_to_test_zip_file.zip"; 
        String outputDirectory = "output_test_dir"; 

        try {
         
            FileExtractor fileExtractor = new FileExtractor();
            JavaFileValidator fileValidator = new JavaFileValidator();

            
            System.out.println("Extracting ZIP file...");
            fileExtractor.extractZipFile(zipFilePath, outputDirectory);

          
            System.out.println("\nTesting boundary values...");
            for (String expectedFile : testData.getBoundaryValues()) {
                File file = new File(outputDirectory + File.separator + expectedFile);
                if (file.exists()) {
                    System.out.println("PASS: File " + expectedFile + " extracted successfully.");
                } else {
                    System.out.println("FAIL: File " + expectedFile + " not found.");
                }
            }

         
            System.out.println("\nTesting invalid inputs...");
            for (String invalidFile : testData.getInvalidInputs()) {
                File file = new File(outputDirectory + File.separator + invalidFile);
                if (file.exists()) {
                    System.out.println("FAIL: Unexpected file found: " + invalidFile);
                } else {
                    System.out.println("PASS: No invalid file found for " + invalidFile + ".");
                }
            }

           
            System.out.println("\nValidating Java files...");
            File outputDir = new File(outputDirectory);
            boolean validationResult = fileValidator.validateJavaFiles(outputDir);
            if (validationResult) {
                System.out.println("PASS: All extracted files are valid Java files.");
            } else {
                System.out.println("FAIL: Invalid files detected during validation.");
            }

        } catch (IOException e) {
            System.out.println("Error during testing: " + e.getMessage());
        } finally {
            
            deleteDirectory(new File(outputDirectory));
        }
    }

    
    private static void deleteDirectory(File directory) {
        File[] allContents = directory.listFiles();
        if (allContents != null) {
            for (File file : allContents) {
                deleteDirectory(file);
            }
        }
        directory.delete();
    }
}


### Supporting Code
Snippet 1
Sets the results of tests
public class TestResult {   Done by Ethanael St John
    private boolean success;
    private String message;
    private int marks;

    public TestResult(){
        this.success = false;
        this.message = "";
        this.marks = 0;
    }

    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public int getMarks(){
        return marks;
    }

    public void setMarks(int marks){
        this.marks = marks;
    }
}

Snippet 2   Done by Ethaneal St John
Contains assignment answers.
public class ChatBot {
    private String chatBotName;
    private int numResponsesGenerated;
    static final int messageLimit = 10;
    static int messageNumber = 0;
    private int LLMCode;
   


    public ChatBot() {
        this.LLMCode = 1;
        this.chatBotName = ChatBotGenerator.generateChatBotLLM(this.LLMCode);
    }
   
    public ChatBot(int LLMCode) {
        this.LLMCode = LLMCode;
        this.chatBotName = ChatBotGenerator.generateChatBotLLM(LLMCode);
    }

    
    public String getName() {
        return this.chatBotName;
    }

    public int getLLMCode(){
        return this.LLMCode;
    }

    
    public String generateResponse() {
        messageNumber++;
        numResponsesGenerated++;
        return "Response from " + chatBotName + ": Message " + messageNumber;
    }

    
    public int getNumResponsesGenerated() {
        return numResponsesGenerated;
    }

    @Override
    public String toString() {
        return "ChatBot: " + chatBotName + ", Responses: " + numResponsesGenerated;
    }
}

Snippet 2 Done By Ethanael St John
Holds the answers for the assignment
public class ChatBotGenerator {
    // Generate ChatBot based on LLM Code
    public static String generateChatBotLLM(int LLMCode) {
        switch (LLMCode) {
            case 1: return "LLaMa";
            case 2: return "Mistral7B";
            case 3: return "Bard";
            case 4: return "Claude";
            case 5: return "Solar";
            default: return "ChatGPT-3.5"; // Default LLM
        }
    }
}

Snippet 3  Done By Ethanael St John
Holds the chatbot platform Information needed to grade assignment
public class ChatBotPlatform {
    private ArrayList<ChatBot> bots;

    
    public ChatBotPlatform() {
        bots = new ArrayList<>();
    }

    public boolean addChatBot(int LLMCode) {
        if (getTotalNumMessagesRemaining() > 0) {
            ChatBot newBot = new ChatBot(LLMCode);
            bots.add(newBot);
            return true;
        }
        return false;  
    }

  
    public int getNumResponsesGenerated() {
        int totalResponses = 0;
        for (ChatBot bot : bots) {
            totalResponses += bot.getNumResponsesGenerated();
        }
        return totalResponses;
    }

 
    public int getTotalNumMessagesRemaining() {
        return ChatBot.messageLimit - ChatBot.messageNumber;
    }

    public boolean limitReached() {
        return ChatBot.messageNumber >= ChatBot.messageLimit;
    }


    public String prompt(String requestMessage) {
        if (limitReached()) {
            return "Daily Limit Reached. Wait 24 hours to resume chatbot usage";
        } else {
            return bots.get(0).generateResponse();  
        }
    }

    public List<ChatBot> getChatBotList() {
    return bots; 
    }
}

Snippet 4   Done By Ethanael St John
Generates the report
public class ReportGenerator {
    
    public void generateReport(String testName, int score) {
       
        System.out.println("Generating report...");
        System.out.println("Test Name: " + testName);
        System.out.println("Score: " + score);
        System.out.println("PDF Generated (simulated)");
    }

    public void generateSummaryReport(int totalChatBotScore, int totalPlatformScore) {
        System.out.println("Generating Summary Report...");
        System.out.println("Total ChatBot Score: " + totalChatBotScore);
        System.out.println("Total ChatBotPlatform Score: " + totalPlatformScore);
        System.out.println("PDF Generated (simulated)");
    }
}


Snippet 5    Done by Ethanael St John
Calculates the total for each assignement
public class ScoreCalculator {
    public int calculateScore(List<TestResult> testResults) {
        int totalMarks = 0;
        for (TestResult result : testResults) {

            totalMarks += result.getMarks();
        }
        return totalMarks;
    }
}

Snippet 6   Done By Ethanael St John

class TestData {
Tests files and ensure they work
    private final String testName;
    private final List<String> invalidInputs;
    private final List<String> boundaryValues;

    public TestData(String testName, List<String> invalidInputs, List<String> boundaryValues) {
        this.testName = testName;
        this.invalidInputs = invalidInputs;
        this.boundaryValues = boundaryValues;
    }

    public String getTestName() {
        return testName;
    }

    public List<String> getInvalidInputs() {
        return invalidInputs;
    }

    public List<String> getBoundaryValues() {
        return boundaryValues;
    }
}

Snippet 7    Done by Ethanael St John
Tests the overall functionality of the project
public class TestSuite {
    private List<TestStrategy> tests = new ArrayList<>();

    public void addTest(TestStrategy test) {
        tests.add(test);
    }

    public List<TestResult> runTests(ChatBot bot) {
        List<TestResult> results = new ArrayList<>();
        for (TestStrategy test : tests) {
            results.add(test.runTest(bot));
        }
        return results;
    }
}




