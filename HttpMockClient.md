<h1>Mockito to mock HttpClient and Completable Future</h1>
<p>I was considering different frameworks for testing JAI, <a href="https://github.com/RichardHightower/jai">the Java Open AI API Client</a>, but I want a build that runs fast so that I can iterate on JAI quickly. While I thinking about <a href="https://junit.org/junit5/">JUnit</a> unit test, I realized that I wanted to test via a mock of the <code>HttpClient</code> for speed. Before that, I considered several options, including:</p>
<ul>
<li><a href="https://www.testcontainers.org/">Testcontainers</a></li>
<li><a href="https://wiremock.org/docs/standalone/docker/">WireMock</a></li>
<li><a href="https://github.com/wiremock/wiremock-testcontainers-java">Combining WireMock and Testcontainers</a></li>
<li><a href="https://github.com/awaitility/awaitility/wiki/Usage">Awaitility documentation</a></li>
<li></li>
</ul>
<p>Ultimately, I decided to use <a href="https://site.mockito.org/">Mockito</a> and <a href="https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/CompletableFuture.html">CompletableFuture</a> to create a mock HTTP client. Recently, I was on several projects that used WireMock and Testcontainers, and while useful for integration testing, the combination makes the unit testing crawl—too slow for my attention span.</p>
<p>&lt;aside&gt;
💡 Wiremock, Testcontainers, and Awaitility are all possible topics for future developer notebook articles. I am interested in them and have used them quite a bit for other projects</p>
<p>&lt;/aside&gt;</p>
<p>To set up my development environment, I downloaded and set up Java 11 and added <code>Mockito</code> to the project via <code>build.gradle</code>  (but since I often have to use Maven, I included instructions for pom.xml as well). I used <code>Mockito</code> to create mock objects and define their behavior, then used <code>CompletableFuture</code> with the <code>HttpClient</code> to make asynchronous HTTP requests. I also covered best practices for using <code>Mockito</code>, and practical applications of this knowledge.</p>
<p>This developer notebook entry provides a high-level overview of how to use <code>Mockito</code> and <code>CompletableFuture</code> in Java 11 to create a mock HTTP client. I also cover setting up your development environment, creating basic <code>Mockito</code> mock objects, and using <code>CompletableFuture</code> with the <code>HttpClient</code> to make asynchronous HTTP requests. The tutorial also covers best practices for using <code>Mockito</code>, common pitfalls to avoid, and practical applications of this knowledge. By the end of the tutorial, you will have a solid foundation in using <code>Mockito</code> to create mock objects and test your Java code effectively.</p>
<p>&lt;aside&gt;
💡 If you are an old Mockito pro, or perhaps you love EasyMock, I’d love to hear your ideas. Feel free to tell me that I am doing it wrong. 🙂 Constructive criticism is appreciated, and un-constructive criticism is tolerated.</p>
<p>&lt;/aside&gt;</p>
<p>Let’s try to cover the following concepts.</p>
<h3>1. Overview</h3>
<ul>
<li>Importance and benefits of unit testing in software engineering</li>
<li>Introduction to Mockito and its use in creating mock objects</li>
<li>Introduction to the HttpClient and CompletableFuture in Java 11</li>
<li>Introduction to JSON and HTTP methods (POST, GET, etc.)</li>
</ul>
<h3>2. Setting up the environment</h3>
<ul>
<li>Downloading and setting up Java 11</li>
<li>Setting up the IDE</li>
<li>Creating a new Java project</li>
<li>Adding Mockito to the project via <code>build.gradle</code> or <code>pom.xml</code></li>
</ul>
<h3>3. Basics of Mockito</h3>
<ul>
<li>How Mockito works</li>
<li>Creating and using Mockito mock objects</li>
<li>Writing simple tests with Mockito</li>
</ul>
<h3>4. Basics of CompletableFuture</h3>
<ul>
<li>How <code>CompletableFuture</code> works in Java</li>
<li>Why and where to use CompletableFuture</li>
</ul>
<h3>5. Basics of HttpClient in Java 11</h3>
<ul>
<li>Making simple HTTP requests</li>
<li>Handling responses</li>
<li>How to use CompletableFuture with the sendAsync method</li>
<li>Error handling with CompletableFuture</li>
</ul>
<h3>7. Creating a Mock HttpClient</h3>
<ul>
<li>Creating the HttpClientMock class that extends HttpClient</li>
<li>Overriding HttpClient methods (send, sendAsync)</li>
</ul>
<h3>8. Mocking HttpClient methods with Mockito</h3>
<ul>
<li>Mocking the send method to simulate a synchronous HTTP response</li>
<li>Mocking the sendAsync method to simulate an asynchronous HTTP response</li>
</ul>
<h3>9. Mocking HTTP methods</h3>
<ul>
<li>Mocking the GET method and interpreting the result</li>
<li>Mocking the POST method, sending JSON data, and interpreting the result</li>
<li>Avoid making actual network requests in unit tests</li>
<li>Using <strong><code>when().thenReturn()</code></strong></li>
<li>Using <strong><code>Mockito.mock()</code></strong></li>
</ul>
<h3>12. Practical Applications Using the HttpMock with JAI</h3>
<ul>
<li>Improving software design using mocks</li>
<li>Refactoring code to make it more testable</li>
<li>Example scenarios where this knowledge can be applied</li>
</ul>
<h3>13. Conclusion and Next Steps</h3>
<ul>
<li>Recap of what was covered in the tutorial</li>
<li>Additional resources for learning</li>
</ul>
<p>Ok, so let’s get started.</p>
<h1>1. Overview</h1>
<h2><strong>Importance and benefits of unit testing in software engineering</strong></h2>
<p>As you know, Unit testing is a best practice software engineering habit. Use it to test individual units of source code, such as functions or methods, to determine whether they meet their design and coding standards. Ensure the quality of your code base by identifying and fixing bugs early in the development process.</p>
<h2><strong>Introduction to Mockito and its use in creating mock objects</strong></h2>
<p>Mockito is a Java mocking framework that enables you to create mock objects, i.e., simulated versions of real objects. Using Mockito can enhance the quality of your unit tests by reaching nooks and crannies that are hard to reach. We will use Mockito to reduce the tedious, time-consuming integration testing we must do if we didn’t have a way to mock classes.</p>
<h2><strong>Introduction to the HttpClient and CompletableFuture in Java 11</strong></h2>
<p>The <code>HttpClient</code> is a Java API that you can use to make HTTP requests, and it comes with Java (finally! Woot!). The <code>CompletableFuture</code> is a Java class that represents asynchronous tasks. You use the <code>HttpClient</code> and <code>CompletableFuture</code> together to make asynchronous HTTP requests.  JAI, <a href="https://github.com/RichardHightower/jai">the Java Open AI API Client</a>, uses the <code>HttpClient</code>, and <code>CompletableFutures</code>.</p>
<h2><strong>Introduction to JSON and HTTP methods (POST, GET, etc.)</strong></h2>
<p>JSON is a simple format for exchanging data, and we use it for request bodies and response bodies, and it has become the sort or de facto standard. Since the Open AI  API uses JSON, and I am writing a Java Open AI API Client lib, we use JSON. HTTP is a protocol for transferring hypertext documents, such as web pages. HTTP methods are used to define the actions that can be performed on a resource. Some commonly used HTTP methods include POST, GET, PUT, and DELETE. (We use <a href="https://github.com/nats-io/jparse">JParse to parse our JSON</a> for JAI and the examples below. The author of JParse is one of my favorite developers.).</p>
<p>&lt;aside&gt;
💡 Technically Open AI API does not actually use compliant JSON because some of their payloads use numbers for attribute keys in objects, which is forbidden by the JSON spec, but unless you wrote multiple JSON parsers (streaming, byte array, UTF-8, event-based, recursive descent, index overlay, etc.), you might not know this. 😃</p>
<p>&lt;/aside&gt;</p>
<h1>2. Setting up the environment</h1>
<p>You need to set up your development environment to use Mockito with HttpClient in Java 11 effectively. Here are the steps to follow:</p>
<ol>
<li><strong>Download and set up Java 11 using SDKMAN:</strong> SDKMAN is a tool that makes it easy to manage multiple versions of Java on your machine. To download and set up Java 11 using SDKMAN, follow the steps outlined in this tutorial <a href="https://springframework.guru/using-sdkman-for-your-development-environment/">Using SDK MAN</a>.</li>
<li><strong>Set up the IDE:</strong> Choose an IDE that supports Java development, such as IntelliJ IDEA or Eclipse. Make sure that the IDE is configured to use Java 11. If you encounter any issues related to the Java version, refer to this Stack Overflow thread <a href="https://stackoverflow.com/questions/47457105/class-has-been-compiled-by-a-more-recent-version-of-the-java-environment">Stack Overflow Post</a>.</li>
<li><strong>Create a new Java project:</strong> Create a new Java project in your IDE. You can use Maven or Gradle to manage dependencies and build your project. Refer to this AWS Cloud9 tutorial <strong><a href="https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-java.html">3</a></strong> for instructions on how to create a new Java project using Maven or Gradle.</li>
<li><strong>Add Mockito to the project via build.gradle or pom.xml:</strong> Once you have created your Java project, add the Mockito dependency to your build file. If you are using Maven, add the following dependency to your pom.xml file:</li>
</ol>
<h2>Downloading and setting up Java 11</h2>
<p><strong>Download and set up Java 11 using SDKMAN:</strong> SDKMAN is a tool that makes it easy to manage multiple versions of Java on your machine and other frameworks and tools. To download and set up Java 11 using SDKMAN, follow the steps outlined in this tutorial**<a href="https://springframework.guru/using-sdkman-for-your-development-environment/">1</a>**.</p>
<p><strong>Downloading and setting up Java 11 using sdk man</strong></p>
<ol>
<li>Install SDKMAN!: <a href="https://sdkman.io/">https://sdkman.io/</a>.</li>
<li>Run the following command to install Java 11</li>
</ol>
<pre><code class="language-bash"># show list of java candidates from Amazon
% sdk list java | grep 11 | grep amzn
               |     | 11.0.19      | amzn    |            | 11.0.19-amzn        
               |     | 11.0.18      | amzn    |            | 11.0.18-amzn        
               |     | 11.0.17      | amzn    |            | 11.0.17-amzn        
# Install the latest Java 11 from Amazon 
% sdk install java 11.0.19-amzn
</code></pre>
<p>Brew and Chocolately are nice, but sdk-man is a must for managing Java compilers and build tools (etc.).</p>
<p>&lt;aside&gt;
💡 If you do a lot of JVM based projects, then please use SDK Man for maven, Java SDKs, Gradle, etc. Don’t use other package managers, because they are not as up to date.</p>
<p>&lt;/aside&gt;</p>
<h2>Setting up the IDE and Creating a new Java project</h2>
<p>Choose your favorite IDE and install it. For this tutorial, we will use IntelliJ IDEA.</p>
<p><strong>Creating a new Java project</strong></p>
<ol>
<li>In IntelliJ IDEA, create a new project.</li>
<li>Select the &quot;Java&quot; project type and click &quot;Next&quot;.</li>
<li>Select new gradle project (or maven)</li>
<li>Enter a project name and location, and click &quot;Finish&quot;.</li>
</ol>
<p>&lt;aside&gt;
💡 I’d like to include other instructions for other IDEs, but I mostly use IDEA. I buy a full license too. It is a great tool if you are professional developer. It is worth the money.</p>
<p>&lt;/aside&gt;</p>
<h2>Adding Mockito to the project via build.gradle or pom.xml</h2>
<p><strong>Adding Mockito to the project via build.gradle or pom.xml</strong></p>
<p>If you are using Gradle, add the following dependency to your <code>build.gradle</code> file:</p>
<p><strong>Code Gradle Dependencies</strong></p>
<pre><code class="language-groovy">// &lt;https://mvnrepository.com/artifact/org.mockito/mockito-core&gt;
testImplementation 'org.mockito:mockito-core:5.4.0'

</code></pre>
<p>If you are using Maven, add the following dependency to your <code>pom.xml</code> file:</p>
<p><strong>Maven pom.xml file Dependencies</strong></p>
<pre><code class="language-xml">&lt;!-- &lt;https://mvnrepository.com/artifact/org.mockito/mockito-core&gt; --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.mockito&lt;/groupId&gt;
    &lt;artifactId&gt;mockito-core&lt;/artifactId&gt;
    &lt;version&gt;5.4.0&lt;/version&gt;
    &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;

