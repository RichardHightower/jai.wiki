# com.cloudurable.jai
![class diagram](./images/com_cloudurable_jai.png)
## OpenAIClient

The `OpenAIClient` is a public class that implements the interfaces `Client` and `ClientAsync`. It serves as a client for interacting with the OpenAI API, providing the necessary functionalities for communication and data exchange.
### @Override
public CompletableFuture<ClientResponse<ChatRequest, ChatResponse>> chatAsync(final ChatRequest chatRequest) 
```java
@Override
public CompletableFuture<ClientResponse<ChatRequest, ChatResponse>> chatAsync(final ChatRequest chatRequest) {
    final String jsonRequest = ChatRequestSerializer.serialize(chatRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/chat/completions").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply((Function<HttpResponse<String>, ClientResponse<ChatRequest, ChatResponse>>) response -> getChatResponse(chatRequest, response)).exceptionally(e -> getErrorResponseForChatRequest(e, chatRequest));
}
```
The method `chatAsync` is defined in the class `com.cloudurable.jai.OpenAIClient` and is used to asynchronously send a chat request to the server and receive a response.

Here is a step-by-step description of what the method does:

1. Serialize the `ChatRequest` object into a JSON string using the `ChatRequestSerializer.serialize` method.
2. Create an `HttpRequest.Builder` object with the URL path "/chat/completions" and set the request method to POST. The request body is set to the serialized JSON string using the `HttpRequest.BodyPublishers.ofString` method.
3. Build the `HttpRequest` object using the request builder.
4. Use the `httpClient` object to send the request asynchronously and receive the response as a `HttpResponse<String>` object. The response body is expected to be a string.
5. Apply a lambda function to the response object to convert it into a `ClientResponse<ChatRequest, ChatResponse>` object using the `getChatResponse` method. This lambda function is passed as the argument to the `thenApply` method.
6. If there is an exception during the execution of the previous steps, handle the exception by applying a lambda function to it to generate an error response using the `getErrorResponseForChatRequest` method. This lambda function is passed as the argument to the `exceptionally` method.
7. Return the `CompletableFuture<ClientResponse<ChatRequest, ChatResponse>>` object representing the asynchronous operation.

Note: The description assumes that the `httpClient` object and the `getChatResponse` and `getErrorResponseForChatRequest` methods are defined elsewhere.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_chatAsync.png)
### @Override
public CompletableFuture<ClientResponse<CompletionRequest, CompletionResponse>> completionAsync(final CompletionRequest completionRequest) 
```java
@Override
public CompletableFuture<ClientResponse<CompletionRequest, CompletionResponse>> completionAsync(final CompletionRequest completionRequest) {
    final String jsonRequest = CompletionRequestSerializer.serialize(completionRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/completions").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply((Function<HttpResponse<String>, ClientResponse<CompletionRequest, CompletionResponse>>) response -> getCompletionResponse(completionRequest, response)).exceptionally(e -> getErrorResponseForCompletionRequest(e, completionRequest));
}
```
The `completionAsync` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for making an asynchronous HTTP request to a "/completions" endpoint.

Here is a step-by-step description of what the method is doing:

1. The method receives a `completionRequest` parameter, which is an object of type `CompletionRequest`.

2. The `completionRequest` object is serialized to JSON format using the `CompletionRequestSerializer.serialize` method, and the result is stored in the `jsonRequest` variable.

3. A new `HttpRequest.Builder` object is created using the `createRequestBuilderWithJsonBody` method, passing the "/completions" endpoint as a parameter. The `POST` method is specified, and the JSON request body is added using `HttpRequest.BodyPublishers.ofString(jsonRequest)`.

4. The `HttpRequest.Builder` object is used to build a new `HttpRequest` object, which represents the HTTP request to be sent.

5. The `httpClient` object (presumably an instance of `HttpClient`) is used to send the HTTP request asynchronously using the `sendAsync` method. The `request` object is passed as the parameter, and the `HttpResponse.BodyHandlers.ofString()` method is used to specify that the response body should be handled as a string.

6. The `httpClient.sendAsync` method returns a `CompletableFuture<HttpResponse<String>>`, which represents the asynchronous result.

7. The `thenApply` method is called on the `CompletableFuture<HttpResponse<String>>` object, with a lambda expression as a parameter. The lambda expression takes the `HttpResponse<String>` object as input and returns a `ClientResponse<CompletionRequest, CompletionResponse>` object.

8. Inside the lambda expression, the `getCompletionResponse` method is called, passing the `completionRequest` object and the `HttpResponse<String>` object as parameters. This method is responsible for parsing the response and returning a `ClientResponse<CompletionRequest, CompletionResponse>` object.

9. The `exceptionally` method is called on the `CompletableFuture<HttpResponse<String>>` object, with another lambda expression as a parameter. This lambda expression handles any exceptions that occur during the execution of the previous steps.

10. Inside the lambda expression, the `getErrorResponseForCompletionRequest` method is called, passing the exception and the `completionRequest` object as parameters. This method is responsible for returning an error response in case of an exception.

