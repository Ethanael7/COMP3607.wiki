# DESIGN
## DESIGN PATTERN USED
Strategy - This is a behavioral design pattern, the automated judge system implements the Strategy Pattern to handle different evaluation strategies for Java programs. This pattern allows the system to define a family of algorithms, encapsulate each one, and make them interchangeable without altering the context in which they are used.

## CONFORMANCE TO SOLID PRINCIPALS
Single Responsibility Principle (SRP):
Each class in the system is responsible for a single task, such as file validation, file extraction, or test execution, ensuring clear separation of concerns.

Open/Closed Principle (OCP):
By using the Strategy Pattern, the system allows new evaluation methods (e.g., new test types) to be added without modifying existing code, enhancing extensibility.

Liskov Substitution Principle (LSP):
All strategies implement a common interface, allowing them to be substituted seamlessly without altering the program's behavior.

Interface Segregation Principle (ISP):
Interfaces are designed to include only necessary methods for specific operations, ensuring classes only implement what they need.

Dependency Inversion Principle (DIP):
High-level modules rely on abstractions (e.g., EvaluationStrategy interface) rather than concrete implementations, promoting flexibility and reducing coupling.

## CLASS DIAGRAM
![Class Diagram Link](https://drive.google.com/file/d/1qhjJ6wwm7tDBMVdV9XcDekGjpYpcRtya/view)

## CODE APPLICATION SNIPPETS

### Strategy Interface
public interface TestStrategy {
    TestResult runTest(ChatBot bot);
}

### Concrete Strategies
Snippet 1
public class ChatBotPlatformTest implements TestStrategy {

    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();
        ChatBotPlatform platform = new ChatBotPlatform();

        
        platform.addChatBot(1);  
        platform.addChatBot(2);  
        platform.addChatBot(3);  

       
        if (platform.getChatBotList().stream().anyMatch(b -> b.getLLMCode() == 1) &&
            platform.getChatBotList().stream().anyMatch(b -> b.getLLMCode() == 2)) {
            result.setSuccess(true);
            result.setMessage("ChatBotPlatform management test passed.");
            result.setMarks(20);  
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBotPlatform management test failed.");
            result.setMarks(0);   
        }

        return result;
    }
}

Snippet 2
public class ChatBotSimulationTest implements TestStrategy {
    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();

        
        boolean simulationSuccessful = true;  

        if (simulationSuccessful) {
            result.setSuccess(true);
            result.setMessage("ChatBot simulation test passed.");
            result.setMarks(12);  
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBot simulation test failed.");
            result.setMarks(0);  
        }

        return result;
    }
}

Snippet 3
public class ChatBotGeneratorTest implements TestStrategy {
    @Override
    public TestResult runTest(ChatBot bot) {
        TestResult result = new TestResult();

 
        if (ChatBotGenerator.generateChatBotLLM(1).equals("LLaMa") &&
            ChatBotGenerator.generateChatBotLLM(2).equals("Mistral7B") &&
            ChatBotGenerator.generateChatBotLLM(3).equals("Bard") &&
            ChatBotGenerator.generateChatBotLLM(4).equals("Claude") &&
            ChatBotGenerator.generateChatBotLLM(5).equals("Solar")) {
            
            result.setSuccess(true);
            result.setMessage("ChatBotGenerator passed all tests.");
            result.setMarks(7);  
        } else {
            result.setSuccess(false);
            result.setMessage("ChatBotGenerator failed.");
            result.setMarks(0);  
        }

        return result;
    }
}

### Context Class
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

### Client Class