</code></pre>
<p>Once you have added Mockito to your project, you can start writing unit tests.</p>
<p>To use the <a href="https://mvnrepository.com/artifact/org.mockito/mockito-core">latest version of Mockito</a> go here and see what the latest version is.</p>
<h1>3. Basics of Mockito</h1>
<h2>How Mockito works</h2>
<p>Mockito is a Java testing library that allows developers to create mock objects in automated unit tests for test-driven development (TDD). It simplifies creating mocks by providing easy-to-use interfaces and reducing cognitive burdens.</p>
<p>Mockito uses a simple system of arranging behavior in a three-part &quot;Given-When-Then&quot; style when writing tests:</p>
<ul>
<li><strong>Given</strong> - Set up the system for the test by creating mock objects and defining behavior with stub methods.</li>
<li><strong>When</strong> - Invokes the method being tested on the class under test.</li>
<li><strong>Then</strong> - Asserts that specific results have occurred.</li>
</ul>
<p>In summary, Mockito offers a straightforward API to create and configure mock objects, making tests clean, concise, and easy to understand.</p>
<h2>Creating and using Mockito mock objects</h2>
<p>To create a mock object using Mockito, we use the <strong><code>mock()</code></strong> method from the Mockito library. Here's a basic example:</p>
<pre><code class="language-java">List mockedList = mock(List.class);
</code></pre>
<h2>Writing Simple tests with Mockito</h2>
<p>In this example, we create a mock object of the <strong><code>List</code></strong> class. You can also specify the class type if you want:</p>
<pre><code class="language-java">
List&lt;String&gt; mockedList = mock(List.class);
</code></pre>
<p>After we create a mock object, we can define its behavior. For instance, we can tell the mocked list to return a specific value when a method is invoked:</p>
<pre><code class="language-java">
when(mockedList.size()).thenReturn(10);
</code></pre>
<p>In this example, whenever the <strong><code>size()</code></strong> method is invoked on <strong><code>mockedList</code></strong>, it will return <strong><code>10</code></strong>.</p>
<p>Writing tests with Mockito typically follow the &quot;Arrange, Act, Assert&quot; pattern. Here's a basic example:</p>
<pre><code class="language-java">
import static org.mockito.Mockito.*;

@Test
public void testMockedList() {
    // Arrange
    List&lt;String&gt; mockedList = mock(List.class);
    when(mockedList.size()).thenReturn(10);

    // Act
    int size = mockedList.size();

    // Assert
    assertEquals(10, size);
    verify(mockedList, times(1)).size();
}

</code></pre>
<p>In this test, we:</p>
<ul>
<li><strong>Arrange</strong>: Create a mock object and define its behavior.</li>
<li><strong>Act</strong>: Invoke the method we want to test.</li>
<li><strong>Assert</strong>: Check that our mock object behaved as expected.</li>
</ul>
<p>The <strong><code>verify()</code></strong> method ensures that a method was called on a mock. In this case, we verify that the <strong><code>size()</code></strong> method was called exactly once on the <strong><code>mockedList</code></strong>.</p>
<p>This is a straightforward example. Mockito is robust and provides much more functionalities, such as argument matchers, spying on real objects, and more, but this should serve as a good starting point.</p>
<p>&lt;aside&gt;
💡 Get more information about Mockito</p>
<p>By mastering the basics of Mockito, you can write more efficient and scalable tests for your software. To learn more about Mockito, refer to the following resources:</p>
<ul>
<li>An Introduction to the Mockito Framework <a href="https://www.appsdeveloperblog.com/an-introduction-to-the-mockito-framework/">(appsDeveloperBlog)</a></li>
<li>Unit tests with Mockito - Tutorial - <a href="http://Vogella.com">Vogella.com</a> <a href="https://www.vogella.com/tutorials/Mockito/article.html">(Vogella tutorials)</a></li>
<li>Mockito Tutorial - Tutorialspoint <a href="https://www.tutorialspoint.com/mockito/index.htm">(Tutorialspoint3)</a></li>
<li>Mockito Tutorial: Mockito Framework for Mocking in Unit Testing - Software Testing Help <a href="https://www.softwaretestinghelp.com/mockito-tutorial/">(softwaretestinghelp)</a></li>
</ul>
<p>&lt;/aside&gt;</p>
<p>In summary, Mockito is a framework that simplifies software testing by allowing you to define the output of certain method calls. Here are the key points:</p>
<ol>
<li><strong>How it works:</strong> Mockito creates mock objects that simulate real objects. You define the behavior of these mock objects by specifying the output of specific method calls. Mockito then uses these mock objects to simulate the behavior of the real objects during testing.</li>
<li><strong>Creating and using mock objects:</strong> Use <strong><code>Mockito.mock()</code></strong> method to create a mock object. Then, specify the behavior of certain method calls. For example, you can use <strong><code>Mockito.when()</code></strong> method to specify the output of a method call.</li>
<li><strong>Writing simple tests:</strong> To write a simple test, create a mock object, specify the behavior of certain method calls, call the method you want to test and verify that the output is correct. Use the <strong><code>Mockito.verify()</code></strong> method to verify that a particular method was called on the mock object.</li>
</ol>


Key Concept | Description
-- | --
Unit testing | Unit testing is a software testing method that verifies whether individual units of source code comply with their design and coding standards.
Mockito | A Java mocking framework that enables you to create mock objects, which are simulated versions of real objects
HttpClient | A Java API that you can use to make HTTP requests that ships with Java.
CompletableFuture | A Java class that represents asynchronous tasks. It offers additional features compared to Futures, such as the ability to chain tasks and handle errors
Given-When-Then | A simple system of arranging behavior in when writing tests
Mockito.mock() | A method from the Mockito library used to create a mock object
Mockito.when() | A method from the Mockito library used to define the behavior of a mock object
Argument matcher | A method used to pass a range of argument values
Mockito.verify() | A method used to ensure that a method was called on a mock object
Test-driven development (TDD) | A software development process that relies on the repetition of a short development cycle
Composable | Refers to the ability to chain tasks together
Propagate the error | Refers to the passing of an error to the rest of your code if a task fails
Supplier | A functional interface that represents a supplier of results
Exceptional handling | The ability to deal with errors in any stage of the asynchronous computation
Pipeline | A sequence of stages through which a task passes


<p>Ok, now let’s cover testing the async call.</p>
<h3>A realistic example of using HttpClientMock to test OpenAIClient for Async calls</h3>
<pre><code class="language-java">package com.cloudurable.jai;

import com.cloudurable.jai.model.ClientResponse;
import com.cloudurable.jai.model.chat.*;
import com.cloudurable.jai.test.mock.HttpClientMock;
import io.nats.jparse.Json;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.net.http.HttpClient;
import java.net.http.HttpResponse;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;

/**
 * Tests for the OpenAIClient.
 */
class ChatClientAsyncTest {

    String basicChatResponseBody;
    String basicChatRequestBody;
    ChatRequest basicChatRequest;

    /**
     * Setup method to initialize the client, mock HttpClient,
     * and set up request and response data before each test.
     */
    @BeforeEach
    void before() {

        // Create the response body

        basicChatResponseBody = Json.niceJson(&quot;{\\n&quot; +
                &quot;  'id': 'chatcmpl-7U7eebdP0zrUDP36wBLvrjCYo7Bkw',\\n&quot; +
                &quot;  'object': 'chat.completion',\\n&quot; +
                &quot;  'created': 1687413620,\\n&quot; +
                &quot;  'model': 'gpt-3.5-turbo-0301',\\n&quot; +
                &quot;  'choices': [\\n&quot; +
                &quot;    {\\n&quot; +
                &quot;      'index': 0,\\n&quot; +
                &quot;      'message': {\\n&quot; +
                &quot;        'role': 'assistant',\\n&quot; +
                &quot;        'content': 'AI stands for artificial intelligence. It refers to the development of computer systems that can perform tasks that typically require human intelligence, such as visual perception, speech recognition, decision-making, and language translation. AI technologies include machine learning, deep learning, natural language processing, and robotics. With AI, machines can learn to recognize patterns in data and make decisions based on that analysis. AI is rapidly advancing and has the potential to significantly impact industries such as healthcare, finance, transportation, and manufacturing.'\\n&quot; +
                &quot;      },\\n&quot; +
                &quot;      'finish_reason': 'stop'\\n&quot; +
                &quot;    }\\n&quot; +
                &quot;  ],\\n&quot; +
                &quot;  'usage': {\\n&quot; +
                &quot;    'prompt_tokens': 12,\\n&quot; +
                &quot;    'completion_tokens': 97,\\n&quot; +
                &quot;    'total_tokens': 109\\n&quot; +
                &quot;  }\\n&quot; +
                &quot;}&quot;);

        // Create the request body.
       basicChatRequest = ChatRequest.builder()
               .setModel(&quot;gpt-3.5-turbo&quot;)
                .addMessage(Message.builder()
                        .setContent(&quot;What is AI?&quot;)
                        .setRole(Role.USER).build()
                )
                .build();

        basicChatRequestBody = ChatRequestSerializer.serialize(basicChatRequest);
    }

    /**
     * Test method to verify the behavior of the chatAsync method in the OpenAIClient.
     * This test mocks an asynchronous POST request to the /chat/completions endpoint and verifies
     * the response from the OpenAIClient chatAsync method.
     *
     * @throws Exception in case of errors
     */
    @Test
    void chatAsync() throws Exception {
        HttpClientMock httpClientMock;
        OpenAIClient client;

        httpClientMock = new HttpClientMock();
        client = OpenAIClient.builder().setApiKey(&quot;pk-123456789&quot;)
                .setHttpClient(httpClientMock).build();

        final HttpClientMock.RequestResponse requestResponse = httpClientMock
                .setResponsePostAsync(&quot;/chat/completions&quot;, 
                        basicChatRequestBody, basicChatResponseBody);

        final ClientResponse&lt;ChatRequest, ChatResponse&gt; response = client.chatAsync(basicChatRequest).get();

        assertFalse(response.getStatusMessage().isPresent());
        assertEquals(200, response.getStatusCode().orElse(-666));
        assertTrue(response.getResponse().isPresent());

        response.getResponse().ifPresent(chatResponse -&gt; {
            assertEquals(1, chatResponse.getChoices().size());
            assertEquals(&quot;AI stands for artificial intelligence. It refers to the development of computer &quot; +
                            &quot;systems that can perform tasks that typically require human intelligence, such as visual &quot; +
                            &quot;perception, speech recognition, decision-making, and language translation. AI technologies &quot; +
                            &quot;include machine learning, deep learning, natural language processing, and robotics.&quot; +
                            &quot; With AI, machines can learn to recognize patterns in data and make decisions based &quot; +
                            &quot;on that analysis. AI is rapidly advancing and has the potential to significantly &quot; +
                            &quot;impact industries such as healthcare, finance, transportation, and manufacturing.&quot;,
                    chatResponse.getChoices().get(0).getMessage().getContent());
        });

        HttpClient mock = httpClientMock.getMock();

        verify(mock, times(1))
                .sendAsync(requestResponse.getRequest(),
                HttpResponse.BodyHandlers.ofString());
    }
}
</code></pre>
<p>The above is also a real-world example taken from testing JAI, <a href="https://github.com/RichardHightower/jai">the Java Open AI API Client</a>.</p>
<p>This should seem familiar by now.</p>
<ol>
<li>The <code>ChatClientAsyncTest</code> class is the class that contains the test methods.</li>
<li>The <code>basicChatResponseBody</code> variable stores the JSON response body.</li>
<li>The <code>basicChatRequestBody</code> variable stores the JSON request body.</li>
<li>The <code>basicChatRequest</code> object is a ChatRequest object initialized with the request body.</li>
<li>The <code>before()</code> method initializes the client, mocks HttpClient, and sets up request and response data before each test.</li>
<li>The <code>chatAsync()</code> method mocks an asynchronous POST request to the <code>/chat/completions</code> endpoint and verifies the response from the OpenAIClient chatAsync method.</li>
<li>The <code>httpClientMock</code> object is a mock HttpClient object used to mock the HTTP requests.</li>
<li>The <code>client</code> object is an OpenAIClient object that is initialized with the API key and the mock HttpClient.</li>
<li>The <code>requestResponse</code> object is a HttpClientMock.RequestResponse object that stores the request and response data for the POST request.</li>
<li>The <code>response</code> object is a ClientResponse&lt;ChatRequest, ChatResponse&gt; object that stores the response from the chatAsync method.</li>
<li>The <code>verify()</code> statements verify the response from the chatAsync method.</li>
<li>The <code>verify()</code> statement verifies that the mock HttpClient was called once.</li>
</ol>
<p>&lt;aside&gt;
💡 Ask yourself: When writing tests with Mockito, did we use the &quot;Given-When-Then&quot; style? First, set up the test by creating mock objects and defining behavior with stub methods. Then, invoke the method being tested on the class under test. Finally, assert the results. Did we do this for this test? See if you can identify each step.</p>
<p>&lt;/aside&gt;</p>
<h1>Conclusion</h1>
<p>Remember the points we covered:</p>
<ul>
<li>Introduction
<ul>
<li>Description of the Mockito Framework</li>
<li>Importance of testing asynchronous code</li>
</ul>
</li>
<li>Setting up the Test Environment
<ul>
<li>Overview of the <code>ChatClientSyncTest</code> and <code>ChatClientAsyncTest</code> classes</li>
<li>Explanation of the <code>@BeforeEach</code> and <code>@Test</code> annotations</li>
<li>Description of the <code>before()</code> method</li>
</ul>
</li>
<li>Mockito</li>
<li>CompletableFutures</li>
<li>HttpClient</li>
<li>Testing Synchronous Calls with Mockito
<ul>
<li>Explanation of the <code>chat()</code> method</li>
<li>Declaration of local variables</li>
<li>Creation of <code>HttpClientMock</code> object</li>
<li>Verification of the response</li>
</ul>
</li>
<li>Testing Asynchronous Calls with Mockito
<ul>
<li>Explanation of the <code>chatAsync()</code> method</li>
<li>Declaration of local variables</li>
<li>Creation of <code>HttpClientMock</code> object</li>
<li>Verification of the response</li>
</ul>
</li>
</ul>
<p>In this developer notebook, we covered several topics related to testing with Mockito and asynchronous code. We began with an introduction to the Mockito framework and the importance of testing asynchronous code. We then discussed setting up the test environment, including an overview of the <code>ChatClientSyncTest</code> and <code>ChatClientAsyncTest</code> classes, an explanation of the <code>@BeforeEach</code> and <code>@Test</code> annotations, and a description of the <code>before()</code> method.</p>
<p>Next, we covered several important concepts related to testing, including <code>CompletableFutures</code> and the built-in Java <code>HttpClient</code>. We also discussed testing synchronous calls with <code>Mockito</code>, including an explanation of the <code>chat()</code> method, the declaration of local variables, the creation of the <code>HttpClientMock</code> object, and the verification of the response.</p>
<p>Finally, we covered testing asynchronous calls with Mockito, including an explanation of the <code>chatAsync()</code> method, the declaration of local variables, the creation of the <code>HttpClientMock</code> object, and the verification of the response.</p>
<p>Following the examples and explanations in this article, you should now understand how to use Mockito to test synchronous and asynchronous code and set up a test environment for your applications.</p>
<p>&lt;aside&gt;
💡 Remember: When writing tests with Mockito, you can arrange behavior in a &quot;Given-When-Then&quot; style. First, set up the system for the test by creating mock objects and defining behavior with stub methods. Then, invoke the method being tested on the class under test. Finally, assert that specific results have occurred.</p>
<p>&lt;/aside&gt;</p>
# Mockito to mock HttpClient and Completable Future