11. The `completionAsync` method returns the `CompletableFuture<ClientResponse<CompletionRequest, CompletionResponse>>` object, which represents the asynchronous result of the method.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_completionAsync.png)
### @Override
public CompletableFuture<ClientResponse<CreateModerationRequest, CreateModerationResponse>> moderateAsync(CreateModerationRequest moderationRequest) 
```java
@Override
public CompletableFuture<ClientResponse<CreateModerationRequest, CreateModerationResponse>> moderateAsync(CreateModerationRequest moderationRequest) {
    final String jsonRequest = CreateModerationRequestSerializer.serialize(moderationRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/moderations").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> getCreateModerationResponse(moderationRequest, response));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
# moderateAsync method

The `moderateAsync` method is defined in the `com.cloudurable.jai.OpenAIClient` class. It is an override of the `moderateAsync` method from the parent class.

## Purpose
The purpose of this method is to send a request to a remote server for moderation of a given request.

## Method Body
Here is a step-by-step description of what happens in the method:

1. The method receives a `CreateModerationRequest` object as a parameter.
2. The `CreateModerationRequest` object is serialized into a JSON string using the `CreateModerationRequestSerializer.serialize` method.
3. A new `HttpRequest.Builder` object is created with the URL set to "/moderations" and the HTTP method set to POST. The request is also configured to include the JSON string as the body of the request.
4. The `HttpRequest.Builder` object is used to build a new `HttpRequest` object.
5. The `httpClient` is used to send the `HttpRequest` asynchronously (`sendAsync` method) to the server, with the response expected to be a string (`HttpResponse.BodyHandlers.ofString`).
6. The resulting `CompletableFuture<HttpResponse<String>>` object is then transformed into a `CompletableFuture<ClientResponse<CreateModerationRequest, CreateModerationResponse>>` object using the `thenApply` method, applying the `getCreateModerationResponse` method to the `moderationRequest` and the `response` as parameters.
7. If any exception occurs during the execution of the method, a failed `CompletableFuture` is returned using the `CompletableFuture.failedFuture` method, with the exception as a parameter.

## Return Value
The method returns a `CompletableFuture<ClientResponse<CreateModerationRequest, CreateModerationResponse>>` object, which represents the result of the asynchronous moderation request. This object will eventually contain the response from the server.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_moderateAsync.png)
### @Override
public ClientResponse<CreateModerationRequest, CreateModerationResponse> moderate(CreateModerationRequest moderationRequest) 
```java
@Override
public ClientResponse<CreateModerationRequest, CreateModerationResponse> moderate(CreateModerationRequest moderationRequest) {
    final String jsonRequest = CreateModerationRequestSerializer.serialize(moderationRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/moderations").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getCreateModerationResponse(moderationRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCreateModerationRequest(e, moderationRequest);
    }
}
```
The `moderate` method in the `OpenAIClient` class is responsible for moderating a given `CreateModerationRequest`. Here is a step-by-step description of what the method does:

1. It obtains the JSON representation of the `CreateModerationRequest` by calling the `serialize` method of the `CreateModerationRequestSerializer` class.
2. It creates a new `HttpRequest.Builder` object and sets the HTTP method to POST. The request URL is set to "/moderations".
3. It sets the request body to the JSON representation of the `CreateModerationRequest` using `HttpRequest.BodyPublishers.ofString`.
4. It builds the final `HttpRequest` object using `requestBuilder.build()`.
5. It sends the HTTP request using the `httpClient` and retrieves the `HttpResponse` object. The response body is expected to be a string.
6. It calls the `getCreateModerationResponse` method, passing the `moderationRequest` and the `response` as arguments, to transform the response into a `CreateModerationResponse` object.
7. If any exception occurs during the execution of the request or response handling, it calls the `getErrorResponseForCreateModerationRequest` method, passing the exception and the `moderationRequest` as arguments, to create an error response.

The `moderate` method ultimately returns a `ClientResponse` object, which contains the `CreateModerationRequest` and either the successful `CreateModerationResponse` or an error response.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_moderate.png)
### @Override
public CompletableFuture<ModelListResponse> listModelsAsync() 
```java
@Override
public CompletableFuture<ModelListResponse> listModelsAsync() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/models");
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(r -> ModelListResponseDeserializer.deserialize(r.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `listModelsAsync` method is defined in the `com.cloudurable.jai.OpenAIClient` class and returns a `CompletableFuture<ModelListResponse>`.

Below is a step-by-step description of what this method does based on its body:

1. The method overrides the `listModelsAsync` method, which is likely defined in an interface or a superclass.

2. Inside the method, a new `HttpRequest.Builder` object is created using the `createRequestBuilderGet` method with "/models" as the argument. This method is not visible in the provided code snippet, so its functionality is unknown.

3. The `requestBuilder` is then used to build a new `HttpRequest` object.

4. The `httpClient` is used to send the `request` asynchronously using the `sendAsync` method. The response from the request will be a `HttpResponse` object with a body of type `String` (HttpResponse.BodyHandlers.ofString()).

5. The `thenApply` method is invoked on the `CompletableFuture` returned by `httpClient.sendAsync`. This method takes a `Function` parameter that will be executed when the response is received. The function is responsible for deserializing the response body into a `ModelListResponse` object using the `ModelListResponseDeserializer.deserialize()` method. The body of the response is accessed using `r.body()`.

6. If any exceptions occur during the execution of the `httpClient.sendAsync` method or the deserialization process, an `Exception` object will be caught in the `catch` block. In such cases, a `CompletableFuture` that has failed with the caught exception is returned using `CompletableFuture.failedFuture(e)`.

7. Finally, the method returns the `CompletableFuture<ModelListResponse>`, which represents a promise of a `ModelListResponse` object that will be available once the asynchronous request is completed and the response is successfully deserialized.

Note: The `httpClient` and `ModelListResponseDeserializer` are not defined in the provided code snippet, so their functionalities are unknown.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listModelsAsync.png)
### @Override
public CompletableFuture<FileListResponse> listFilesAsync() 
```java
@Override
public CompletableFuture<FileListResponse> listFilesAsync() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/files");
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(r -> FileListResponseDeserializer.deserialize(r.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
This `listFilesAsync` method, defined in the `com.cloudurable.jai.OpenAIClient` class, provides an asynchronous way to list files. Here is a step-by-step description of what this method does based on its body:

1. The method overrides the `listFilesAsync` method from the superclass with the `@Override` annotation.
2. It creates a new instance of the `HttpRequest.Builder` by calling the `createRequestBuilderGet` method with the "/files" path. The `createRequestBuilderGet` method is not shown in the provided code snippet.
3. It builds a `HttpRequest` object by calling the `build` method on the `requestBuilder`.
4. It tries to send an asynchronous HTTP GET request using the `httpClient` by calling the `sendAsync` method with the `request` and `HttpResponse.BodyHandlers.ofString()`. This method returns a `CompletableFuture<HttpResponse<String>>`.
5. If the asynchronous request is successfully completed and the response is received, the `thenApply` method is called on the `CompletableFuture` to deserialize the response body. The `FileListResponseDeserializer.deserialize` method is used to deserialize the response body into a `FileListResponse` object. The `FileListResponseDeserializer.deserialize` method is not shown in the provided code snippet.
6. If any exception occurs during the execution of the asynchronous request or response deserialization, a `CompletableFuture` is completed exceptionally with the exception object.
7. The method returns the `CompletableFuture<FileListResponse>` that represents the asynchronous operation of listing files. The calling code can use this `CompletableFuture` to get the result or handle any exception that might have occurred.


![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFilesAsync.png)
### @Override
public ModelListResponse listModels() 
```java
@Override
public ModelListResponse listModels() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/models");
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return ModelListResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The `listModels` method in the `com.cloudurable.jai.OpenAIClient` class is used to retrieve a list of models.

Here is a step-by-step description of what the method is doing based on its body:

1. The method overrides the `listModels` method from the superclass, indicating that it provides a specific implementation for this method.
2. A request builder is created using the `createRequestBuilderGet` method, passing in the `/models` endpoint as the argument. This indicates that a GET request will be made to retrieve the list of models.
3. The request builder is used to build an HTTP request object.
4. The `httpClient` sends the request using the `send` method, which takes the request object and the `BodyHandlers.ofString()` argument to specify that the response body should be returned as a string.
5. The response is stored in the `response` variable of type `HttpResponse<String>`.
6. The `response.body()` contains the body of the response as a string.
7. The `ModelListResponseDeserializer` class is used to deserialize the response body into a `ModelListResponse` object.
8. The deserialized `ModelListResponse` object is returned.
9. If any exception occurs during the execution of the code in the try block, a `RuntimeException` is thrown, wrapping the exception.

In summary, the `listModels` method sends a GET request to the `/models` endpoint, retrieves and deserializes the response body into a `ModelListResponse` object, and returns the deserialized object.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listModels.png)
### @Override
public FileListResponse listFiles() 
```java
@Override
public FileListResponse listFiles() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/files");
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return FileListResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The `listFiles()` method in the `com.cloudurable.jai.OpenAIClient` class can be described step by step as follows:

1. The method overrides the `listFiles()` method from its parent class (assuming there is one).

2. Inside the method, a new `HttpRequest.Builder` object named `requestBuilder` is created by calling the `createRequestBuilderGet("/files")` method.

3. A new `HttpRequest` object named `request` is then built by calling the `build()` method on the `requestBuilder` object.

4. Inside a try-catch block, an HTTP GET request is sent using the `httpClient` (assuming it is a valid `HttpClient` object) by calling the `send()` method and passing in the `request` object and an instance of `HttpResponse.BodyHandlers.ofString()`.

5. The response from the server is received and stored in an `HttpResponse<String>` object named `response`.

6. The body of the response is then deserialized using a `FileListResponseDeserializer` class (assuming it exists) by calling the `deserialize()` method and passing in the `response.body()`.

7. The deserialized `FileListResponse` object is returned by the method.

8. If any exceptions occur during the try block, they are caught by the catch block and re-thrown as a `RuntimeException`.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFiles.png)
### @Override
public ClientResponse<UploadFileRequest, FileData> uploadFile(UploadFileRequest uploadFileRequest) 
```java
@Override
public ClientResponse<UploadFileRequest, FileData> uploadFile(UploadFileRequest uploadFileRequest) {
    MultipartEntityBuilder form = UploadFileRequestSerializer.buildForm(uploadFileRequest);
    try {
        final String contentType = getEncodingContentType(form);
        final HttpRequest request = createRequestBuilderWithBody("/files").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
        return RequestResponseUtils.getFileUploadResponse(uploadFileRequest, response);
    } catch (Exception e) {
        return RequestResponseUtils.getErrorResponseForUploadFileRequest(e, uploadFileRequest);
    }
}
```
The `uploadFile` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for uploading a file. 

Here is a step-by-step description of what this method is doing:

1. Override the `uploadFile` method, which accepts an `UploadFileRequest` object as a parameter and returns a `ClientResponse<UploadFileRequest, FileData>` object.
2. Build a `MultipartEntityBuilder` instance named `form` by calling the `buildForm` method from the `UploadFileRequestSerializer` class and passing the `uploadFileRequest` object as a parameter.
3. Try to perform the following steps, and if an exception occurs, catch it and handle it appropriately.
4. Get the content type of the form by calling the `getEncodingContentType` method.
5. Create an `HttpRequest` object by using the `createRequestBuilderWithBody` method from the class and passing the "/files" URL as a parameter. Set the "Content-Type" header of the request to the content type obtained in the previous step.
6. Use the POST method and provide the request body content as a byte array by calling `HttpRequest.BodyPublishers.ofByteArray(form.build())`.
7. Build the request by calling the `build` method on the request builder.
8. Use the `httpClient` to send the request and get the response as a `HttpResponse<String>` object.
9. Return the response by calling `RequestResponseUtils.getFileUploadResponse` method and passing the `uploadFileRequest` object and the response object as parameters.
10. If any exception occurred during the execution, catch it and call `RequestResponseUtils.getErrorResponseForUploadFileRequest` method, passing the exception and the `uploadFileRequest` object as parameters, and return the result.

This method essentially constructs a multipart form, sets the appropriate headers, sends the request to upload the file, and returns the response or an error response if any exception occurs.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_uploadFile.png)
### @Override
public CompletableFuture<ClientResponse<UploadFileRequest, FileData>> uploadFileAsync(UploadFileRequest uploadFileRequest) 
```java
@Override
public CompletableFuture<ClientResponse<UploadFileRequest, FileData>> uploadFileAsync(UploadFileRequest uploadFileRequest) {
    MultipartEntityBuilder form = UploadFileRequestSerializer.buildForm(uploadFileRequest);
    try {
        final String contentType = getEncodingContentType(form);
        final HttpRequest request = createRequestBuilderWithBody("/files").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8)).thenApply(r -> RequestResponseUtils.getFileUploadResponse(uploadFileRequest, r)).exceptionally(e -> RequestResponseUtils.getErrorResponseForUploadFileRequest(e, uploadFileRequest));
    } catch (Exception ex) {
        return CompletableFuture.failedFuture(ex);
    }
}
```
The `uploadFileAsync` method in the `OpenAIClient` class allows you to upload a file asynchronously. Here is a step-by-step description of what the method does:

1. Initializes a `MultipartEntityBuilder` object named `form` using the `buildForm` method from the `UploadFileRequestSerializer` class. This method builds a multi-part form with the details of the file to be uploaded.

2. Gets the content type of the form using the `getEncodingContentType` method.

3. Creates an `HttpRequest` object using the `createRequestBuilderWithBody` method from the superclass, with the endpoint set to "/files". The `Content-Type` header is set to the value of `contentType`.

4. Sets the HTTP method to `POST` and sets the request body to the form data converted to a byte array.

5. Sends the `request` asynchronously using the `httpClient` instance. The response is retrieved using `HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8)`.

6. Applies a function on the response to get a `ClientResponse` object with the file upload information using the `getFileUploadResponse` method from the `RequestResponseUtils` class. This method takes the original `uploadFileRequest` and the response as parameters.

7. If there is an exception during the upload, it handles the exception using the `getErrorResponseForUploadFileRequest` method from the `RequestResponseUtils` class. This method takes the exception and the original `uploadFileRequest` as parameters.

8. Wraps the completed `ClientResponse` or the error in a `CompletableFuture` and returns it.

9. If there is an exception while executing the method, it catches the exception, wraps it in a failed `CompletableFuture`, and returns it.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_uploadFileAsync.png)
### @Override
public FileDeleteResponse deleteFile(String id) 
```java
@Override
public FileDeleteResponse deleteFile(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/files/" + id).DELETE();
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return FileDeleteResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The `deleteFile` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for deleting a file based on its ID.

1. It receives a parameter `id` which is a string representing the ID of the file to be deleted.
2. It creates an instance of `HttpRequest.Builder` by calling the `createRequestBuilder` method with the path to the file endpoint (`"/files/" + id`) and the HTTP DELETE method.
3. It builds an instance of `HttpRequest` by calling the `build` method on the `requestBuilder`.
4. It sends the HTTP request using the `httpClient` instance, and the response is stored in an instance of `HttpResponse<String>`.
5. It deserializes the response body using the `FileDeleteResponseDeserializer.deserialize` method, which returns an instance of `FileDeleteResponse`.
6. If any exception occurs during the execution of the method, it is caught, and a `RuntimeException` is thrown with the exception as the cause.

Please note that the `createRequestBuilder` and `FileDeleteResponseDeserializer.deserialize` methods are not provided in the given code snippet, so their functionality is not clear from the provided information.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_deleteFile.png)
### @Override
public ListFineTuneResponse listFineTunes() 
```java
@Override
public ListFineTuneResponse listFineTunes() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/fine-tunes");
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return ListFineTuneResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
### Method Description: `listFineTunes()`

This method is defined in the class `com.cloudurable.jai.OpenAIClient` and serves the purpose of retrieving a list of fine-tunes.

##### Method Signature:
```java
public ListFineTuneResponse listFineTunes()
```

##### Method Flow:

1. A `HttpRequest.Builder` object named `requestBuilder` is created using the `createRequestBuilderGet("/fine-tunes")` method.

2. A `HttpRequest` object named `request` is built using the `requestBuilder.build()` method.

3. Inside a `try-catch` block, the `request` is sent using the `httpClient.send(request, HttpResponse.BodyHandlers.ofString())` method. The response is stored in a `HttpResponse<String>` object named `response`.

4. The body of the response is passed to the `ListFineTuneResponseDeserializer.deserialize(response.body())` method to deserialize it into a `ListFineTuneResponse` object.

5. Finally, the deserialized `ListFineTuneResponse` object is returned.

##### Exception Handling:

- If any exception occurs during the execution of the method, a `RuntimeException` is thrown with the caught exception as the cause.

Note: It is assumed that the `httpClient` and `createRequestBuilderGet` methods are already defined elsewhere in the class.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFineTunes.png)
### @Override
public CompletableFuture<ListFineTuneResponse> listFineTunesAsync() 
```java
@Override
public CompletableFuture<ListFineTuneResponse> listFineTunesAsync() {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/fine-tunes");
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> ListFineTuneResponseDeserializer.deserialize(response.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `listFineTunesAsync` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for asynchronously listing the fine tunes. 

Here is a step-by-step description of what this method does based on its body:

1. Creates a new `HttpRequest.Builder` using the `createRequestBuilderGet` method, passing in "/fine-tunes" as the path. This builder will be used to build the request for listing the fine tunes.

2. Builds the `HttpRequest` object using the `requestBuilder.build()` method. This request contains information about the HTTP method, headers, and the URL path.

3. Calls the `sendAsync` method of the `httpClient` object, passing in the `request` and `HttpResponse.BodyHandlers.ofString()` as arguments. This method sends the asynchronous HTTP request and returns a `CompletableFuture<HttpResponse<String>>` object representing the future result of the request.

4. Uses the `thenApply` method on the returned `CompletableFuture<HttpResponse<String>>` object to specify a function that will be called with the response when it becomes available. The response body is deserialized into a `ListFineTuneResponse` object using the `ListFineTuneResponseDeserializer.deserialize` method.

5. In case an exception occurs during the execution of the above steps, it is caught in a `catch` block. The `CompletableFuture.failedFuture(e)` method is called to create a completed exceptionally `CompletableFuture` object with the exception `e`.

6. The `CompletableFuture<ListFineTuneResponse>` object representing the asynchronous result of the method is returned.

Note: The code snippet does not provide the implementation of the `ListFineTuneResponseDeserializer.deserialize` method, so the exact steps of deserialization are not clear.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFineTunesAsync.png)
### @Override
public CompletableFuture<ListFineTuneEventResponse> listFineTuneEventsAsync(String id) 
```java
@Override
public CompletableFuture<ListFineTuneEventResponse> listFineTuneEventsAsync(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/fine-tunes/" + id + "/events");
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> ListFineTuneEventResponseDeserializer.deserialize(response.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `listFineTuneEventsAsync` method is a overridden implementation of the method with the same name defined in the `OpenAIClient` class. This method asynchronously retrieves a list of fine-tune events based on the provided `id`.

Here is a step-by-step description of what this method does:

1. It receives a `String` parameter `id`, which is used to specify the specific fine-tune events to retrieve.
2. It creates a `HttpRequest.Builder` object by calling the `createRequestBuilderGet` method, passing the path "/fine-tunes/" + id + "/events" as an argument. This builder is used to construct an HTTP request for GET method.
3. It builds the `HttpRequest` object by calling the `build` method on the request builder.
4. It tries to send the HTTP request asynchronously using the `httpClient` instance's `sendAsync` method. It passes the `HttpRequest` object as the request to send and the `HttpResponse.BodyHandlers.ofString()` as the response handler, which indicates that the response body should be returned as a string.
5. It uses the `thenApply` method on the returned `CompletableFuture<HttpResponse<String>>` object to specify a function that will be applied to the response object when it becomes available. In this case, the function is `ListFineTuneEventResponseDeserializer.deserialize(response.body())`, which deserializes the response body string into a `ListFineTuneEventResponse` object.
6. If any exception occurs during the execution, it catches the exception, creates a failed future using the `CompletableFuture.failedFuture(e)` method, and returns the failed future.
7. If everything is successful, it returns the future (of type `CompletableFuture<ListFineTuneEventResponse>`) generated by the `thenApply` method.

It's important to note that this method uses the `httpClient` instance for sending the HTTP request and relies on the `ListFineTuneEventResponseDeserializer` class to deserialize the response body string into a `ListFineTuneEventResponse` object.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFineTuneEventsAsync.png)
### @Override
public ListFineTuneEventResponse listFineTuneEvents(String id) 
```java
@Override
public ListFineTuneEventResponse listFineTuneEvents(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilderGet("/fine-tunes/" + id + "/events");
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return ListFineTuneEventResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The method `listFineTuneEvents` in the `com.cloudurable.jai.OpenAIClient` class is used to retrieve a list of fine tune events associated with a specific `id`. Below is a step-by-step description of what this method does:

1. The method starts by overriding the `listFineTuneEvents` method of the superclass.
2. It creates a new `HttpRequest.Builder` object by calling the `createRequestBuilderGet` method with the path "/fine-tunes/" + `id` + "/events". This path is used to construct the request URL.
3. Next, it builds the final `HttpRequest` object by calling the `build` method on the `requestBuilder`.
4. The method then tries to send the `HttpRequest` using the `httpClient` object by calling the `send` method with the request and `HttpResponse.BodyHandlers.ofString()`.
5. Upon receiving the response, it checks the `HttpResponse` object for any errors or failure status codes.
6. If the response is successful, it retrieves the response body as a String by calling the `body` method on the `response` object.
7. Finally, it invokes the `ListFineTuneEventResponseDeserializer.deserialize` method, passing the response body, to deserialize the response into a `ListFineTuneEventResponse` object.
8. If any exceptions occur during the execution, it catches them and throws a `RuntimeException`.

This method essentially sends an HTTP GET request to a specific API endpoint and retrieves the response. It then deserializes the response body into a `ListFineTuneEventResponse` object and returns it.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_listFineTuneEvents.png)
### @Override
public DeleteFineTuneResponse deleteFineTune(String id) 
```java
@Override
public DeleteFineTuneResponse deleteFineTune(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/models/" + id).DELETE();
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return DeleteFineTuneResponseDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The `deleteFineTune` method, defined in the `com.cloudurable.jai.OpenAIClient` class, is designed to delete a fine-tuned model by its ID. Here is a step-by-step description of how the method works:

1. The method overrides the `deleteFineTune` method declared in an interface or superclass.
2. It takes a single parameter, `id`, which represents the ID of the fine-tuned model to be deleted.
3. Inside the method, it creates a `HttpRequest.Builder` object by calling the `createRequestBuilder` method with the path "/models/" concatenated with the provided `id`. The method then sets the HTTP method of the request to `DELETE`.
4. Next, it builds the `HttpRequest` object using the `requestBuilder.build()` method.
5. The method then sends the HTTP request asynchronously using the `httpClient.send` method with the `request` object as the parameter. It also specifies `HttpResponse.BodyHandlers.ofString()` to specify the response body should be returned as a String.
6. It receives the response as an `HttpResponse` object with a `String` body.
7. The method then calls the `DeleteFineTuneResponseDeserializer.deserialize` method, passing the response body as a parameter, to deserialize and convert the response body into a `DeleteFineTuneResponse` object.
8. Finally, the method returns the deserialized `DeleteFineTuneResponse` object.
9. In case of any exceptions during the execution of the method (such as network errors), it catches the exception and re-throws it as a `RuntimeException`.

This `deleteFineTune` method provides a convenient way to delete a fine-tuned model by its ID using an HTTP DELETE request and handles the response in a structured way.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_deleteFineTune.png)
### @Override
public CompletableFuture<DeleteFineTuneResponse> deleteFineTuneAsync(String id) 
```java
@Override
public CompletableFuture<DeleteFineTuneResponse> deleteFineTuneAsync(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/models/" + id).DELETE();
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> DeleteFineTuneResponseDeserializer.deserialize(response.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `deleteFineTuneAsync` method in the `com.cloudurable.jai.OpenAIClient` class is an overridden method that deletes a specific fine tuning model asynchronously. Here are the step-by-step operations performed by this method:

1. The method takes a `String` parameter `id`, which represents the ID of the fine tuning model to be deleted.
2. A new `HttpRequest.Builder` instance `requestBuilder` is created using the `createRequestBuilder` method, which constructs the URL path for the request by appending the `id` parameter to "/models/".
3. The `DELETE()` method is called on the `requestBuilder` to set the HTTP method of the request as DELETE.
4. The `build()` method is called on `requestBuilder` to create an instance of `HttpRequest` from the builder.
5. A try-catch block is used to handle possible exceptions during the execution of the following steps.
6. The `httpClient` (an instance of `HttpClient`) sends the request asynchronously using `sendAsync()` method, passing the `HttpRequest` and `HttpResponse.BodyHandlers.ofString()` as parameters. The `ofString()` method returns a body handler that retrieves the response body as a `String`.
7. The `thenApply()` method is called on the returned `CompletableFuture<HttpResponse<String>>` to apply a function to the response when it becomes available. This function deserializes the response body using `DeleteFineTuneResponseDeserializer.deserialize()` method and returns an instance of `DeleteFineTuneResponse`.
8. The method of `thenApply()` returns a `CompletableFuture<DeleteFineTuneResponse>`, representing the result of the asynchronous operation.
9. If an exception occurs during the execution of the try block, it is caught in the catch block. In this case, the method returns a failed `CompletableFuture` containing the exception as the result.

The `deleteFineTuneAsync` method allows the deletion of a fine tuning model asynchronously by sending a DELETE request to the specified URL. The response body is then deserialized into a `DeleteFineTuneResponse` object, and the result is returned as a `CompletableFuture`.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_deleteFineTuneAsync.png)
### @Override
public CompletableFuture<FineTuneData> cancelFineTuneAsync(String id) 
```java
@Override
public CompletableFuture<FineTuneData> cancelFineTuneAsync(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/fine-tunes/" + id + "/cancel").POST(HttpRequest.BodyPublishers.ofString(""));
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> FineTuneDataDeserializer.deserialize(response.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `cancelFineTuneAsync` method is used to cancel a fine-tuning process given a specific ID. Here is a step-by-step description of what this method does:

1. The method starts with an `@Override` annotation, indicating that it overrides a method from a superclass or interface.

2. The method signature indicates that it returns a `CompletableFuture<FineTuneData>`. This suggests that the method may perform asynchronous operations and will eventually produce a result of type `FineTuneData` or an exception.

3. Inside the method, a `HttpRequest.Builder` object `requestBuilder` is created using the `createRequestBuilder` method, passing the `/fine-tunes/{id}/cancel` path as a parameter. The method also sets the HTTP request method to POST and the request body to an empty string.
 
4. A `HttpRequest` object `request` is created by calling the `build` method on the `requestBuilder` object.

5. The `httpClient` object is used to send the `request` asynchronously by calling the `sendAsync` method, passing the `request` object and an instance of `HttpResponse.BodyHandlers.ofString()` as parameters.

6. The `sendAsync` method returns a `CompletableFuture<HttpResponse<String>>`, which represents a promise to eventually receive a response of type `HttpResponse<String>`.

7. The `thenApply` method is called on the `CompletableFuture<HttpResponse<String>>` object returned by `sendAsync`. It is used to specify a `Function` that will be applied to the response body when it becomes available. In this case, the `FineTuneDataDeserializer.deserialize` method is used to deserialize the response body into an instance of `FineTuneData`.

8. If an exception occurs during the execution of the method (e.g., an error in sending the request), a `CompletableFuture` is created and failed immediately by calling the `failedFuture` method, passing the exception as a parameter.

9. The method returns the `CompletableFuture<FineTuneData>`, which the caller can use to wait for the cancellation to complete or handle any exceptions that occurred during the operation.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_cancelFineTuneAsync.png)
### @Override
public FineTuneData cancelFineTune(String id) 
```java
@Override
public FineTuneData cancelFineTune(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/fine-tunes/" + id + "/cancel").POST(HttpRequest.BodyPublishers.ofString(""));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return FineTuneDataDeserializer.deserialize(response.body());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
The `cancelFineTune` method in the `OpenAIClient` class is responsible for canceling a fine-tuning process based on the provided `id`. The method follows these steps:

1. Create a `HttpRequest.Builder` object by calling the `createRequestBuilder` method with the path "/fine-tunes/" followed by the provided `id` and "/cancel". Then, the `POST` method is called with an empty string as the request body.
2. Build the `HttpRequest` object by calling the `build` method on the `requestBuilder`.
3. Send the HTTP request using the `httpClient` object by calling the `send` method with the `request` and `HttpResponse.BodyHandlers.ofString()` as parameters. This will send a POST request to the endpoint specified by the `request` object and await the response.
4. Deserialize the response body using the `FineTuneDataDeserializer.deserialize` method. This method takes the response body as input and returns a `FineTuneData` object.
5. Return the deserialized `FineTuneData` object.

If any exceptions occur during the process, they will be caught and a new `RuntimeException` with the original exception as the cause will be thrown.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_cancelFineTune.png)
### @Override
public CompletableFuture<ClientResponse<CreateFineTuneRequest, FineTuneData>> createFineTuneAsync(CreateFineTuneRequest createFineTuneRequest) 
```java
@Override
public CompletableFuture<ClientResponse<CreateFineTuneRequest, FineTuneData>> createFineTuneAsync(CreateFineTuneRequest createFineTuneRequest) {
    final String jsonRequest = CreateFineTuneRequestSerializer.serialize(createFineTuneRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/fine-tunes").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> getCreateFineTuneResponse(createFineTuneRequest, response));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `createFineTuneAsync` method in the `com.cloudurable.jai.OpenAIClient` class performs the following steps:

1. Serializes the `createFineTuneRequest` parameter into a JSON string using the `CreateFineTuneRequestSerializer.serialize` method.
2. Builds an HTTP POST request with the JSON request body by calling `createRequestBuilderWithJsonBody("/fine-tunes")` and setting the method to `POST` and body to the serialized JSON request.
3. Sends the HTTP request asynchronously using the `httpClient.sendAsync` method and the `HttpResponse.BodyHandlers.ofString` handler.
4. Handles the response asynchronously by calling the `thenApply` method on the `CompletableFuture` returned by `httpClient.sendAsync`. The `getCreateFineTuneResponse` method is called with the `createFineTuneRequest` and `response` parameters to create the final response.
5. If any exceptions occur during the process, a `CompletableFuture` is completed exceptionally using `CompletableFuture.failedFuture` and the exception is passed as an argument.

This method utilizes the `httpClient` to make an asynchronous HTTP POST request to create a fine-tune. It sends the serialized JSON request and handles the response asynchronously, returning a `CompletableFuture` with the response data.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createFineTuneAsync.png)
### @Override
public ClientResponse<CreateFineTuneRequest, FineTuneData> createFineTune(CreateFineTuneRequest createFineTuneRequest) 
```java
@Override
public ClientResponse<CreateFineTuneRequest, FineTuneData> createFineTune(CreateFineTuneRequest createFineTuneRequest) {
    final String jsonRequest = CreateFineTuneRequestSerializer.serialize(createFineTuneRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/fine-tunes").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getCreateFineTuneResponse(createFineTuneRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCreateFineTuneRequest(e, createFineTuneRequest);
    }
}
```
The `createFineTune` method is an overridden method in the `OpenAIClient` class that takes a `CreateFineTuneRequest` object as a parameter. The method returns a `ClientResponse` object with a generic type of `CreateFineTuneRequest` and `FineTuneData`.

Here are the step-by-step descriptions of what the method does:

1. Serialize the `createFineTuneRequest` object into a JSON string using the `CreateFineTuneRequestSerializer.serialize` method.
2. Build an HTTP request by creating an `HttpRequest.Builder` object and setting the request URL to "/fine-tunes" and the method to POST. The request body is set to the JSON string using `HttpRequest.BodyPublishers.ofString`.
3. Build the final `HttpRequest` object by calling `build()` on the `requestBuilder`.
4. Try to send the HTTP request using the `httpClient` and `HttpResponse.BodyHandlers.ofString`.
5. If the request is successful and a response is received, call the `getCreateFineTuneResponse` method to parse the response and return a `ClientResponse` object with the original `createFineTuneRequest` and the HTTP response data.
6. If an exception occurs during the request execution, catch the exception and call the `getErrorResponseForCreateFineTuneRequest` method to return a `ClientResponse` object with the error information and the original `createFineTuneRequest`.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createFineTune.png)
### @Override
public CompletableFuture<FileDeleteResponse> deleteFileAsync(String id) 
```java
@Override
public CompletableFuture<FileDeleteResponse> deleteFileAsync(String id) {
    final HttpRequest.Builder requestBuilder = createRequestBuilder("/files/" + id).DELETE();
    final HttpRequest request = requestBuilder.build();
    try {
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(r -> FileDeleteResponseDeserializer.deserialize(r.body()));
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```
The `deleteFileAsync` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for deleting a file asynchronously. Here is a step-by-step description of what this method is doing:

1. It receives a parameter `id`, which represents the ID of the file to be deleted.

2. It creates a new `HttpRequest.Builder` object called `requestBuilder` and initializes it with a DELETE request to the endpoint `/files/{id}`. The `id` parameter is appended to the endpoint URL.

3. It builds the `HttpRequest` object by calling the `build` method on the `requestBuilder` object.

4. It uses the `httpClient` object to send the `request` asynchronously using the `sendAsync` method. It also uses `HttpResponse.BodyHandlers.ofString()` to specify that the response body should be returned as a string.

5. It then applies a `thenApply` function on the `sendAsync` method's CompletableFuture result. This function deserializes the response body using `FileDeleteResponseDeserializer.deserialize`.

6. If any exception occurs during the execution of the `sendAsync` method or the deserialization process, it catches the exception and returns a failed CompletableFuture using `CompletableFuture.failedFuture`.

7. Finally, the method returns the CompletableFuture of type `FileDeleteResponse`, representing the result of the asynchronous operation to delete the file.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_deleteFileAsync.png)
### @Override
public ClientResponse<ChatRequest, ChatResponse> chat(final ChatRequest chatRequest) 
```java
@Override
public ClientResponse<ChatRequest, ChatResponse> chat(final ChatRequest chatRequest) {
    final String jsonRequest = ChatRequestSerializer.serialize(chatRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/chat/completions").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getChatResponse(chatRequest, response);
    } catch (Exception e) {
        return getErrorResponseForChatRequest(e, chatRequest);
    }
}
```
The `chat` method is defined in the `OpenAIClient` class and is used to send a chat request to the AI service and retrieve a chat response.

Here is a step-by-step description of what the method does:

1. The method starts by overriding the `chat` method from the parent class.
   
2. Inside the `chat` method, the `chatRequest` parameter is passed in, representing the request to be sent to the AI service.

3. The `chatRequest` object is serialized into a JSON string using the `ChatRequestSerializer.serialize` method.

4. A new `HttpRequest.Builder` object is created and configured to send a POST request with the JSON serialized request body to the `/chat/completions` endpoint.

5. The serialized JSON request is set as the request body using the `HttpRequest.BodyPublishers.ofString` method.

6. The `requestBuilder` is used to create a new `HttpRequest` object by calling the `build` method.

7. The `httpClient` is then used to send the `HttpRequest` and retrieve the response. The response is stored in a `HttpResponse` object of type `String`.

8. The `getChatResponse` method is called, passing in the `chatRequest` and the `response` received from the AI service. This method processes the response and returns a `ClientResponse` object of type `ChatResponse`.

9. If an exception occurs during the `httpClient` request, the `catch` block will be executed. In this case, the `getErrorResponseForChatRequest` method is called, passing in the exception and the original `chatRequest`. This method handles the exception and returns an error response of type `ClientResponse` for the `chatRequest`.

10. Finally, the method returns the `ClientResponse` either from the successful response or from the error response generated in the catch block.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_chat.png)
### @Override
public ClientResponse<CompletionRequest, CompletionResponse> completion(final CompletionRequest completionRequest) 
```java
@Override
public ClientResponse<CompletionRequest, CompletionResponse> completion(final CompletionRequest completionRequest) {
    final String jsonRequest = CompletionRequestSerializer.serialize(completionRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/completions").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getCompletionResponse(completionRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCompletionRequest(e, completionRequest);
    }
}
```
The `completion` method is defined in the `com.cloudurable.jai.OpenAIClient` class and takes a `CompletionRequest` object as a parameter. Here is a step-by-step description of what this method does:

1. Serialize the `completionRequest` object into a JSON string using the `CompletionRequestSerializer.serialize` method.
2. Build an HTTP request with a JSON body by calling the `createRequestBuilderWithJsonBody` method, passing in the serialized JSON string. The request is a POST request to the "/completions" endpoint.
3. Create an instance of `HttpRequest` with the built request.
4. Send the HTTP request using the `httpClient` instance by calling the `send` method, passing in the request and an instance of `HttpResponse.BodyHandlers.ofString()` to specify that the response body should be returned as a string.
5. Receive the response from the server as an instance of `HttpResponse<String>`.
6. Call the `getCompletionResponse` method, passing in the `completionRequest` object and the response, to convert the response into a `CompletionResponse` object.
7. If there is an exception thrown while sending the request or receiving the response, catch the exception and call the `getErrorResponseForCompletionRequest` method, passing in the exception and the `completionRequest` object, to create an error response.

The method returns a `ClientResponse<CompletionRequest, CompletionResponse>`, which represents the completion request and response.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_completion.png)
### @Override
public ClientResponse<EditRequest, EditResponse> edit(final EditRequest editRequest) 
```java
@Override
public ClientResponse<EditRequest, EditResponse> edit(final EditRequest editRequest) {
    final String jsonRequest = EditRequestSerializer.serialize(editRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/edits").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getEditResponse(editRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCreateFineTuneRequest(e, editRequest);
    }
}
```
The `edit` method in the `OpenAIClient` class is responsible for sending an edit request by making an HTTP POST request to the `/edits` endpoint with the given `EditRequest` object.

Here is a step-by-step description of what this method is doing:

1. Serialize the `editRequest` object into JSON format using the `EditRequestSerializer.serialize` method.
2. Create an `HttpRequest.Builder` object using the `createRequestBuilderWithJsonBody` method, passing in the `/edits` endpoint and the serialized JSON request body.
3. Build the HTTP request using the `requestBuilder.build()` method.
4. Send the HTTP request and receive the response using the `httpClient.send` method, passing in the `request` object and using `HttpResponse.BodyHandlers.ofString()` to get the response body as a string.
5. Call the `getEditResponse` method, passing in the `editRequest` object and the response string, to parse the response and get a `ClientResponse` object with the `EditRequest` and `EditResponse` types.
6. If any exception occurs during the HTTP request, catch it and call the `getErrorResponseForCreateFineTuneRequest` method, passing in the exception and the `editRequest` object, to get an error response of the same `ClientResponse` type.

The method then returns the `ClientResponse` object, which contains the edited request and response.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_edit.png)
### @Override
public ClientResponse<EmbeddingRequest, EmbeddingResponse> embedding(EmbeddingRequest embeddingRequest) 
```java
@Override
public ClientResponse<EmbeddingRequest, EmbeddingResponse> embedding(EmbeddingRequest embeddingRequest) {
    final String jsonRequest = EmbeddingRequestSerializer.serialize(embeddingRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/embeddings").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getEmbeddingResponse(embeddingRequest, response);
    } catch (Exception e) {
        return getErrorResponseForEmbeddingRequest(e, embeddingRequest);
    }
}
```
The `embedding` method is defined in the `com.cloudurable.jai.OpenAIClient` class. It takes an `EmbeddingRequest` object as its parameter.

1. Serializing the EmbeddingRequest object:
The method begins by serializing the `embeddingRequest` parameter into a JSON string using the `EmbeddingRequestSerializer.serialize()` method. This JSON string will be used as the body of the HTTP request.

2. Building the HTTP request:
The method then builds an HTTP request using the `createRequestBuilderWithJsonBody()` method. This method creates an `HttpRequest.Builder` with the URL "/embeddings" for the request. The request is set to the POST method, and the body of the request is set to the serialized JSON string using `HttpRequest.BodyPublishers.ofString()`.

3. Sending the HTTP request:
The method builds the final `HttpRequest` object by calling `requestBuilder.build()`. It then sends the HTTP request using the `httpClient` object's `send()` method. The response from the server is returned as a `HttpResponse<String>` object.

4. Handling the response:
If the HTTP request is successful and a response is received, the method calls the `getEmbeddingResponse()` method to obtain an `EmbeddingResponse` object from the received `HttpResponse<String>` object. The `EmbeddingResponse` object is then returned as a `ClientResponse` object.

5. Handling exceptions:
If an exception occurs during the request sending process, such as a network error or a timeout, the method catches the exception and calls the `getErrorResponseForEmbeddingRequest()` method to obtain an error response as a `ClientResponse` object. The method returns this error response.

Note: The exact implementation of the `getEmbeddingResponse()` and `getErrorResponseForEmbeddingRequest()` methods is not provided in the given code snippet.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_embedding.png)
### @Override
public ClientResponse<TranscriptionRequest, AudioResponse> transcribe(TranscriptionRequest transcriptionRequest) 
```java
@Override
public ClientResponse<TranscriptionRequest, AudioResponse> transcribe(TranscriptionRequest transcriptionRequest) {
    MultipartEntityBuilder form = buildForm(transcriptionRequest);
    if (transcriptionRequest.getLanguage() != null) {
        form.addTextBody("language", transcriptionRequest.getLanguage());
    }
    try {
        final String contentType = getEncodingContentType(form);
        final HttpRequest request = createRequestBuilderWithBody("/audio/transcriptions").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
        return RequestResponseUtils.getTranscriptionResponse(transcriptionRequest, response);
    } catch (Exception e) {
        return RequestResponseUtils.getErrorResponseForTranscriptionRequest(e, transcriptionRequest);
    }
}
```
#### Method: transcribe(TranscriptionRequest transcriptionRequest)

This method is an implementation of the `transcribe()` method defined in the `com.cloudurable.jai.OpenAIClient` class. It takes a `TranscriptionRequest` object as a parameter and returns a `ClientResponse` object with `TranscriptionRequest` and `AudioResponse` as generic types.

The method begins by building a `MultipartEntityBuilder` object named `form` using the `buildForm(transcriptionRequest)` method. This builder is used to create a form that will be sent as a request body.

Next, it checks if the `language` field of the `transcriptionRequest` object is not null. If it is not null, it adds a text body parameter "language" with the value of `transcriptionRequest.getLanguage()` to the form.

Then, it gets the content type for the request using the `getEncodingContentType(form)` method.

After that, it creates an `HttpRequest` object using the `createRequestBuilderWithBody("/audio/transcriptions")` method. It sets the "Content-Type" header to the previously obtained content type. It also sets the HTTP method to POST and the request body to the `form` object that is converted into a byte array using `ofByteArray(form.build())`.

The created request is then sent using the `httpClient.send(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8))` method, which returns an `HttpResponse` object with a `String` body.

Finally, the method returns the `ClientResponse<TranscriptionRequest, AudioResponse>` object by calling the `RequestResponseUtils.getTranscriptionResponse(transcriptionRequest, response)` method on the `transcriptionRequest` and `response` objects. If any exception occurs during the process, the method catches it and returns an error response by calling the `RequestResponseUtils.getErrorResponseForTranscriptionRequest(e, transcriptionRequest)` method with the exception and `transcriptionRequest` as arguments.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_transcribe.png)
### @Override
public CompletableFuture<ClientResponse<TranscriptionRequest, AudioResponse>> transcribeAsync(TranscriptionRequest transcriptionRequest) 
```java
@Override
public CompletableFuture<ClientResponse<TranscriptionRequest, AudioResponse>> transcribeAsync(TranscriptionRequest transcriptionRequest) {
    final MultipartEntityBuilder form = buildForm(transcriptionRequest);
    final String contentType = getEncodingContentType(form);
    if (transcriptionRequest.getLanguage() != null) {
        form.addTextBody("language", transcriptionRequest.getLanguage());
    }
    try {
        final HttpRequest request = createRequestBuilderWithBody("/audio/translations").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8)).thenApply(response -> RequestResponseUtils.getTranscriptionResponse(transcriptionRequest, response)).exceptionally(e -> RequestResponseUtils.getErrorResponseForTranscriptionRequest(e, transcriptionRequest));
    } catch (Exception ex) {
        return CompletableFuture.failedFuture(ex);
    }
}
```
The `transcribeAsync` method in the `OpenAIClient` class is responsible for asynchronously transcribing a `TranscriptionRequest`. Here is a step-by-step description of what this method does:

1. The method overrides the `transcribeAsync` method from the parent class.

2. The method takes a `TranscriptionRequest` object as a parameter.

3. The method starts by building a `MultipartEntityBuilder` named `form` using the `buildForm` method and assigns it to `final MultipartEntityBuilder form`.

4. The method then calls the `getEncodingContentType` method to get the `contentType` for the request.

5. Next, the method checks if the `transcriptionRequest` has a specified language. If it does, it adds the language as a text body to the `form` using the `addTextBody` method.

6. The method then attempts to create an `HttpRequest` using a request builder.

7. The request builder is created using the `createRequestBuilderWithBody` method and passing in "/audio/translations" as the path. The `createRequestBuilderWithBody` method also sets the "Content-Type" header using the `header` method and the `contentType` variable.

8. After setting up the request builder, the method sets the request method to POST using the `POST` method.

9. The request body is created using the `HttpRequest.BodyPublishers.ofByteArray` method and passing in the result of `form.build()` as the byte array.

10. The request is then built using the `build` method of the request builder.

11. The method uses the `httpClient` to send the request asynchronously by calling `httpClient.sendAsync` and passing in the request and a `HttpResponse.BodyHandlers.ofString` as the response handler.

12. The response is then processed using the `thenApply` method. Inside the `thenApply` method, the `RequestResponseUtils.getTranscriptionResponse` method is called passing in the `transcriptionRequest` and the `response`.

13. If any exception occurs during the request or response processing, the `exceptionally` method is called. Inside the `exceptionally` method, the `RequestResponseUtils.getErrorResponseForTranscriptionRequest` method is called passing in the exception and the `transcriptionRequest`.

14. If an exception occurs during any of the previous steps, the method uses `CompletableFuture.failedFuture` to create a failed future with the exception.

15. The method finally returns a `CompletableFuture` that holds the `ClientResponse<TranscriptionRequest, AudioResponse>` result of the transcription request.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_transcribeAsync.png)
### @Override
public CompletableFuture<ClientResponse<TranslateRequest, AudioResponse>> translateAsync(TranslateRequest translateRequest) 
```java
@Override
public CompletableFuture<ClientResponse<TranslateRequest, AudioResponse>> translateAsync(TranslateRequest translateRequest) {
    MultipartEntityBuilder form = buildForm(translateRequest);
    final String contentType = getEncodingContentType(form);
    try {
        final HttpRequest request = createRequestBuilderWithBody("/audio/translations").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8)).thenApply(response -> RequestResponseUtils.getTranslateResponse(translateRequest, response)).exceptionally(e -> RequestResponseUtils.getErrorResponseForTranslateRequest(e, translateRequest));
    } catch (Exception ex) {
        return CompletableFuture.failedFuture(ex);
    }
}
```
The `translateAsync` method in the `OpenAIClient` class is sending a request to translate audio asynchronously. 

Here is a step-by-step description of what the method is doing:

1. The method overrides the `translateAsync` method from the parent class.
2. It takes a `TranslateRequest` object as a parameter.
3. It uses the `buildForm` method to build a multipart form entity using the `translateRequest`.
4. It gets the content type of the form entity using the `getEncodingContentType` method.
5. It tries to create an `HttpRequest` object with the API endpoint and sets the `Content-Type` header to the previously obtained content type.
6. It uses the `POST` method with the form entity as the body of the request.
7. It sends the request asynchronously using the `httpClient`'s `sendAsync` method, with the `HttpResponse.BodyHandlers.ofString` to handle the response as a string in `UTF-8` encoding.
8. It then applies the `RequestResponseUtils.getTranslateResponse` method to transform the response into a `ClientResponse<TranslateRequest, AudioResponse>` object, using the `translateRequest` and the response.
9. If there is an exception during the process, it will catch it and apply the `RequestResponseUtils.getErrorResponseForTranslateRequest` method to transform the exception into an error response object.
10. If any exception occurs during the execution of the method, it will be caught and a failed future will be returned.

That's the step-by-step description of the `translateAsync` method.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_translateAsync.png)
### @Override
public ClientResponse<TranslateRequest, AudioResponse> translate(TranslateRequest translateRequest) 
```java
@Override
public ClientResponse<TranslateRequest, AudioResponse> translate(TranslateRequest translateRequest) {
    MultipartEntityBuilder form = buildForm(translateRequest);
    final String contentType = getEncodingContentType(form);
    try {
        final HttpRequest request = createRequestBuilderWithBody("/audio/translations").// The Content-Type header is important, don't forget to set it.
        header("Content-Type", contentType).// Reads data from a pipeline stream.
        POST(HttpRequest.BodyPublishers.ofByteArray(form.build())).build();
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
        return RequestResponseUtils.getTranslateResponse(translateRequest, response);
    } catch (Exception e) {
        ClientErrorResponse.Builder<TranslateRequest, AudioResponse> builder = ClientErrorResponse.builder();
        return builder.exception(e).request(translateRequest).build();
    }
}
```
The `translate` method in the `OpenAIClient` class is responsible for making a translation request to an audio translation endpoint. Here is a step-by-step description of this method:

1. The method accepts a `TranslateRequest` object as a parameter.
2. It starts by building a multipart form using the `buildForm` method, which takes the `translateRequest` object and returns a `MultipartEntityBuilder` object.
3. It then retrieves the content type from the form using the `getEncodingContentType` method. This content type will be used as the `Content-Type` header in the HTTP request.
4. Next, it creates an `HttpRequest` object by using the `createRequestBuilderWithBody` method with the endpoint path ("/audio/translations") and sets the `Content-Type` header to the previously retrieved content type.
5. The request is sent as a POST request with the body containing the form data converted to a byte array using `HttpRequest.BodyPublishers.ofByteArray`.
6. The response is received using the `httpClient.send` method, passing in the request and a UTF-8 string response handler. This returns an `HttpResponse<String>` object.
7. Finally, the `RequestResponseUtils.getTranslateResponse` method is called with the `translateRequest` object and the response object to extract the relevant data and return a `ClientResponse<TranslateRequest, AudioResponse>` object.
8. If an exception occurs during any of the steps above, the catch block will handle it by creating a `ClientErrorResponse.Builder` object, setting the exception and the original request, and finally building and returning the `ClientResponse` object.

Note: The `HttpClient` object referenced as `httpClient` is expected to be initialized elsewhere in the class or passed as a constructor parameter.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_translate.png)
### @Override
public ClientResponse<CreateImageRequest, ImageResponse> createImage(CreateImageRequest imageRequest) 
```java
@Override
public ClientResponse<CreateImageRequest, ImageResponse> createImage(CreateImageRequest imageRequest) {
    final String jsonRequest = ImageRequestSerializer.buildJson(imageRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/images/generations").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    try {
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getCreateImageResponse(imageRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCreateImageRequest(e, imageRequest);
    }
}
```
The `createImage` method is defined in the `com.cloudurable.jai.OpenAIClient` class. Here is a step-by-step description of what this method does based on its body:

1. The method overrides the `createImage` method from the `ClientResponse` interface. It takes in a parameter of type `CreateImageRequest` and returns a `ClientResponse` object with generic types `CreateImageRequest` and `ImageResponse`.

2. Inside the method, a JSON request body is built using the `ImageRequestSerializer.buildJson` method and the `imageRequest` parameter. This JSON request represents the image to be created.

3. A `HttpRequest.Builder` object is then created with the URL path "/images/generations" and the HTTP method set to POST. The request builder is also initialized with the JSON request body.

4. A `HttpRequest` object is constructed using the request builder's `build` method.

5. The `httpClient` sends the constructed HTTP request and receives a `HttpResponse` object. The response's body is read as a `String`.

6. The method `getCreateImageResponse` is called with the `imageRequest` and `response` parameters to obtain a `ClientResponse` object representing the result of the image creation.

7. If any exceptions occur during the execution of the HTTP request, the method `getErrorResponseForCreateImageRequest` is called with the exception and `imageRequest` parameters to obtain a `ClientResponse` object representing an error response.

8. The method returns either the successful create image response or the error response obtained from the previous steps.

Note: The actual implementation of the `getCreateImageResponse` and `getErrorResponseForCreateImageRequest` methods is not provided in the given code snippet.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createImage.png)
### @Override
public ClientResponse<EditImageRequest, ImageResponse> editImage(EditImageRequest imageRequest) 
```java
@Override
public ClientResponse<EditImageRequest, ImageResponse> editImage(EditImageRequest imageRequest) {
    MultipartEntityBuilder form = ImageRequestSerializer.buildEditForm(imageRequest);
    try {
        final String contentType = getEncodingContentType(form);
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody("/images/edits").header("Content-Type", contentType).POST(HttpRequest.BodyPublishers.ofByteArray(form.build()));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getEditImageResponse(imageRequest, response);
    } catch (Exception e) {
        return getErrorResponseForEditImageRequest(e, imageRequest);
    }
}
```
The `editImage` method in the `OpenAIClient` class is responsible for editing an image based on the provided `EditImageRequest`. Here is a step-by-step description of what the method does:

1. The method receives an `EditImageRequest` as a parameter.
2. It uses the `ImageRequestSerializer.buildEditForm` method to build a `MultipartEntityBuilder` form based on the `imageRequest`.
3. The method gets the content type of the form by calling the `getEncodingContentType` method.
4. It creates an `HttpRequest.Builder` object by calling the `createRequestBuilderWithBody` method with the endpoint "/images/edits", and sets the "Content-Type" header with the obtained content type.
5. The body of the request is set to be the raw bytes of the form by calling the `POST(HttpRequest.BodyPublishers.ofByteArray(form.build()))` method on the request builder.
6. The final `HttpRequest` object is obtained by calling the `build` method on the request builder.
7. The request is sent using the `httpClient` by calling `httpClient.send(request, HttpResponse.BodyHandlers.ofString())`.
8. The response is received as an `HttpResponse<String>`.
9. The `getEditImageResponse` method is called to retrieve the `ImageResponse` object from the response and return a `ClientResponse` object with the original `EditImageRequest` and the extracted `ImageResponse`.
10. If an exception occurs during the process, the `getErrorResponseForEditImageRequest` method is called to handle the error and return a `ClientResponse` object with the error information and the original `EditImageRequest`.

That's the step-by-step description of what the `editImage` method does based on its body.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_editImage.png)
### @Override
public ClientResponse<CreateImageVariationRequest, ImageResponse> createImageVariation(CreateImageVariationRequest imageRequest) 
```java
@Override
public ClientResponse<CreateImageVariationRequest, ImageResponse> createImageVariation(CreateImageVariationRequest imageRequest) {
    MultipartEntityBuilder form = ImageRequestSerializer.buildVariationForm(imageRequest);
    try {
        final String contentType = getEncodingContentType(form);
        final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody("/images/variations").header("Content-Type", contentType).POST(HttpRequest.BodyPublishers.ofByteArray(form.build()));
        final HttpRequest request = requestBuilder.build();
        final HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
        return getCreateVariationImageResponse(imageRequest, response);
    } catch (Exception e) {
        return getErrorResponseForCreateImageVariationRequest(e, imageRequest);
    }
}
```
The `createImageVariation` method in the `OpenAIClient` class is responsible for creating a variation of an image based on the given `CreateImageVariationRequest`.

Here is a step-by-step description of what this method does:

1. It takes an instance of `CreateImageVariationRequest` as a parameter.

2. It builds a `MultipartEntityBuilder` named `form` using the `ImageRequestSerializer.buildVariationForm` method. This method is responsible for constructing the multipart form data based on the given `imageRequest`.

3. It retrieves the content type from the `form` using the `getEncodingContentType` method.

4. It creates a new `HttpRequest.Builder` named `requestBuilder` with the endpoint path "/images/variations" and sets the "Content-Type" header to the retrieved `contentType`. It then sets the HTTP method to POST and the request body to the `form` data converted into a byte array using `HttpRequest.BodyPublishers.ofByteArray(form.build())`.

5. It builds the final `HttpRequest` instance named `request` using the `requestBuilder`.

6. It sends the HTTP request using the `httpClient` instance and retrieves the response as an `HttpResponse<String>`.

7. It calls the `getCreateVariationImageResponse` method with the `imageRequest` and the received `response` to convert the response into a `ClientResponse` instance representing the image variation creation result.

8. If there is an exception during the execution of the above steps, it catches the exception, and calls the `getErrorResponseForCreateImageVariationRequest` method with the caught exception and the `imageRequest` to handle the error and get an appropriate error response.

9. Finally, it returns the `ClientResponse` representing either the successful image variation creation response or the error response.

This method is essentially responsible for the creation of an image variation by sending a POST request with the appropriate form data to the "/images/variations" endpoint and handling the response accordingly.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createImageVariation.png)
### @Override
public CompletableFuture<ClientResponse<CreateImageRequest, ImageResponse>> createImageAsync(CreateImageRequest imageRequest) 
```java
@Override
public CompletableFuture<ClientResponse<CreateImageRequest, ImageResponse>> createImageAsync(CreateImageRequest imageRequest) {
    final String jsonRequest = ImageRequestSerializer.buildJson(imageRequest);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/images/generations").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> getCreateImageResponse(imageRequest, response)).exceptionally(e -> getErrorResponseForCreateImageRequest(e, imageRequest));
}
```
The `createImageAsync` method defined in class `com.cloudurable.jai.OpenAIClient` is an asynchronous method for creating an image. Below is a step-by-step description of what this method does:

1. The method overrides the `createImageAsync` method from its superclass (or interface) signature.

2. It takes a parameter `imageRequest` of type `CreateImageRequest`, which is an object containing the necessary information for image creation.

3. The method starts by building a JSON request using the `ImageRequestSerializer.buildJson` method, passing in the `imageRequest` object. This method serializes the `imageRequest` object into a JSON string representation.

4. The next step is to create a `HttpRequest.Builder` with a JSON body. The method `createRequestBuilderWithJsonBody` is called, passing in the endpoint path `/images/generations`. This method creates a `HttpRequest.Builder` object and sets the HTTP method to POST and the body of the request to the JSON string representation created in the previous step.

5. The `HttpRequest.Builder` is used to build an actual `HttpRequest` object by calling the `build` method.

6. The `HttpRequest` is then sent asynchronously using the `httpClient.sendAsync` method, passing in the request and a handler for the response body.

7. Once the response is received, the `thenApply` method is called on the returned `CompletableFuture` to process the response and return a `ClientResponse` object of type `CreateImageRequest` and `ImageResponse`. The `getCreateImageResponse` method is called, passing in the original `imageRequest` object and the response received. This method processes the response and constructs a `ClientResponse` object.

8. In case of failure or exception during the process, the `exceptionally` method is called on the `CompletableFuture` to handle the exception. The `getErrorResponseForCreateImageRequest` method is called, passing in the exception object and the original `imageRequest` object. This method handles the exception and constructs an error response object.

9. Finally, the `CompletableFuture` representing the asynchronous result is returned.

This method essentially serializes the `imageRequest` object, creates a POST request with a JSON body, sends the request asynchronously using an HTTP client, and then processes the response or handles any exceptions that occur during the process.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createImageAsync.png)
### @Override
public CompletableFuture<ClientResponse<EditImageRequest, ImageResponse>> editImageAsync(EditImageRequest imageRequest) 
```java
@Override
public CompletableFuture<ClientResponse<EditImageRequest, ImageResponse>> editImageAsync(EditImageRequest imageRequest) {
    MultipartEntityBuilder form = ImageRequestSerializer.buildEditForm(imageRequest);
    final String contentType = getEncodingContentType(form);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody("/images/edits").header("Content-Type", contentType).POST(HttpRequest.BodyPublishers.ofByteArray(form.build()));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> getEditImageResponse(imageRequest, response)).exceptionally(e -> getErrorResponseForEditImageRequest(e, imageRequest));
}
```
The `editImageAsync` method in the `com.cloudurable.jai.OpenAIClient` class takes an `EditImageRequest` object as a parameter and returns a `CompletableFuture` object representing a client response containing an `EditImageRequest` and an `ImageResponse`.

Here is a step-by-step description of what the method does:

1. It creates a new `MultipartEntityBuilder` object called `form` using the `buildEditForm` method from `ImageRequestSerializer` class, passing the `imageRequest` parameter.
2. It calls the `getEncodingContentType` method to retrieve the encoding content type based on the `form` object.
3. It creates a new `HttpRequest.Builder` object called `requestBuilder` using the `createRequestBuilderWithBody` method, passing the endpoint("/images/edits") and the HTTP method `POST`. It also sets the "Content-Type" header with the retrieved `contentType` value.
4. It creates a `HttpRequest` object called `request` by calling the `build` method on `requestBuilder`.
5. It sends the `request` using the `httpClient` object, asynchronously, calling the `sendAsync` method with the `request` and the `HttpResponse.BodyHandlers.ofString()` handler, which specifies the response body should be handled as a string.
6. It processes the response using the `thenApply` method of the returned `CompletableFuture`. This method takes a lambda function that receives the response and converts it into the expected `ClientResponse` object by calling the `getEditImageResponse` method, passing the original `imageRequest` and the `response`.
7. If an exception occurs during the process, it is handled using the `exceptionally` method of the `CompletableFuture`. This method takes a lambda function that receives the exception and converts it into an error response using the `getErrorResponseForEditImageRequest` method, passing the exception and the original `imageRequest`.

Overall, the `editImageAsync` method prepares the necessary HTTP request with the `EditImageRequest` data, sends it asynchronously, and handles the response or any exceptions that may occur during the process.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_editImageAsync.png)
### @Override
public CompletableFuture<ClientResponse<CreateImageVariationRequest, ImageResponse>> createImageVariationAsync(CreateImageVariationRequest imageRequest) 
```java
@Override
public CompletableFuture<ClientResponse<CreateImageVariationRequest, ImageResponse>> createImageVariationAsync(CreateImageVariationRequest imageRequest) {
    final MultipartEntityBuilder form = ImageRequestSerializer.buildVariationForm(imageRequest);
    final String contentType = getEncodingContentType(form);
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithBody("/images/variations").header("Content-Type", contentType).POST(HttpRequest.BodyPublishers.ofByteArray(form.build()));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply(response -> getCreateVariationImageResponse(imageRequest, response)).exceptionally(e -> getErrorResponseForCreateImageVariationRequest(e, imageRequest));
}
```
The `createImageVariationAsync` method in the `OpenAIClient` class is responsible for creating an image variation asynchronously. Here is a step-by-step description of what this method does based on its body:

1. The method is annotated with `@Override`, indicating that it overrides a method from a superclass or interface.

2. The method accepts a parameter `imageRequest` of type `CreateImageVariationRequest`, which is used to specify the details of the image variation to be created.

3. Inside the method, a `MultipartEntityBuilder` named `form` is created using the `buildVariationForm` method from `ImageRequestSerializer`. This builder is used to construct the multipart form data for the image request.

4. The `getEncodingContentType` method is called to determine the content type of the request. This information is then stored in the `contentType` variable.

5. A `HttpRequest.Builder` named `requestBuilder` is created, with the path set to "/images/variations". The "Content-Type" header is set to the `contentType` value obtained earlier. The request method is set to "POST", and the request body is set to the byte array representation of the `form` using `ofByteArray` method from `HttpRequest.BodyPublishers`.

6. The `requestBuilder` is then used to create a `HttpRequest` instance named `request`, which represents the HTTP request to be sent.

7. The `httpClient` (assumed to be an instance of `HttpClient`) sends the `request` asynchronously using `sendAsync` method. The response is handled by `HttpResponse.BodyHandlers.ofString()`.

8. The result of the async request is then transformed using `thenApply` method, which calls the `getCreateVariationImageResponse` method to obtain the `ImageResponse` object corresponding to the `CreateImageVariationRequest` and the received `response`.

9. If an exception occurs during the asynchronous request, it is caught and processed using the `exceptionally` method. The `getErrorResponseForCreateImageVariationRequest` method is called to obtain the appropriate error response for the failed request.

10. Finally, the method returns a `CompletableFuture` of type `ClientResponse<CreateImageVariationRequest, ImageResponse>`, which represents the asynchronous result of the method call.

Overall, the `createImageVariationAsync` method builds and sends a multipart POST request to create an image variation based on the provided `imageRequest`. It then transforms the response and handles any exceptions that may occur during the process.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_createImageVariationAsync.png)
### public CompletableFuture<ClientResponse<EmbeddingRequest, EmbeddingResponse>> embeddingAsync(final EmbeddingRequest embeddingRequest) 
```java
public CompletableFuture<ClientResponse<EmbeddingRequest, EmbeddingResponse>> embeddingAsync(final EmbeddingRequest embeddingRequest) {
    final String jsonRequest = EmbeddingRequestSerializer.serialize(embeddingRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/embeddings").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply((Function<HttpResponse<String>, ClientResponse<EmbeddingRequest, EmbeddingResponse>>) response -> getEmbeddingResponse(embeddingRequest, response)).exceptionally(e -> getErrorResponseForEmbeddingRequest(e, embeddingRequest));
}
```
The method `embeddingAsync` defined in the class `com.cloudurable.jai.OpenAIClient` performs the following steps:

1. Serializes the `embeddingRequest` parameter into a JSON string using the `EmbeddingRequestSerializer.serialize` method.

2. Builds an HTTP request with the following characteristics:
   - Uses the POST method
   - Sets the body of the request to the serialized JSON string
   - The request URL is set to "/embeddings"
   
3. Sends the HTTP request asynchronously using the `httpClient.sendAsync` method, which returns a `CompletableFuture` of `HttpResponse<String>`. This represents the future completion of the HTTP request.

4. Applies a callback function using the `thenApply` method on the `CompletableFuture`. This callback function takes the `HttpResponse<String>` as input and returns a `ClientResponse<EmbeddingRequest, EmbeddingResponse>`. The implementation of this callback function is defined as a lambda expression and uses the `getEmbeddingResponse` method to convert the HTTP response into a `ClientResponse` object. 

5. Uses the `exceptionally` method on the `CompletableFuture` to specify a fallback callback function that will be invoked if an exception occurs during the execution of the previous steps. This fallback callback function takes the exception as input and returns an error response of type `ClientResponse<EmbeddingRequest, EmbeddingResponse>`. The implementation of this fallback callback function is defined as a lambda expression and uses the `getErrorResponseForEmbeddingRequest` method to generate the error response.

6. The result of step 4 or 5 (depending on whether an exception occurred or not) is returned as the final result of the `embeddingAsync` method, which is a `CompletableFuture` of `ClientResponse<EmbeddingRequest, EmbeddingResponse>`. This represents the future completion of the embedding operation.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_embeddingAsync.png)
### @Override
public CompletableFuture<ClientResponse<EditRequest, EditResponse>> editAsync(EditRequest editRequest) 
```java
@Override
public CompletableFuture<ClientResponse<EditRequest, EditResponse>> editAsync(EditRequest editRequest) {
    final String jsonRequest = EditRequestSerializer.serialize(editRequest);
    // Build and send the HTTP request
    final HttpRequest.Builder requestBuilder = createRequestBuilderWithJsonBody("/edits").POST(HttpRequest.BodyPublishers.ofString(jsonRequest));
    final HttpRequest request = requestBuilder.build();
    return httpClient.sendAsync(request, HttpResponse.BodyHandlers.ofString()).thenApply((Function<HttpResponse<String>, ClientResponse<EditRequest, EditResponse>>) response -> getEditResponse(editRequest, response)).exceptionally(e -> getErrorResponseForCreateFineTuneRequest(e, editRequest));
}
```
The `editAsync` method in the `com.cloudurable.jai.OpenAIClient` class is responsible for sending an edit request asynchronously. Here is a step-by-step description of what the method does:

1. It takes an `EditRequest` object as a parameter.

2. The `EditRequest` object is serialized into JSON using the `EditRequestSerializer.serialize` method.

3. A new `HttpRequest.Builder` object is created with the path `/edits` and the HTTP method set to POST. The JSON request body is attached to the request using the `HttpRequest.BodyPublishers.ofString` method.

4. The `HttpRequest.Builder` object is used to build an actual `HttpRequest` object.

5. The `httpClient` (assuming it is a valid `HttpClient` object) sends the `HttpRequest` asynchronously using the `sendAsync` method. It returns a `CompletableFuture<HttpResponse<String>>` which represents the future completion of the HTTP request.

6. The `HttpResponse.BodyHandlers.ofString` is used to specify the response body handler to convert the response body to a `String`.

7. The `thenApply` method is called on the `CompletableFuture<HttpResponse<String>>` object, providing a lambda function as an argument. This lambda function takes the `HttpResponse<String>` as input and returns a `ClientResponse<EditRequest, EditResponse>` object. This lambda function is responsible for mapping the response to the appropriate `ClientResponse` object.

8. The lambda function calls the `getEditResponse` method passing the `editRequest` and the `HttpResponse<String>` object as parameters. This method is responsible for creating a `ClientResponse` object based on the provided response.

9. If any exceptions occur during the execution of the `sendAsync` method or the lambda function, the `exceptionally` method is called on the `CompletableFuture<HttpResponse<String>>` object. It takes a lambda function as an argument, which handles the exception and returns an `ClientResponse` object representing an error response.

10. The `getErrorResponseForCreateFineTuneRequest` method is called passing the exception (`e`) and the `editRequest` object as parameters. This method is responsible for creating an error response `ClientResponse` based on the provided exception.

11. Finally, the method returns the resulting `CompletableFuture<ClientResponse<EditRequest, EditResponse>>` object.

The above steps outline the overall process of the `editAsync` method, from serializing the edit request to handling the response (including exceptions) and returning the future completion of the method.
![sequence diagram](./images/com_cloudurable_jai_OpenAIClient_editAsync.png)
