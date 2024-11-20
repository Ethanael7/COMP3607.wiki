# DESIGN
## DESIGN PATTERN USED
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
![Class Diagram Link](https://drive.google.com/file/d/1qhjJ6wwm7tDBMVdV9XcDekGjpYpcRtya/view)


## CODE APPLICATION SNIPPETS
The following shows our most prominent design pattern being used; the strategy pattern. There is also supporting code to showcase the functionality of the file acceptance and processing aspect of the project.

### Strategy Interface      Done by Ethanael St John
public interface TestStrategy {
    TestResult runTest(ChatBot bot);
}

### Concrete Strategies      Done by Ethanael St John
Snippet 1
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

Snippet 4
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