I was considering different frameworks for testing JAI, [[the Java Open AI API Client](https://github.com/RichardHightower/jai)](https://github.com/RichardHightower/jai), but I want a build that runs fast so that I can iterate on JAI quickly. While I thinking about [[JUnit](https://junit.org/junit5/)](https://junit.org/junit5/) unit test, I realized that I wanted to test via a mock of the `HttpClient` for speed. Before that, I considered several options, including:

- [[Testcontainers](https://www.testcontainers.org/)](https://www.testcontainers.org/)
- [[WireMock](https://wiremock.org/docs/standalone/docker/)](https://wiremock.org/docs/standalone/docker/)
- [[Combining WireMock and Testcontainers](https://github.com/wiremock/wiremock-testcontainers-java)](https://github.com/wiremock/wiremock-testcontainers-java)
- [[Awaitility documentation](https://github.com/awaitility/awaitility/wiki/Usage)](https://github.com/awaitility/awaitility/wiki/Usage)
- 

Ultimately, I decided to use [[Mockito](https://site.mockito.org/)](https://site.mockito.org/) and [[CompletableFuture](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/CompletableFuture.html)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/CompletableFuture.html) to create a mock HTTP client. Recently, I was on several projects that used WireMock and Testcontainers, and while useful for integration testing, the combination makes the unit testing crawl—too slow for my attention span. 

<aside>
💡 Wiremock, Testcontainers, and Awaitility are all possible topics for future developer notebook articles. I am interested in them and have used them quite a bit for other projects

</aside>

To set up my development environment, I downloaded and set up Java 11 and added `Mockito` to the project via `build.gradle`  (but since I often have to use Maven, I included instructions for pom.xml as well). I used `Mockito` to create mock objects and define their behavior, then used `CompletableFuture` with the `HttpClient` to make asynchronous HTTP requests. I also covered best practices for using `Mockito`, and practical applications of this knowledge.

This developer notebook entry provides a high-level overview of how to use `Mockito` and `CompletableFuture` in Java 11 to create a mock HTTP client. I also cover setting up your development environment, creating basic `Mockito` mock objects, and using `CompletableFuture` with the `HttpClient` to make asynchronous HTTP requests. The tutorial also covers best practices for using `Mockito`, common pitfalls to avoid, and practical applications of this knowledge. By the end of the tutorial, you will have a solid foundation in using `Mockito` to create mock objects and test your Java code effectively.

<aside>
💡 If you are an old Mockito pro, or perhaps you love EasyMock, I’d love to hear your ideas. Feel free to tell me that I am doing it wrong. 🙂 Constructive criticism is appreciated, and un-constructive criticism is tolerated.

</aside>

Let’s try to cover the following concepts. 

### 1. Overview

- Importance and benefits of unit testing in software engineering
- Introduction to Mockito and its use in creating mock objects
- Introduction to the HttpClient and CompletableFuture in Java 11
- Introduction to JSON and HTTP methods (POST, GET, etc.)

### 2. Setting up the environment

- Downloading and setting up Java 11
- Setting up the IDE
- Creating a new Java project
- Adding Mockito to the project via `build.gradle` or `pom.xml`

### 3. Basics of Mockito

- How Mockito works
- Creating and using Mockito mock objects
- Writing simple tests with Mockito

### 4. Basics of CompletableFuture

- How `CompletableFuture` works in Java
- Why and where to use CompletableFuture

### 5. Basics of HttpClient in Java 11

- Making simple HTTP requests
- Handling responses
- How to use CompletableFuture with the sendAsync method
- Error handling with CompletableFuture

### 7. Creating a Mock HttpClient

- Creating the HttpClientMock class that extends HttpClient
- Overriding HttpClient methods (send, sendAsync)

### 8. Mocking HttpClient methods with Mockito

- Mocking the send method to simulate a synchronous HTTP response
- Mocking the sendAsync method to simulate an asynchronous HTTP response

### 9. Mocking HTTP methods

- Mocking the GET method and interpreting the result
- Mocking the POST method, sending JSON data, and interpreting the result
- Avoid making actual network requests in unit tests
- Using **`when().thenReturn()`**
- Using **`Mockito.mock()`**

### 12. Practical Applications Using the HttpMock with JAI

- Improving software design using mocks
- Refactoring code to make it more testable
- Example scenarios where this knowledge can be applied

### 13. Conclusion and Next Steps

- Recap of what was covered in the tutorial
- Additional resources for learning

Ok, so let’s get started. 

# 1. Overview

## **Importance and benefits of unit testing in software engineering**

As you know, Unit testing is a best practice software engineering habit. Use it to test individual units of source code, such as functions or methods, to determine whether they meet their design and coding standards. Ensure the quality of your code base by identifying and fixing bugs early in the development process.

## **Introduction to Mockito and its use in creating mock objects**

Mockito is a Java mocking framework that enables you to create mock objects, i.e., simulated versions of real objects. Using Mockito can enhance the quality of your unit tests by reaching nooks and crannies that are hard to reach. We will use Mockito to reduce the tedious, time-consuming integration testing we must do if we didn’t have a way to mock classes.

## **Introduction to the HttpClient and CompletableFuture in Java 11**

The `HttpClient` is a Java API that you can use to make HTTP requests, and it comes with Java (finally! Woot!). The `CompletableFuture` is a Java class that represents asynchronous tasks. You use the `HttpClient` and `CompletableFuture` together to make asynchronous HTTP requests.  JAI, [[the Java Open AI API Client](https://github.com/RichardHightower/jai)](https://github.com/RichardHightower/jai), uses the `HttpClient`, and `CompletableFutures`. 

## **Introduction to JSON and HTTP methods (POST, GET, etc.)**

JSON is a simple format for exchanging data, and we use it for request bodies and response bodies, and it has become the sort or de facto standard. Since the Open AI  API uses JSON, and I am writing a Java Open AI API Client lib, we use JSON. HTTP is a protocol for transferring hypertext documents, such as web pages. HTTP methods are used to define the actions that can be performed on a resource. Some commonly used HTTP methods include POST, GET, PUT, and DELETE. (We use [[JParse to parse our JSON](https://github.com/nats-io/jparse)](https://github.com/nats-io/jparse) for JAI and the examples below. The author of JParse is one of my favorite developers.).

<aside>
💡 Technically Open AI API does not actually use compliant JSON because some of their payloads use numbers for attribute keys in objects, which is forbidden by the JSON spec, but unless you wrote multiple JSON parsers (streaming, byte array, UTF-8, event-based, recursive descent, index overlay, etc.), you might not know this. 😃

</aside>

# 2. Setting up the environment

You need to set up your development environment to use Mockito with HttpClient in Java 11 effectively. Here are the steps to follow:

1. **Download and set up Java 11 using SDKMAN:** SDKMAN is a tool that makes it easy to manage multiple versions of Java on your machine. To download and set up Java 11 using SDKMAN, follow the steps outlined in this tutorial [[Using SDK MAN](https://springframework.guru/using-sdkman-for-your-development-environment/)](https://springframework.guru/using-sdkman-for-your-development-environment/).
2. **Set up the IDE:** Choose an IDE that supports Java development, such as IntelliJ IDEA or Eclipse. Make sure that the IDE is configured to use Java 11. If you encounter any issues related to the Java version, refer to this Stack Overflow thread [[Stack Overflow Post](https://stackoverflow.com/questions/47457105/class-has-been-compiled-by-a-more-recent-version-of-the-java-environment)](https://stackoverflow.com/questions/47457105/class-has-been-compiled-by-a-more-recent-version-of-the-java-environment).
3. **Create a new Java project:** Create a new Java project in your IDE. You can use Maven or Gradle to manage dependencies and build your project. Refer to this AWS Cloud9 tutorial **[[3](https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-java.html)](https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-java.html)** for instructions on how to create a new Java project using Maven or Gradle.
4. **Add Mockito to the project via build.gradle or pom.xml:** Once you have created your Java project, add the Mockito dependency to your build file. If you are using Maven, add the following dependency to your pom.xml file:

## Downloading and setting up Java 11

**Download and set up Java 11 using SDKMAN:** SDKMAN is a tool that makes it easy to manage multiple versions of Java on your machine and other frameworks and tools. To download and set up Java [1](https://springframework.guru/using-sdkman-for-your-development-environment/)1 using SDKMAN, follow the steps outlined in this tutorial**[1](https://springframework.guru/using-sdkman-for-your-development-environment/)**.

**Downloading and setting up Java 11 using sdk man**

1. Install SDKMAN!: https://sdkman.io/.
2. Run the following command to install Java 11

```bash
# show list of java candidates from Amazon
% sdk list java | grep 11 | grep amzn
               |     | 11.0.19      | amzn    |            | 11.0.19-amzn        
               |     | 11.0.18      | amzn    |            | 11.0.18-amzn        
               |     | 11.0.17      | amzn    |            | 11.0.17-amzn        
# Install the latest Java 11 from Amazon 
% sdk install java 11.0.19-amzn
```

Brew and Chocolately are nice, but sdk-man is a must for managing Java compilers and build tools (etc.).

<aside>
💡 If you do a lot of JVM based projects, then please use SDK Man for maven, Java SDKs, Gradle, etc. Don’t use other package managers, because they are not as up to date.

</aside>

## Setting up the IDE and Creating a new Java project

Choose your favorite IDE and install it. For this tutorial, we will use IntelliJ IDEA.

**Creating a new Java project**

1. In IntelliJ IDEA, create a new project.
2. Select the "Java" project type and click "Next".
3. Select new gradle project (or maven)
4. Enter a project name and location, and click "Finish".

<aside>
💡 I’d like to include other instructions for other IDEs, but I mostly use IDEA. I buy a full license too. It is a great tool if you are professional developer. It is worth the money.

</aside>

## Adding Mockito to the project via build.gradle or pom.xml

**Adding Mockito to the project via build.gradle or pom.xml**

If you are using Gradle, add the following dependency to your `build.gradle` file:

**Code Gradle Dependencies**

```groovy
// https://mvnrepository.com/artifact/org.mockito/mockito-core
testImplementation 'org.mockito:mockito-core:5.4.0'

```

If you are using Maven, add the following dependency to your `pom.xml` file:

**Maven pom.xml file Dependencies**

```xml
<!-- https://mvnrepository.com/artifact/org.mockito/mockito-core -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.4.0</version>
    <scope>test</scope>
</dependency>

```

Once you have added Mockito to your project, you can start writing unit tests.

To use the [[latest version of Mockito](https://mvnrepository.com/artifact/org.mockito/mockito-core)](https://mvnrepository.com/artifact/org.mockito/mockito-core) go here and see what the latest version is. 

# 3. Basics of Mockito

## How Mockito works

Mockito is a Java testing library that allows developers to create mock objects in automated unit tests for test-driven development (TDD). It simplifies creating mocks by providing easy-to-use interfaces and reducing cognitive burdens.

Mockito uses a simple system of arranging behavior in a three-part "Given-When-Then" style when writing tests:

- **Given** - Set up the system for the test by creating mock objects and defining behavior with stub methods.
- **When** - Invokes the method being tested on the class under test.
- **Then** - Asserts that specific results have occurred.

In summary, Mockito offers a straightforward API to create and configure mock objects, making tests clean, concise, and easy to understand.

## Creating and using Mockito mock objects

To create a mock object using Mockito, we use the **`mock()`** method from the Mockito library. Here's a basic example:

```java
List mockedList = mock(List.class);
```

## Writing Simple tests with Mockito

In this example, we create a mock object of the **`List`** class. You can also specify the class type if you want:

```java

List<String> mockedList = mock(List.class);
```

After we create a mock object, we can define its behavior. For instance, we can tell the mocked list to return a specific value when a method is invoked:

```java

when(mockedList.size()).thenReturn(10);
```

In this example, whenever the **`size()`** method is invoked on **`mockedList`**, it will return **`10`**.

Writing tests with Mockito typically follow the "Arrange, Act, Assert" pattern. Here's a basic example:

```java

import static org.mockito.Mockito.*;

@Test
public void testMockedList() {
    // Arrange
    List<String> mockedList = mock(List.class);
    when(mockedList.size()).thenReturn(10);

    // Act
    int size = mockedList.size();

    // Assert
    assertEquals(10, size);
    verify(mockedList, times(1)).size();
}

```

In this test, we:

- **Arrange**: Create a mock object and define its behavior.
- **Act**: Invoke the method we want to test.
- **Assert**: Check that our mock object behaved as expected.

The **`verify()`** method ensures that a method was called on a mock. In this case, we verify that the **`size()`** method was called exactly once on the **`mockedList`**.

This is a straightforward example. Mockito is robust and provides much more functionalities, such as argument matchers, spying on real objects, and more, but this should serve as a good starting point.

<aside>
💡 Get more information about Mockito

By mastering the basics of Mockito, you can write more efficient and scalable tests for your software. To learn more about Mockito, refer to the following resources:

- An Introduction to the Mockito Framework [[(appsDeveloperBlog)](https://www.appsdeveloperblog.com/an-introduction-to-the-mockito-framework/)](https://www.appsdeveloperblog.com/an-introduction-to-the-mockito-framework/)
- Unit tests with Mockito - Tutorial - [Vogella.com](http://vogella.com/) [[(Vogella tutorials)](https://www.vogella.com/tutorials/Mockito/article.html)](https://www.vogella.com/tutorials/Mockito/article.html)
- Mockito Tutorial - Tutorialspoint [[(Tutorialspoint3)](https://www.tutorialspoint.com/mockito/index.htm)](https://www.tutorialspoint.com/mockito/index.htm)
- Mockito Tutorial: Mockito Framework for Mocking in Unit Testing - Software Testing Help [[(softwaretestinghelp)](https://www.softwaretestinghelp.com/mockito-tutorial/)](https://www.softwaretestinghelp.com/mockito-tutorial/)

</aside>

In summary, Mockito is a framework that simplifies software testing by allowing you to define the output of certain method calls. Here are the key points:

1. **How it works:** Mockito creates mock objects that simulate real objects. You define the behavior of these mock objects by specifying the output of specific method calls. Mockito then uses these mock objects to simulate the behavior of the real objects during testing.
2. **Creating and using mock objects:** Use **`Mockito.mock()`** method to create a mock object. Then, specify the behavior of certain method calls. For example, you can use **`Mockito.when()`** method to specify the output of a method call.
3. **Writing simple tests:** To write a simple test, create a mock object, specify the behavior of certain method calls, call the method you want to test and verify that the output is correct. Use the **`Mockito.verify()`** method to verify that a particular method was called on the mock object.

| Key Concept | Description |
| --- | --- |
| Unit testing | Unit testing is a software testing method that verifies whether individual units of source code comply with their design and coding standards. |
| Mockito | A Java mocking framework that enables you to create mock objects, which are simulated versions of real objects |
| HttpClient | A Java API that you can use to make HTTP requests that ships with Java. |
| CompletableFuture | A Java class that represents asynchronous tasks. It offers additional features compared to Futures, such as the ability to chain tasks and handle errors |
| Given-When-Then | A simple system of arranging behavior in when writing tests |
| Mockito.mock() | A method from the Mockito library used to create a mock object |
| Mockito.when() | A method from the Mockito library used to define the behavior of a mock object |
| Argument matcher | A method used to pass a range of argument values |
| Mockito.verify() | A method used to ensure that a method was called on a mock object |
| Test-driven development (TDD) | A software development process that relies on the repetition of a short development cycle |
| Composable | Refers to the ability to chain tasks together |
| Propagate the error | Refers to the passing of an error to the rest of your code if a task fails |
| Supplier | A functional interface that represents a supplier of results |
| Exceptional handling | The ability to deal with errors in any stage of the asynchronous computation |
| Pipeline | A sequence of stages through which a task passes |

<aside>
💡 How does Mockito actually work? Do they use reflection? Do they use [[bytecode](https://blogs.oracle.com/javamagazine/post/runtime-code-generation-with-byte-buddy)](https://blogs.oracle.com/javamagazine/post/runtime-code-generation-with-byte-buddy) generation and special [[classloaders](https://www.baeldung.com/java-classloaders)](https://www.baeldung.com/java-classloaders)? No. Not al all! It is all magic and witchcraft. They would likely all burn if this were done during the [[Salem Witch Trials](https://en.wikipedia.org/wiki/Salem_witch_trials)](https://en.wikipedia.org/wiki/Salem_witch_trials). Enjoy the magic! While it lasts!

</aside>

# **5. Basics of CompletableFuture**

## **How CompletableFuture Works in Java**

`CompletableFuture` is a class in the Java 8+ API that represents asynchronous tasks. It offers additional features compared to Futures, such as the ability to chain tasks and handle errors. `CompletableFuture` is a `Future` implementation that provides methods for asynchronous programming in Java. It was introduced in Java 8 and is the evolution of the Java `Future` API, providing a rich, functional, and fluent API for composing asynchronous computation.

## **Why and where to use CompletableFuture**

`CompletableFutures` can be used in various situations where you must perform asynchronous tasks. For example, you could use `CompletableFutures` to make HTTP requests, process database queries, or execute long-running tasks.

Here are some of the benefits of using `CompletableFuture`:

- **They are asynchronous.** This means that you can perform multiple tasks at the same time, which can improve the performance of your application.
- **They are composable.** This means you can chain tasks together, making your code more concise and easier to read.
- **They handle errors gracefully.** `CompletableFutures` will propagate the error to the rest of your code if a task fails.

## **Examples of using CompletableFuture**

Here are some examples of how you could use `CompletableFuture`:

- **Making HTTP requests.** You could use `CompletableFuture` to make HTTP requests in a non-blocking way.
- **Processing database queries.** You could use `CompletableFuture` to process database queries in a non-blocking way.
- **Executing long-running tasks.** You could use `CompletableFuture` to execute long-running tasks in a non-blocking way.

.

### How CompletableFuture Works in Java

`CompletableFuture` implements both `Future` and `CompletionStage` interfaces, extending the capabilities of the traditional `Future` API by adding a helpful set of operations for composing, combining, and executing tasks asynchronously.

A `CompletableFuture` object can be seen as a promise of a computation result in the future. Why didn’t they call it a Promise? One thread sets the value for the computation at some point, and other threads can wait for the computation to finish and retrieve the result.

<aside>
💡 Why didn’t they call a `CompletableFuture` a `Promise` instead? What is this JavaScript? We [[can’t call it that](https://github.com/advantageous/reakt)](https://github.com/advantageous/reakt)?! I knew this guy who wrote Promise lib for Java. He did it before [[Vert.x did it](https://vertx.io/docs/apidocs/io/vertx/core/Promise.html)](https://vertx.io/docs/apidocs/io/vertx/core/Promise.html). But he is a real troll. 🙂

</aside>

A simple usage of CompletableFuture would look like:

```java

CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // Long running task...
    return "Result";
});

// ... do some other tasks ...

// get() blocks until the Future completes for testing and integration
String result = future.get();

```

In this example, **`CompletableFuture.supplyAsync()`** is used to create a CompletableFuture, which executes a Supplier asynchronously in a separate thread.

### Why and Where to Use CompletableFuture

`CompletableFuture` is a tool used in modern Java applications to manage long-running tasks that typically block, particularly those involving IO operations like reading files or making network requests. It facilitates non-blocking, responsive applications, making them more efficient and faster.

<aside>
💡 Keep in mind this is long-running in computer [[speak](https://gist.github.com/jboner/2841832)](https://gist.github.com/jboner/2841832).

</aside>

`CompletableFuture` provides methods for chaining multiple stages of a task pipeline, where each stage executes upon completion of the previous stage. You can also combine multiple `CompletableFuture`s into a single `CompletableFuture`, which completes when all source futures are complete.

Moreover, `CompletableFuture` enables exceptional handling capabilities, allowing you to deal with errors at any stage of the asynchronous computation.

In summary, you should use `Promises`, umm, err,  `CompletableFuture` when executing tasks asynchronously, especially in IO-heavy applications, to make them more responsive and efficient.

<aside>
💡 Is CompletableFuture in your Future?

I’d say it is very Promising! Get it! 🙂 

At least until continuations become mainstream in the VM.

By mastering the basics of `CompletableFuture`, you can write more efficient and scalable code for asynchronous programming in Java. To learn more about `CompletableFuture`, please refer to the following resources. Here are some resources for learning about `CompletableFuture` in Java:

- [[Java CompletableFuture Tutorial with Examples](https://www.callicoder.com/java-8-completablefuture-tutorial/)](https://www.callicoder.com/java-8-completablefuture-tutorial/) - A comprehensive tutorial that covers the basics of `CompletableFuture`, how to create and use `CompletableFuture` objects, and examples of how to apply `CompletableFuture` to real-world scenarios.
- [[How to use CompletableFuture in Java? Example Tutorial](https://www.java67.com/2022/02/completablefuture-in-java-with-example.html?m=1)](https://www.java67.com/2022/02/completablefuture-in-java-with-example.html?m=1) - A brief overview of `CompletableFuture` and how to use it with examples.
- [[CompletableFuture in Java](https://www.javatpoint.com/completablefuture-in-java)](https://www.javatpoint.com/completablefuture-in-java) - A beginner's guide to `CompletableFuture` in Java.
- [[Guide To CompletableFuture](https://www.baeldung.com/java-completablefuture)](https://www.baeldung.com/java-completablefuture) - A comprehensive guide to `CompletableFuture`, including examples of how to use `CompletableFuture` with HTTP, databases, and more.
- [[CompletableFuture in Java with Examples](https://xperti.io/blogs/completablefuture-in-java/)](https://xperti.io/blogs/completablefuture-in-java/) - Tutorial that covers the basics of CompletableFuture and provides examples of how to use `CompletableFuture` in real-world scenarios.
- [[CompletableFuture: A new era of asynchronous programming](https://levelup.gitconnected.com/completablefuture-a-new-era-of-asynchronous-programming-86c2fe23e246)](https://levelup.gitconnected.com/completablefuture-a-new-era-of-asynchronous-programming-86c2fe23e246) - An introduction to `CompletableFuture` and how it can be used to write more efficient and scalable code.
</aside>

In summary, `CompletableFuture` is a Java class representing asynchronous tasks and offering async functionality on top of `Future`s. It can be used when asynchronous tasks are needed, such as making HTTP requests, processing database queries, or running lengthy tasks. We have explained how `CompletableFuture` works in Java, where and why to use it, and provided examples. We have also provided guidance on writing code to manage “long-running tasks” like IO operations.

Here are some key concepts to keep in mind about `CompletableFuture`.

| Key Concept | Description |
| --- | --- |
| CompletableFuture | A class in the Java 8+ API that represents asynchronous tasks. |
| Future | A Java interface that represents a computation that may not have been completed yet. |
| CompletionStage | An interface that extends Future and provides a set of methods for composing and combining asynchronous tasks. |
| Asynchronous programming | A programming model that enables the execution of non-blocking, concurrent code. |
| Chaining tasks | A technique used to execute tasks in sequential order. |
| Combining tasks | A technique used to execute multiple tasks concurrently and wait for all of them to complete before continuing. |
| Exception handling | The process of handling errors that occur during the execution of asynchronous tasks. |
| Supplier | A functional interface that represents a supplier of results. |
| Pipeline | A sequence of stages through which a task passes. |
| Propagate the error | Refers to passing an error to the rest of your code if a task fails. |
| Composable | Refers to the ability to chain tasks together. |
| CompletableFuture.supplyAsync() | A method used to create a CompletableFuture which executes a Supplier asynchronously in a separate thread. |
| CompletableFuture.thenApply() | A method used to apply a function to the result of a CompletableFuture. |
| CompletableFuture.thenCompose() | A method used to chain the output of one CompletableFuture to the input of another. |
| CompletableFuture.allOf() | A method used to combine multiple CompletableFutures into a single CompletableFuture that completes when all of the source futures are complete. |
| CompletableFuture.exceptionally() | A method used to handle exceptions that occur during the execution of a CompletableFuture. |
| CompletableFuture.handle() | A method used to handle both successful and exceptional results of a CompletableFuture. |
| CompletableFuture.join() | A method used to block until the result of a CompletableFuture is available. |
| CompletableFuture.anyOf() | A method used to combine multiple CompletableFutures into a single CompletableFuture that completes when any of the source futures complete. |
| CompletableFutures vs. callbacks | CompletableFutures offer a more concise and composable way to handle asynchronous tasks than callbacks. |

<aside>
💡 [[I like turtles.](https://www.youtube.com/watch?v=CMNry4PE93Y)](https://www.youtube.com/watch?v=CMNry4PE93Y)

</aside>

# 5**. Basics of HttpClient in Java 11**

## **Making simple HTTP requests**

Finally, Java got its very own HttpClient. It only took what, like, 15 years! The `HttpClient` class in Java 11 provides a simple way to make HTTP requests. You can use the `sendAsync()` method to request a simple HTTP. This method takes an `HttpRequest` object as an argument and returns a `CompletableFuture` object. The `CompletableFuture` object will be completed with the response from the HTTP request.

<aside>
💡 While Python and other languages always came with batteries included, sporting needed things like JSON parser and HTTPClients years before Java, you must remember when Java came out to the world, people were still paying for generic collections libs for C++ back when Java came with Java collections included. (Generics came later). James Gosling is a hero. Java has evolved into a batteries-included platform. It just took a while. I struggled when writing JAI, which HttpClient to use because there are so many good alternatives since Java only recently shipped with a decent one. I. would have picked Vert.x because that is my IO lib of choice. I like OKHttp too. I have used the Apache one on occasion. Initially, I decided to use the built-in one for now. But one day, I will want it to work more seamlessly in the Vert.x environment or Spring, and I might make the HttpClient implementation pluggable, but that is a conversation for another developer notebook.

</aside>

For example, the following code makes a simple HTTP GET request to the `https://www.google.com` URL:

**Simple HttpClient example**

```java
HttpClient httpClient = HttpClient.newBuilder().build();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://www.google.com"))
    .build();

CompletableFuture<HttpResponse<String>> future = httpClient.sendAsync(request);

try {
    HttpResponse<String> response = future.get();
    System.out.println(response.statusCode());
    System.out.println(response.body());
} catch (Exception e) {
    e.printStackTrace();
}

```

This code creates a `HttpClient` object, an `HttpRequest` object for the `https://www.google.com` URL, and calls the `sendAsync()` method on the `HttpClient` object. The `sendAsync()` method returns a `CompletableFuture` object, which is then used to get the response from the HTTP request.

**Handling responses**

The `HttpResponse` object returned by the `sendAsync()` method contains information about the response, such as the status code and the body. The `body()` method of the `HttpResponse` object can be used to get the body of the response.

For example, the following code prints the status code and the body of the response from the HTTP GET request made in the previous example:

**Using the future** 

```java
HttpResponse<String> response = future.get();

System.out.println(response.statusCode());
System.out.println(response.body());

```

This code prints the status code, and the body of the response from the HTTP GET request.

Here is a more extended example taken from our code base (the JAI, [[the Java Open AI API Client](https://github.com/RichardHightower/jai)](https://github.com/RichardHightower/jai) code base). 

**HttpClient example from JAI that uses send and sendAsync** 

```java
/**
 * Represents a client for interacting with the OpenAI API.
 */
public class OpenAIClient {

    private final HttpClient httpClient;

   ...

    /**
     * Sends a chat request to the OpenAI API and returns the client response.
     *
     * @param chatRequest The chat request to be sent.
     * @return The client response containing the chat request and the corresponding chat response.
     */
    public CompletableFuture<ClientResponse<ChatRequest, ChatResponse>> 
                                      chatAsync(final ChatRequest chatRequest) {

        final String jsonRequest = ChatRequestSerializer.serialize(chatRequest);
        final HttpRequest.Builder requestBuilder = 
                 createRequestBuilderWithBody("/chat/completions")
                 .POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
        final HttpRequest request = requestBuilder.build();

        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString())
           .thenApply(
           (Function<HttpResponse<String>, 
             ClientResponse<ChatRequest, ChatResponse>>) response -> {
                    return getChatRequestChatResponseClientSuccessResponse(
                              chatRequest, response);
                }).exceptionally(e -> 
                           getErrorResponseForChatRequest(e, chatRequest));

    }

    /**
     * Sends a chat request to the OpenAI API and returns the client response.
     *
     * @param chatRequest The chat request to be sent.
     * @return The client response containing the chat request and the corresponding chat response.
     */
    public ClientResponse<ChatRequest, ChatResponse> 
                 chat(final ChatRequest chatRequest) {

        final String jsonRequest = ChatRequestSerializer.serialize(chatRequest);
        final HttpRequest.Builder requestBuilder = 
                 createRequestBuilderWithBody("/chat/completions")
                .POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
        final HttpRequest request = requestBuilder.build();
        try {
            final HttpResponse<String> response = httpClient.send(request, 
                    HttpResponse.BodyHandlers.ofString());

            return getChatRequestChatResponseClientSuccessResponse(chatRequest, response);
        } catch (Exception e) {
            return getErrorResponseForChatRequest(e, chatRequest);
        }
    }
```

See [[OpenAIClient code](https://github.com/RichardHightower/jai/blob/main/src/main/java/com/cloudurable/jai/OpenAIClient.java)](https://github.com/RichardHightower/jai/blob/main/src/main/java/com/cloudurable/jai/OpenAIClient.java) for more details and an excellent example of using `HttpClient`.

Then to use the above class, you would do the following: 

Create the client

```java
// Create the client
final OpenAIClient client = OpenAIClient.builder().setApiKey(System.getenv("OPEN_AI_KEY")).build();
```

Create chat request

```java
        // Create the chat request
        final ChatRequest chatRequest = ChatRequest.builder().setModel("gpt-3.5-turbo")
                .addMessage(Message.builder().setContent("What is AI?").setRole(Role.USER).build())
                .build();
```

Invoke the client async for chat

```java
        // Call Open AI API with chat message
client.chatAsync(chatRequest).thenAccept(response -> {
      response.getResponse().ifPresent(chatResponse -> 
                    chatResponse.getChoices().forEach(System.out::println));
      response.getException().ifPresent(Throwable::printStackTrace);
      response.getStatusMessage().ifPresent(error -> 
                  System.out.printf("status message %s %d \n", error, 
                           response.getStatusCode().orElse(0)));
});
```

Invoke the client synchronously for chat

```java
// Call Open AI API with chat message
final ClientResponse<ChatRequest, ChatResponse> response = 
                                                      client.chat(chatRequest);

response.getResponse().ifPresent(
				chatResponse -> chatResponse.getChoices().forEach(System.out::println));
response.getException().ifPresent(Throwable::printStackTrace);
response.getStatusMessage().ifPresent(
		error -> 
			System.out.printf("status message %s %d \\n", error, 
                                      response.getStatusCode().orElse(0)))
```

Above we use the  `OpenAIClient` class to request the OpenAI API using the `chat` method. The `chat` method takes a `ChatRequest` object as an argument and returns a `ClientResponse` object containing a `ChatResponse` object and an optional exception. The JAI client uses HttpClient underneath the covers. 

The `ClientResponse` is used to retrieve the `ChatResponse`, which is used to retrieve a list of `Choice` objects f[[rom the Open AI API.](https://platform.openai.com/docs/api-reference/chat)](https://platform.openai.com/docs/api-reference/chat) If an exception is present in the `ClientResponse` object, it is printed to the console. Finally, a status message in the `ClientResponse` object is printed to the console along with the status code.

<aside>
💡 Want to learn more about HttpClient

By mastering the basics of HttpClient in Java 11, you can write more efficient and scalable code for sending HTTP requests and handling responses. To learn more about HttpClient in Java 11, refer to the following resources:

- [[HttpClient (Java SE 11 & JDK 11)](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html)](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html)
- [[Comparison of Java HTTP Clients](https://reflectoring.io/comparison-of-java-http-clients/)](https://reflectoring.io/comparison-of-java-http-clients/)
- [[Introduction to HTTP Client in Java 11](https://blog.knoldus.com/introduction-to-http-client-in-java-11/)](https://blog.knoldus.com/introduction-to-http-client-in-java-11/)
- [[Java HttpClient - Scaler Topics](https://www.scaler.com/topics/httpclient-java/)](https://www.scaler.com/topics/httpclient-java/)
- [[Introduction to the Java HTTP Client](https://openjdk.org/groups/net/httpclient/intro.html)](https://openjdk.org/groups/net/httpclient/intro.html)
</aside>

In conclusion, the `HttpClient` class in Java 11 provides a simple way to request HTTP. You can use the `sendAsync()` method to request a simple HTTP. This method takes an `HttpRequest` object as an argument and returns a `CompletableFuture` object. The `CompletableFuture` object will be completed with the response from the HTTP request. The `HttpResponse` object returned by the `sendAsync()` method contains information about the response, such as the status code and the body. The `body()` method of the `HttpResponse` object can be used to get the body of the response. You can use `CompletableFuture` is used to perform asynchronous tasks, which is perfect for making HTTP requests.

Here are some more concepts about the `HttpClient`.

| Key Concept | Description |
| --- | --- |
| HttpClient | A Java API that you can use to make HTTP requests |
| HttpRequest | An object that represents an HTTP request |
| HttpResponse | An object that represents an HTTP response |
| CompletableFuture | A Java class that represents asynchronous tasks |
| sendAsync() | A method used to make an asynchronous HTTP request |
| BodyPublishers | A class that provides various methods to create an HTTP request body |
| BodyHandlers | A class that provides various methods to handle an HTTP response body |
| GET, POST, PUT, DELETE, etc. | HTTP request methods |
| BasicAuthentication | A method used to authenticate an HTTP request using a username and password |
| SSLContext | A class that provides a way to configure SSL/TLS settings |
| Http2Client | A Java API that provides support for HTTP/2 |
| HttpResponse.BodyHandlers.ofString() | A method used to get the body of an HTTP response as a string |
| HttpRequest.Builder | A builder used to create an HTTP request |
| HttpRequest.BodyPublishers.ofString() | A method used to set the body of an HTTP request |
| HttpResponse.statusCode() | A method used to get the status code of an HTTP response |
| HttpResponse.headers() | A method used to get the headers of an HTTP response |
| HttpResponse.BodyHandlers.ofByteArray() | A method used to get the body of an HTTP response as a byte array |
| HttpResponse.BodyHandlers.ofInputStream() | A method used to get the body of an HTTP response as an input stream |
| HttpResponse.BodyHandlers.ofFile() | A method used to get the body of an HTTP response as a file |
| HttpResponse.BodyHandlers.discarding() | A method used to discard the body of an HTTP response |
| HttpRequest.BodyPublishers.ofFile() | A method used to set the body of an HTTP request from a file |
| HttpRequest.BodyPublishers.ofByteArray() | A method used to set the body of an HTTP request from a byte array |
| HttpRequest.BodyPublishers.ofInputStream() | A method used to set the body of an HTTP request from an input stream |
| HttpRequest.BodyPublishers.noBody() | A method used to create an HTTP request with no body |
| HttpResponse.BodyHandlers.ofString(Charset charset) | A method used to get the body of an HTTP response as a string with a specific charset |
| HttpClient.Version.HTTP_1_1 | A constant representing the HTTP/1.1 protocol version |
| HttpClient.Version.HTTP_2 | A constant representing the HTTP/2 protocol version |
| HttpResponse.BodySubscribers.ofByteArray() | A method used to subscribe to the body of an HTTP response as a byte array |
| HttpResponse.BodySubscribers.ofFile() | A method used to subscribe to the body of an HTTP response as a file |
| HttpResponse.BodySubscribers.ofInputStream() | A method used to subscribe to the body of an HTTP response as an input stream |
| HttpResponse.BodySubscribers.discarding() | A method used to subscribe to the body of an HTTP response and discard it |
| HttpTimeoutException | An exception that is thrown when an HTTP request times out |
| HttpRequest.Builder.header() | A method used to add a header to an HTTP request |
| HttpRequest.Builder.method() | A method used to set the HTTP request method |
| HttpRequest.Builder.uri() | A method used to set the URI of an HTTP request |
| HttpResponse.BodyHandlers.ofFile(Path file) | A method used to get the body of an HTTP response as a file and save it to a specific path |
| HttpResponse.BodyHandlers.ofString(Decoder decoder) | A method used to get the body of an HTTP response as a string with a specific decoder |
| HttpResponse.BodyHandlers.ofString(StandardCharsets charset) | A method used to get the body of an HTTP response as a string with a specific charset |
| HttpResponse.BodyHandlers.ofLines() | A method used to get the body of an HTTP response as a stream of lines |
| HttpResponse.BodySubscribers.fromSubscriber(Flow.Subscriber<? super List<ByteBuffer>> subscriber) | A method used to subscribe to the body of an HTTP response as a list of byte buffers |

### **7. Creating a Mock HttpClient**

Now that we introduced the concepts and did a background on `Mockito`, `HttpClient` and [`CompletableFuture](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/CompletableFuture.html).`  Let’s get right down to and create our `HttpClientMock`.

**Creating the HttpClientMock class that extends HttpClient**

To create a mock HttpClient, you can create a class that extends the `HttpClient` class. For example, the following code creates a `HttpClientMock` class that extends the `HttpClient` class.

1. The class extends the `HttpClient` class.
2. Its constructor takes no arguments and creates a mock `HttpClient` instance.
3. Several methods allow you to set up mocked responses for various request types, including synchronous and asynchronous POST and PUT requests.
4. The `HttpResponseBuilder` class is a static inner class that provides a builder for creating mock `HttpResponse` instances for testing.

Here is an example of how to use the `HttpClientMock` class:

**Using HttpClientMock sync**

```java
HttpClientMock httpClientMock = new HttpClientMock();

// Set up a mocked response for a synchronous POST request.
httpClientMock.setResponsePost("/path/to/resource", 
               "request body", "response body");

// Make a synchronous POST request.
HttpResponse<String> response = httpClientMock.send(
         HttpRequest.newBuilder().uri(URI.create("/path/to/resource"))
            .POST(HttpRequest.BodyPublishers.ofString("request body")).build(),  
         HttpResponse.BodyHandlers.ofString());

// The response will have the body "response body".
System.out.println(response.body());

```

**Using HttpClientMock async**

```java
HttpClientMock httpClientMock = new HttpClientMock();

// Set up a mocked response for a synchronous POST request.
httpClientMock.setResponsePostAsync("/path/to/resource", 
               "request body", "response body");

// Make a synchronous POST request.
HttpResponse<String> response = httpClientMock.sendAsync(
         HttpRequest.newBuilder().uri(URI.create("/path/to/resource"))
            .POST(HttpRequest.BodyPublishers.ofString("request body")).build(),  
         HttpResponse.BodyHandlers.ofString()).get();

// The response will have the body "response body".
System.out.println(response.body());
```

**Overriding HttpClient methods (send, sendAsync)**

The `HttpClientMock` class overrides the `sendAsync()` method. The `sendAsync()` method is used to make an asynchronous HTTP request. The `HttpClientMock` class's `sendAsync()` method's implementation returns the `CompletableFuture` object configured in the `setResponsePost`.

This **`HttpClientMock`** class is used to create a mocked instance of HttpClient for testing purposes. Here's a step-by-step breakdown of its operations:

**Initialization**: The constructor **`HttpClientMock()`** creates a mocked HttpClient instance, **`mockClient`**, using Mockito's **`mock()`** function. This instance is used throughout the class to stub its behavior.

```java
public class HttpClientMock extends HttpClient {
    private final String apiEndpoint = "https://api.openai.com/v1/";
    protected HttpClient mockClient;
    /**
     * Constructor for HttpClientMock, creating a mock HttpClient instance.
     */
    public HttpClientMock() {
        mockClient = mock(HttpClient.class);
    }
```

**Setting up the responses**: The class provides several methods for setting up mock responses for different HTTP requests (POST and PUT, both synchronous and asynchronous). These methods (**`setResponsePost()`**, **`setResponsePut()`**, **`setResponsePostAsync()`**, and **`setResponsePutAsync()`**) receive the request path, request body, and expected response body as parameters. Inside these methods:

- An HttpRequest.Builder is created with the specified path and headers.
- The request method (POST or PUT) and the request body are set on the builder.
- A mock HttpResponse is created using a **`HttpResponseBuilder`**, setting the response body, and other properties (like status code and content type).
- The **`send()`** or **`sendAsync()`** method of the **`mockClient`** is then stubbed to return the mock response when called with the constructed HttpRequest.
- For **`setResponsePut()`** and **`setResponsePutAsync()`**, verification of the **`send()`** method of **`mockClient`** is also added to check that it is called at least once.
- The method returns the current HttpClientMock instance to allow method chaining.

The whole idea here is to make it easier to test our JAI Client, which is an HttpClient, without getting too bogged down in Mockito on every test.

### HttpClientMock setResponsePut/Post[Aync] methods

```java
public class HttpClientMock extends HttpClient {
    ....
    /**
     * Set up a mocked response for a synchronous POST request.
     *
     * @param path the request path
     * @param requestBody the request body as a String
     * @param responseBody the response body as a String
     * @return this RequestResponse instance
     * @throws Exception in case of errors
     */
    public RequestResponse setResponsePost(String path, String requestBody, String responseBody) throws Exception{
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody(path);
        requestBuilder.POST(HttpRequest.BodyPublishers.ofString(requestBody));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpResponseBuilder().setBody(responseBody).build();
        when(mockClient.send(request, HttpResponse.BodyHandlers.ofString())).thenReturn(response);
        return new RequestResponse(request, response);
    }

    /**
     * Set up a mocked response for a asynchronous POST request.
     *
     * @param path the request path
     * @param requestBody the request body as a String
     * @param responseBody the response body as a String
     * @return this HttpClientMock instance
     * @throws Exception in case of errors
     */
    public RequestResponse setResponsePostAsync(String path, String requestBody, String responseBody) throws Exception{
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody(path);
        requestBuilder.POST(HttpRequest.BodyPublishers.ofString(requestBody));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpResponseBuilder().setBody(responseBody).build();
        final CompletableFuture<HttpResponse<String>> future = CompletableFuture.supplyAsync(() -> response);
        when(mockClient.sendAsync(request, HttpResponse.BodyHandlers.ofString())).thenReturn(future);
        return new RequestResponse(request, response);
    }
```

**Helper methods**: The **`createRequestBuilderWithBody()`** method creates a basic HttpRequest.Builder with some default headers and the given request path. The **`httpResponseBuilder()`** method provides a new instance of the inner **`HttpResponseBuilder`** class.

### HttpClientMock createRequestBuilderWithBody and httpResponseBuilder

```java
public class HttpClientMock extends HttpClient {
    ....

    /**
     * Helper method to create a request builder with default headers and given path.
     *
     * @param path the request path
     * @return HttpRequest.Builder instance
     */
    private HttpRequest.Builder createRequestBuilderWithBody(final String path) {
        return HttpRequest.newBuilder()
                .header("Authorization", "Bearer " + "pk-123456789")
                .header("Content-Type", "application/json")
                .uri(URI.create(apiEndpoint + path));
    }

    /**
     * Get an instance of HttpResponseBuilder.
     *
     * @return HttpResponseBuilder instance
     */
    public static HttpResponseBuilder httpResponseBuilder() {
        return new HttpResponseBuilder();
    }
```

**HttpResponseBuilder**: This is an inner static class for building mock HttpResponse instances. It's a simple builder pattern implementation with some default values. The **`build()`** method creates a mock HttpResponse instance and stubs the **`statusCode()`** and **`body()`** methods to return the set values.

### HttpClientMock HttpResponseBuilder

```java
public class HttpClientMock extends HttpClient {
    ....
   
   /**
     * HttpResponseBuilder is a builder for creating mock HttpResponse instances for testing.
     */
    public static class HttpResponseBuilder {
        private HttpResponseBuilder(){}

        private String contentType = "application/json";
        private int statusCode = 200;

        private String body = "null";

        public String getBody() {
            return body;
        }

        public HttpResponseBuilder setBody(String body) {
            this.body = body;
            return this;
        }

        public String getContentType() {
            return contentType;
        }

        public HttpResponseBuilder setContentType(String contentType) {
            this.contentType = contentType;
            return this;
        }

        public int getStatusCode() {
            return statusCode;
        }

        public HttpResponseBuilder setStatusCode(int statusCode) {
            this.statusCode = statusCode;
            return this;
        }

        public HttpResponse<String> build() {

            final HttpResponse<String> mockResponse = mock(HttpResponse.class);
            when(mockResponse.statusCode()).thenReturn(this.getStatusCode());
            when(mockResponse.body()).thenReturn(this.getBody());
            return mockResponse;
        }
    }
```

**Overridden methods**: The class overrides all the methods of the HttpClient class to forward the calls to the **`mockClient`**. This includes methods related to configurations like **`connectTimeout()`**, **`followRedirects()`**, **`proxy()`**, and others, as well as the **`send()`** and **`sendAsync()`** methods used for making HTTP requests.

```java
public class HttpClientMock extends HttpClient {
    ....
    
   /**
     * Constructor for HttpClientMock, creating a mock HttpClient instance.
     */
    public HttpClientMock() {
        mockClient = mock(HttpClient.class);
    }

    @Override
    public Optional<CookieHandler> cookieHandler() {
        return mockClient.cookieHandler();
    }

    @Override
    public Optional<Duration> connectTimeout() {
        return mockClient.connectTimeout();
    }

    @Override
    public Redirect followRedirects() {
        return mockClient.followRedirects();
    }

    @Override
    public Optional<ProxySelector> proxy() {
        return mockClient.proxy();
    }

    @Override
    public SSLContext sslContext() {
        return mockClient.sslContext();
    }

    @Override
    public SSLParameters sslParameters() {
        return mockClient.sslParameters();
    }

    @Override
    public Optional<Authenticator> authenticator() {
        return mockClient.authenticator();
    }

    @Override
    public Version version() {
        return mockClient.version();
    }

    @Override
    public Optional<Executor> executor() {
        return mockClient.executor();
    }

    @Override
    public <T> HttpResponse<T> send(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler) throws IOException, InterruptedException {
        return mockClient.send(request, responseBodyHandler);
    }

    @Override
    public <T> CompletableFuture<HttpResponse<T>> sendAsync(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler) {
        return mockClient.sendAsync(request, responseBodyHandler);
    }

    @Override
    public <T> CompletableFuture<HttpResponse<T>> sendAsync(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler,
                                                            HttpResponse.PushPromiseHandler<T> pushPromiseHandler) {
        return mockClient.sendAsync(request, responseBodyHandler, pushPromiseHandler);
    }
}
```

Using this class, you can easily set up a mock HttpClient in your tests and define its behavior for specific requests. This is useful when isolating your tests from the actual HTTP layer, for example, to avoid making genuine HTTP requests in unit tests.

### Complete code Listing for HttpClientMock that uses Mockito (complete for now)

```java
package com.cloudurable.jai.test.mock;

import javax.net.ssl.SSLContext;
import javax.net.ssl.SSLParameters;
import java.io.IOException;
import java.net.Authenticator;
import java.net.CookieHandler;
import java.net.ProxySelector;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executor;

import static org.mockito.Mockito.*;

/**
 * HttpClientMock extends HttpClient for creating a mock HttpClient useful for testing.
 * It provides a set of methods to set up responses for various request types including synchronous and asynchronous POST and PUT requests.
 */
public class HttpClientMock extends HttpClient {
    private final String apiEndpoint = "https://api.openai.com/v1/";
    protected HttpClient mockClient;

    public HttpClient getMock() {
        return mockClient;
    }

    public static class RequestResponse {
        private final HttpResponse<String> response;
        private final HttpRequest request;

        public RequestResponse(HttpRequest request, HttpResponse<String> response) {
            this.response = response;
            this.request = request;
        }

        public HttpResponse<String> getResponse() {
            return response;
        }

        public HttpRequest getRequest() {
            return request;
        }
    }

    /**
     * Set up a mocked response for a synchronous POST request.
     *
     * @param path the request path
     * @param requestBody the request body as a String
     * @param responseBody the response body as a String
     * @return this RequestResponse instance
     * @throws Exception in case of errors
     */
    public RequestResponse setResponsePost(String path, String requestBody, String responseBody) throws Exception{
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody(path);
        requestBuilder.POST(HttpRequest.BodyPublishers.ofString(requestBody));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpResponseBuilder().setBody(responseBody).build();
        when(mockClient.send(request, HttpResponse.BodyHandlers.ofString())).thenReturn(response);
        return new RequestResponse(request, response);
    }

    /**
     * Set up a mocked response for a asynchronous POST request.
     *
     * @param path the request path
     * @param requestBody the request body as a String
     * @param responseBody the response body as a String
     * @return this HttpClientMock instance
     * @throws Exception in case of errors
     */
    public RequestResponse setResponsePostAsync(String path, String requestBody, String responseBody) throws Exception{
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody(path);
        requestBuilder.POST(HttpRequest.BodyPublishers.ofString(requestBody));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpResponseBuilder().setBody(responseBody).build();
        final CompletableFuture<HttpResponse<String>> future = CompletableFuture.supplyAsync(() -> response);
        when(mockClient.sendAsync(request, HttpResponse.BodyHandlers.ofString())).thenReturn(future);
        return new RequestResponse(request, response);
    }

    /**
     * Helper method to create a request builder with default headers and given path.
     *
     * @param path the request path
     * @return HttpRequest.Builder instance
     */
    private HttpRequest.Builder createRequestBuilderWithBody(final String path) {
        return HttpRequest.newBuilder()
                .header("Authorization", "Bearer " + "pk-123456789")
                .header("Content-Type", "application/json")
                .uri(URI.create(apiEndpoint + path));
    }

    /**
     * Get an instance of HttpResponseBuilder.
     *
     * @return HttpResponseBuilder instance
     */
    public static HttpResponseBuilder httpResponseBuilder() {
        return new HttpResponseBuilder();
    }

    /**
     * HttpResponseBuilder is a builder for creating mock HttpResponse instances for testing.
     */
    public static class HttpResponseBuilder {
        private HttpResponseBuilder(){}

        private String contentType = "application/json";
        private int statusCode = 200;

        private String body = "null";

        public String getBody() {
            return body;
        }

        public HttpResponseBuilder setBody(String body) {
            this.body = body;
            return this;
        }

        public String getContentType() {
            return contentType;
        }

        public HttpResponseBuilder setContentType(String contentType) {
            this.contentType = contentType;
            return this;
        }

        public int getStatusCode() {
            return statusCode;
        }

        public HttpResponseBuilder setStatusCode(int statusCode) {
            this.statusCode = statusCode;
            return this;
        }

        public HttpResponse<String> build() {

            final HttpResponse<String> mockResponse = mock(HttpResponse.class);
            when(mockResponse.statusCode()).thenReturn(this.getStatusCode());
            when(mockResponse.body()).thenReturn(this.getBody());
            return mockResponse;
        }
    }

    /**
     * Constructor for HttpClientMock, creating a mock HttpClient instance.
     */
    public HttpClientMock() {
        mockClient = mock(HttpClient.class);
    }

    @Override
    public Optional<CookieHandler> cookieHandler() {
        return mockClient.cookieHandler();
    }

    @Override
    public Optional<Duration> connectTimeout() {
        return mockClient.connectTimeout();
    }

    @Override
    public Redirect followRedirects() {
        return mockClient.followRedirects();
    }

    @Override
    public Optional<ProxySelector> proxy() {
        return mockClient.proxy();
    }

    @Override
    public SSLContext sslContext() {
        return mockClient.sslContext();
    }

    @Override
    public SSLParameters sslParameters() {
        return mockClient.sslParameters();
    }

    @Override
    public Optional<Authenticator> authenticator() {
        return mockClient.authenticator();
    }

    @Override
    public Version version() {
        return mockClient.version();
    }

    @Override
    public Optional<Executor> executor() {
        return mockClient.executor();
    }

    @Override
    public <T> HttpResponse<T> send(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler) throws IOException, InterruptedException {
        return mockClient.send(request, responseBodyHandler);
    }

    @Override
    public <T> CompletableFuture<HttpResponse<T>> sendAsync(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler) {
        return mockClient.sendAsync(request, responseBodyHandler);
    }

    @Override
    public <T> CompletableFuture<HttpResponse<T>> sendAsync(HttpRequest request, HttpResponse.BodyHandler<T> responseBodyHandler,
                                                            HttpResponse.PushPromiseHandler<T> pushPromiseHandler) {
        return mockClient.sendAsync(request, responseBodyHandler, pushPromiseHandler);
    }
}
```

In conclusion, the `HttpClientMock` class is a valuable tool for creating a mocked instance of HttpClient for testing purposes. It provides methods for setting up mock responses for different HTTP requests, including synchronous and asynchronous POST and PUT requests. By using this class, developers can test their code without making actual HTTP requests, thus reducing the reliance on external APIs, and writing faster unit tests. 

Here are some key concepts about `HttpClientMock`. 

| Key Concepts | Description |
| --- | --- |
| HttpClientMock | A class extending HttpClient to create a mock instance for testing |
| mockClient | The mocked HttpClient instance used to stub HTTP requests |
| setResponsePost | Method to set up a mocked response for a synchronous POST request |
| setResponsePostAsync | Method to set up a mocked response for an asynchronous POST request |
| createRequestBuilderWithBody | Helper method to create a HttpRequest.Builder with default headers and a given path |
| httpResponseBuilder | Static method to get an instance of HttpResponseBuilder |
| HttpResponseBuilder | Inner static class to build mock HttpResponse instances for testing |
| cookieHandler, connectTimeout, followRedirects, proxy, sslContext, authenticator, version, executor | Overridden methods that forward calls to mockClient |
| send, sendAsync | Overridden methods for making HTTP requests that forward calls to mockClient |

Now, let’s cover a more realistic example of using HttpClientMock to test OpenAIClient

### A realistic example of using HttpClientMock to test OpenAIClient for sync calls

```java
package com.cloudurable.jai;

import com.cloudurable.jai.model.ClientResponse;
import com.cloudurable.jai.model.chat.*;
import com.cloudurable.jai.test.mock.HttpClientMock;
import io.nats.jparse.Json;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.net.http.HttpClient;
import java.net.http.HttpResponse;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;

/**
 * Tests for the OpenAIClient.
 */
class ChatClientSyncTest {

    String basicChatResponseBody;
    String basicChatRequestBody;
    ChatRequest basicChatRequest;

    /**
     * Test method to verify the behavior of the chat method in the OpenAIClient.
     * This test mocks a POST request to the /chat/completions endpoint and verifies
     * the response from the OpenAIClient chat method.
     *
     * @throws Exception in case of errors
     */
    @Test
    void chat() throws Exception {

        HttpClientMock httpClientMock;
        OpenAIClient client;

        httpClientMock = new HttpClientMock();
        client = OpenAIClient.builder().setApiKey("pk-123456789").setHttpClient(httpClientMock).build();

        //Mock it
        final HttpClientMock.RequestResponse requestResponse = httpClientMock.setResponsePost("/chat/completions", basicChatRequestBody, basicChatResponseBody);

        final ClientResponse<ChatRequest, ChatResponse> response = client.chat(basicChatRequest);

        assertFalse(response.getStatusMessage().isPresent());
        assertEquals(200, response.getStatusCode().orElse(-666));
        assertTrue(response.getResponse().isPresent());

        response.getResponse().ifPresent(chatResponse -> {
            assertEquals(1, chatResponse.getChoices().size());
            assertEquals("AI stands for artificial intelligence. It refers to the development of computer systems that can perform tasks that typically require human intelligence, such as visual perception, speech recognition, decision-making, and language translation. AI technologies include machine learning, deep learning, natural language processing, and robotics. With AI, machines can learn to recognize patterns in data and make decisions based on that analysis. AI is rapidly advancing and has the potential to significantly impact industries such as healthcare, finance, transportation, and manufacturing.",
                    chatResponse.getChoices().get(0).getMessage().getContent());
        });

        HttpClient mock = httpClientMock.getMock();

        verify(mock, times(1)).send(requestResponse.getRequest(), HttpResponse.BodyHandlers.ofString());

    }

    /**
     * Setup method to initialize the client, mock HttpClient,
     * and set up request and response data before each test.
     */
    @BeforeEach
    void before() {

        // Create the response body

        basicChatResponseBody = Json.niceJson("{\n" +
                "  'id': 'chatcmpl-7U7eebdP0zrUDP36wBLvrjCYo7Bkw',\n" +
                "  'object': 'chat.completion',\n" +
                "  'created': 1687413620,\n" +
                "  'model': 'gpt-3.5-turbo-0301',\n" +
                "  'choices': [\n" +
                "    {\n" +
                "      'index': 0,\n" +
                "      'message': {\n" +
                "        'role': 'assistant',\n" +
                "        'content': 'AI stands for artificial intelligence. It refers to the development of computer systems that can perform tasks that typically require human intelligence, such as visual perception, speech recognition, decision-making, and language translation. AI technologies include machine learning, deep learning, natural language processing, and robotics. With AI, machines can learn to recognize patterns in data and make decisions based on that analysis. AI is rapidly advancing and has the potential to significantly impact industries such as healthcare, finance, transportation, and manufacturing.'\n" +
                "      },\n" +
                "      'finish_reason': 'stop'\n" +
                "    }\n" +
                "  ],\n" +
                "  'usage': {\n" +
                "    'prompt_tokens': 12,\n" +
                "    'completion_tokens': 97,\n" +
                "    'total_tokens': 109\n" +
                "  }\n" +
                "}");

        // Create the request body.
        basicChatRequest = ChatRequest.builder().setModel("gpt-3.5-turbo")
                .addMessage(Message.builder().setContent("What is AI?").setRole(Role.USER).build())
                .build();

        basicChatRequestBody = ChatRequestSerializer.serialize(basicChatRequest);
    }

}
```

The above example is taken from actually testing JAI, [the Java Open AI API Client](https://github.com/RichardHightower/jai).

Ok, that is a lot of code. Let’s break it down step by step. 

This code is a test class for the **`ChatClientSync`** class, which is a good example of using our new **`HttpClientMock`**. The purpose of this test class is to verify the behavior of the **`chat`** method in the **`OpenAIClient`** class.

Let's go through the code step by step:

The **`ChatClientSyncTest`** class is declared, which will contain the test methods.

Inside the class, there are several member variables declared:

- **`basicChatResponseBody`**: This variable stores a JSON string representing a sample response from the chat API.
- **`basicChatRequestBody`**: This variable stores a JSON string representing a sample request to the chat API.
- **`basicChatRequest`**: This variable stores an instance of the **`ChatRequest`** class, representing a chat request object that is used to invoke the client during the test.

```java
class ChatClientSyncTest {

    String basicChatResponseBody;
    String basicChatRequestBody;
    ChatRequest basicChatRequest;
```

The **`@BeforeEach`** annotation marks the following method **`before()`** as a setup method that will be executed before each test.

The **`before()`** method initializes the member variables used in the tests:

- The **`basicChatResponseBody`** variable is assigned a JSON string representing a sample response from the chat API.
- The **`basicChatRequest`** variable is assigned an instance of the **`ChatRequest`** class, representing a sample chat request object.
- The **`basicChatRequestBody`** variable is assigned the serialized JSON representation of the **`basicChatRequest`** object using a **`ChatRequestSerializer`** class.

```java

    /**
     * Setup method to initialize the client, mock HttpClient,
     * and set up request and response data before each test.
     */
    @BeforeEach
    void before() {

        // Create the response body

        basicChatResponseBody = Json.niceJson("{\n" +
                "  'id': 'chatcmpl-7U7eebdP0zrUDP36wBLvrjCYo7Bkw',\n" +
                "  'object': 'chat.completion',\n" +
                "  'created': 1687413620,\n" +
                "  'model': 'gpt-3.5-turbo-0301',\n" +
                "  'choices': [\n" +
                "    {\n" +
                "      'index': 0,\n" +
                "      'message': {\n" +
                "        'role': 'assistant',\n" +
                "        'content': 'AI stands for artificial intelligence. It refers to the development of computer systems that can perform tasks that typically require human intelligence, such as visual perception, speech recognition, decision-making, and language translation. AI technologies include machine learning, deep learning, natural language processing, and robotics. With AI, machines can learn to recognize patterns in data and make decisions based on that analysis. AI is rapidly advancing and has the potential to significantly impact industries such as healthcare, finance, transportation, and manufacturing.'\n" +
                "      },\n" +
                "      'finish_reason': 'stop'\n" +
                "    }\n" +
                "  ],\n" +
                "  'usage': {\n" +
                "    'prompt_tokens': 12,\n" +
                "    'completion_tokens': 97,\n" +
                "    'total_tokens': 109\n" +
                "  }\n" +
                "}");

        // Create the request body.
        basicChatRequest = ChatRequest.builder().setModel("gpt-3.5-turbo")
                .addMessage(Message.builder().setContent("What is AI?")
                .setRole(Role.USER).build())
                .build();

        basicChatRequestBody = ChatRequestSerializer.serialize(basicChatRequest);
    }
```

The **`@Test`** annotation marks the following method **`chat()`** as a test method. This method will verify the behavior of the **`chat`** method in the **`OpenAIClient`** class.

The **`chat()`** test method begins by declaring local variables **`httpClientMock`** (our new An instance of our new `HttpClientMock`) and **`client`**.

An instance of the **`HttpClientMock`** class is created and assigned to the **`httpClientMock`** variable. This is our new mock object which simulates the behavior of an HTTP client for testing purposes.

An instance of the **`OpenAIClient`** class is created using the **`OpenAIClient.builder()`** method, and is passed our new mock. The **`setApiKey`** method is called to set an API key, and the **`setHttpClient`** method is called to set the previously created **`httpClientMock`** as the HTTP client for the **`OpenAIClient`** instance. This way **`OpenAIClient`** the instance is using our mock instead of trying to make a real REST call.

The **`httpClientMock`** object sets up a mock response for a POST request to the `"/chat/completions"` endpoint. The **`basicChatRequestBody`** and **`basicChatResponseBody`** variables are passed to the **`setResponsePost`** method to define the mock response.

```java
    @Test
    void chat() throws Exception {   
     
        HttpClientMock httpClientMock;
        OpenAIClient client;

        httpClientMock = new HttpClientMock();
        client = OpenAIClient.builder().setApiKey("pk-123456789")
                             .setHttpClient(httpClientMock).build();

        //Mock it
        final HttpClientMock.RequestResponse requestResponse = 
               httpClientMock.setResponsePost("/chat/completions", 
                                basicChatRequestBody, basicChatResponseBody);
```

The **`client.chat(basicChatRequest)`** method is called to invoke the chat API using the **`OpenAIClient`** instance. The response is assigned to the **`response`** variable.

Various assertions are made to verify the response:

- **`assertFalse(response.getStatusMessage().isPresent())`** checks that the status message is not present.
- **`assertEquals(200, response.getStatusCode().orElse(-666))`** verifies that the status code is 200.
- **`assertTrue(response.getResponse().isPresent())`** checks that the response is present.
- If the response is present, the **`ifPresent`** block is executed, where additional assertions are made on the response object. It checks the number of choices and the content of the message.

```java
    @Test
    void chat() throws Exception {   

        ...
        assertFalse(response.getStatusMessage().isPresent());
        assertEquals(200, response.getStatusCode().orElse(-666));
        assertTrue(response.getResponse().isPresent());

        response.getResponse().ifPresent(chatResponse -> {
            assertEquals(1, chatResponse.getChoices().size());
            assertEquals("AI stands for artificial intelligence...",
                    chatResponse.getChoices().get(0).getMessage().getContent());
        });
```

The **`httpClientMock.getMock()`** method is called to retrieve the mock HTTP client object.

The **`verify`** method from the **`Mockito`** library is used to verify that the **`send`** method of the mock HTTP client was called exactly once with the specified request and **`BodyHandlers.ofString()`**.

```java
    @Test
    void chat() throws Exception {   

        ...        
        HttpClient mock = httpClientMock.getMock();
        verify(mock, times(1)).send(requestResponse.getRequest(), 
                                     HttpResponse.BodyHandlers.ofString());

```

Here are some key concepts about the test

| Key Concepts | Description |
| --- | --- |
| ChatClientSyncTest | Test class for the ChatClientSync class |
| basicChatResponseBody | JSON string representing a sample response from the chat API |
| basicChatRequestBody | JSON string representing a sample request to the chat API |
| basicChatRequest | Sample chat request object |
| httpClientMock (HttpClientMock) | An instance of the HttpClientMock class used to mock HTTP requests |
| client | An instance of the OpenAIClient class that is using the httpClientMock |
| setApiKey | Method to set an API key for the OpenAIClient instance |
| setHttpClient | Method to set the httpClientMock as the HTTP client for the OpenAIClient instance |
| setResponsePost | Method to set up a mocked response for a synchronous POST request |
| requestResponse | Object containing the request and response data for the mock HTTP request |
| chat | Method to invoke the chat API using the OpenAIClient instance |
| response | The response object from the chat API |
| getStatusMessage | Method to get the status message from the response object |
| getStatusCode | Method to get the status code from the response object |
| getResponse | Method to get the response object from the response object |
| ifPresent (Option) | Method to execute code if the response object is present |
| assertEquals (Unit Test) | Method to assert that two values are equal |
| assertFalse | Method to assert that a value is false |
| assertTrue | Method to assert that a value is true |
| getMock (HttpClientMock) | Method to retrieve the mock HTTP client object |
| verify (Mockito) | Method to verify that a method was called a certain number of times |
| times  (Mockito) | Method to specify the number of times a method should be called |

Ok, now let’s cover testing the async call. 

### A realistic example of using HttpClientMock to test OpenAIClient for Async calls

```java
package com.cloudurable.jai;

import com.cloudurable.jai.model.ClientResponse;
import com.cloudurable.jai.model.chat.*;
import com.cloudurable.jai.test.mock.HttpClientMock;
import io.nats.jparse.Json;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.net.http.HttpClient;
import java.net.http.HttpResponse;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;

/**
 * Tests for the OpenAIClient.
 */
class ChatClientAsyncTest {

    String basicChatResponseBody;
    String basicChatRequestBody;
    ChatRequest basicChatRequest;

    /**
     * Setup method to initialize the client, mock HttpClient,
     * and set up request and response data before each test.
     */
    @BeforeEach
    void before() {

        // Create the response body

        basicChatResponseBody = Json.niceJson("{\n" +
                "  'id': 'chatcmpl-7U7eebdP0zrUDP36wBLvrjCYo7Bkw',\n" +
                "  'object': 'chat.completion',\n" +
                "  'created': 1687413620,\n" +
                "  'model': 'gpt-3.5-turbo-0301',\n" +
                "  'choices': [\n" +
                "    {\n" +
                "      'index': 0,\n" +
                "      'message': {\n" +
                "        'role': 'assistant',\n" +
                "        'content': 'AI stands for artificial intelligence. It refers to the development of computer systems that can perform tasks that typically require human intelligence, such as visual perception, speech recognition, decision-making, and language translation. AI technologies include machine learning, deep learning, natural language processing, and robotics. With AI, machines can learn to recognize patterns in data and make decisions based on that analysis. AI is rapidly advancing and has the potential to significantly impact industries such as healthcare, finance, transportation, and manufacturing.'\n" +
                "      },\n" +
                "      'finish_reason': 'stop'\n" +
                "    }\n" +
                "  ],\n" +
                "  'usage': {\n" +
                "    'prompt_tokens': 12,\n" +
                "    'completion_tokens': 97,\n" +
                "    'total_tokens': 109\n" +
                "  }\n" +
                "}");

        // Create the request body.
       basicChatRequest = ChatRequest.builder()
               .setModel("gpt-3.5-turbo")
                .addMessage(Message.builder()
                        .setContent("What is AI?")
                        .setRole(Role.USER).build()
                )
                .build();

        basicChatRequestBody = ChatRequestSerializer.serialize(basicChatRequest);
    }

    /**
     * Test method to verify the behavior of the chatAsync method in the OpenAIClient.
     * This test mocks an asynchronous POST request to the /chat/completions endpoint and verifies
     * the response from the OpenAIClient chatAsync method.
     *
     * @throws Exception in case of errors
     */
    @Test
    void chatAsync() throws Exception {
        HttpClientMock httpClientMock;
        OpenAIClient client;

        httpClientMock = new HttpClientMock();
        client = OpenAIClient.builder().setApiKey("pk-123456789")
                .setHttpClient(httpClientMock).build();

        final HttpClientMock.RequestResponse requestResponse = httpClientMock
                .setResponsePostAsync("/chat/completions", 
                        basicChatRequestBody, basicChatResponseBody);

        final ClientResponse<ChatRequest, ChatResponse> response = client.chatAsync(basicChatRequest).get();

        assertFalse(response.getStatusMessage().isPresent());
        assertEquals(200, response.getStatusCode().orElse(-666));
        assertTrue(response.getResponse().isPresent());

        response.getResponse().ifPresent(chatResponse -> {
            assertEquals(1, chatResponse.getChoices().size());
            assertEquals("AI stands for artificial intelligence. It refers to the development of computer " +
                            "systems that can perform tasks that typically require human intelligence, such as visual " +
                            "perception, speech recognition, decision-making, and language translation. AI technologies " +
                            "include machine learning, deep learning, natural language processing, and robotics." +
                            " With AI, machines can learn to recognize patterns in data and make decisions based " +
                            "on that analysis. AI is rapidly advancing and has the potential to significantly " +
                            "impact industries such as healthcare, finance, transportation, and manufacturing.",
                    chatResponse.getChoices().get(0).getMessage().getContent());
        });

        HttpClient mock = httpClientMock.getMock();

        verify(mock, times(1))
                .sendAsync(requestResponse.getRequest(),
                HttpResponse.BodyHandlers.ofString());
    }
}
```

The above is also a real-world example taken from testing JAI, [the Java Open AI API Client](https://github.com/RichardHightower/jai).

This should seem familiar by now.

1. The `ChatClientAsyncTest` class is the class that contains the test methods.
2. The `basicChatResponseBody` variable stores the JSON response body.
3. The `basicChatRequestBody` variable stores the JSON request body.
4. The `basicChatRequest` object is a ChatRequest object initialized with the request body.
5. The `before()` method initializes the client, mocks HttpClient, and sets up request and response data before each test.
6. The `chatAsync()` method mocks an asynchronous POST request to the `/chat/completions` endpoint and verifies the response from the OpenAIClient chatAsync method.
7. The `httpClientMock` object is a mock HttpClient object used to mock the HTTP requests.
8. The `client` object is an OpenAIClient object that is initialized with the API key and the mock HttpClient.
9. The `requestResponse` object is a HttpClientMock.RequestResponse object that stores the request and response data for the POST request.
10. The `response` object is a ClientResponse<ChatRequest, ChatResponse> object that stores the response from the chatAsync method.
11. The `verify()` statements verify the response from the chatAsync method.
12. The `verify()` statement verifies that the mock HttpClient was called once.

<aside>
💡 Ask yourself: When writing tests with Mockito, did we use the "Given-When-Then" style? First, set up the test by creating mock objects and defining behavior with stub methods. Then, invoke the method being tested on the class under test. Finally, assert the results. Did we do this for this test? See if you can identify each step.

</aside>

# Conclusion

Remember the points we covered:

- Introduction
    - Description of the Mockito Framework
    - Importance of testing asynchronous code
- Setting up the Test Environment
    - Overview of the `ChatClientSyncTest` and `ChatClientAsyncTest` classes
    - Explanation of the `@BeforeEach` and `@Test` annotations
    - Description of the `before()` method
- Mockito
- CompletableFutures
- HttpClient
- Testing Synchronous Calls with Mockito
    - Explanation of the `chat()` method
    - Declaration of local variables
    - Creation of `HttpClientMock` object
    - Verification of the response
- Testing Asynchronous Calls with Mockito
    - Explanation of the `chatAsync()` method
    - Declaration of local variables
    - Creation of `HttpClientMock` object
    - Verification of the response

In this developer notebook, we covered several topics related to testing with Mockito and asynchronous code. We began with an introduction to the Mockito framework and the importance of testing asynchronous code. We then discussed setting up the test environment, including an overview of the `ChatClientSyncTest` and `ChatClientAsyncTest` classes, an explanation of the `@BeforeEach` and `@Test` annotations, and a description of the `before()` method.

Next, we covered several important concepts related to testing, including `CompletableFutures` and the built-in Java `HttpClient`. We also discussed testing synchronous calls with `Mockito`, including an explanation of the `chat()` method, the declaration of local variables, the creation of the `HttpClientMock` object, and the verification of the response.

Finally, we covered testing asynchronous calls with Mockito, including an explanation of the `chatAsync()` method, the declaration of local variables, the creation of the `HttpClientMock` object, and the verification of the response.

Following the examples and explanations in this article, you should now understand how to use Mockito to test synchronous and asynchronous code and set up a test environment for your applications.

<aside>
💡 Remember: When writing tests with Mockito, you can arrange behavior in a "Given-When-Then" style. First, set up the system for the test by creating mock objects and defining behavior with stub methods. Then, invoke the method being tested on the class under test. Finally, assert that specific results have occurred.

</aside>