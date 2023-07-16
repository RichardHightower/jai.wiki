# com.cloudurable.jai.model.text.completion
![class diagram](./images/com_cloudurable_jai_model_text_completion.png)
## CompletionChoice

The `CompletionChoice` class is a subclass of `Choice` that represents a choice for text completion. This class is used to provide options for completing text input.
## CompletionRequestSerializer

The `CompletionRequestSerializer` class provides serialization functionality for `ChatRequest` objects. It is responsible for converting `ChatRequest` objects into a JSON string representation that is compatible with the OpenAI API. The class contains a single public static method, `serialize`, which takes a `ChatRequest` object as input and returns the serialized JSON string representation of the object. The serialization process involves constructing a JSON body by appending key-value pairs based on the properties of the `ChatRequest` object. The `StringBuilder` class is used to efficiently build the JSON string. The `serialize` method handles different data types and formats each property appropriately. Overall, the `CompletionRequestSerializer` class enables the conversion of `ChatRequest` objects into JSON strings that can be sent to the OpenAI API for chat completion requests.
### public static String serialize(CompletionRequest request) 
```java
public static String serialize(CompletionRequest request) {
    final JsonSerializer jsonBodyBuilder = new JsonSerializer();
    // start JSON request body for an open ai API chat request
    jsonBodyBuilder.startObject();
    SerializerUtils.outputModel(request, jsonBodyBuilder);
    jsonBodyBuilder.addAttribute("prompt", request.getPrompt());
    jsonBodyBuilder.addAttribute("suffix", request.getSuffix());
    jsonBodyBuilder.addAttribute("echo", request.isEcho());
    jsonBodyBuilder.addAttribute("logprobs", request.getLogprobs());
    jsonBodyBuilder.addAttribute("stream", request.isStream());
    jsonBodyBuilder.addAttribute("best_of", request.getBestOf());
    SerializerUtils.outputTextParams(request, jsonBodyBuilder);
    SerializerUtils.outputCompletionParams(request, jsonBodyBuilder);
    // end JSON request body for an open ai API chat request
    jsonBodyBuilder.endObject();
    return jsonBodyBuilder.toString();
}
```
The `serialize` method in the `CompletionRequestSerializer` class is responsible for converting a `CompletionRequest` object into a JSON string representation.

Here is a step-by-step description of what the method does based on its body:

1. Create a new `JsonSerializer` object called `jsonBodyBuilder`.
2. Start building the JSON request body by calling the `startObject` method on `jsonBodyBuilder`.
3. Use the `SerializerUtils.outputModel` method to output the model attributes of the `CompletionRequest` object to the `jsonBodyBuilder`.
4. Add the following attributes to the JSON request body using the corresponding methods on `jsonBodyBuilder`:
   - "prompt" attribute using `request.getPrompt()`
   - "suffix" attribute using `request.getSuffix()`
   - "echo" attribute using `request.isEcho()`
   - "logprobs" attribute using `request.getLogprobs()`
   - "stream" attribute using `request.isStream()`
   - "best_of" attribute using `request.getBestOf()`
5. Use the `SerializerUtils.outputTextParams` method to output the text parameters of the `CompletionRequest` object to the `jsonBodyBuilder`.
6. Use the `SerializerUtils.outputCompletionParams` method to output the completion parameters of the `CompletionRequest` object to the `jsonBodyBuilder`.
7. End the JSON request body by calling the `endObject` method on `jsonBodyBuilder`.
8. Convert the `jsonBodyBuilder` to a string representation using the `toString` method.
9. Return the JSON string representation as the result of the method.

The overall purpose of the `serialize` method is to serialize the `CompletionRequest` object into a JSON string that can be sent as a request body for an Open AI API chat request.
![sequence diagram](./images/com_cloudurable_jai_model_text_completion_CompletionRequestSerializer_serialize.png)
## CommonCompletionRequest

The `CommonCompletionRequest` is an abstract class that extends the `TextRequest` class. It serves as a foundation for common completion requests.
## CompletionResponseDeserializer

The `CompletionResponseDeserializer` class is responsible for deserializing JSON string representations of `CompletionResponse` objects into Java objects. It utilizes the `JsonParser` from the jparse library to parse the JSON body as input. During the deserialization process, it extracts the values from the JSON object and constructs a `CompletionResponse` object with the deserialized values.
### public static CompletionResponse deserialize(final String jsonBody) 
```java
public static CompletionResponse deserialize(final String jsonBody) {
    final JsonParser parser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = parser.parse(jsonBody).asObject();
    final String id = objectNode.getString("id");
    final String object = objectNode.getString("object");
    final int createdTime = objectNode.getInt("created");
    final Usage usage = DeserializerUtils.deserializeUsage(objectNode.getObjectNode("usage"));
    final ArrayNode choicesArray = objectNode.getArrayNode("choices");
    final List<CompletionChoice> choices = choicesArray.mapObjectNode(choiceNode -> CompletionChoice.builder().finishReason(DeserializerUtils.deserializeFinishReason(choiceNode.getString("finish_reason"))).index(choiceNode.getInt("index")).text(choiceNode.getString("text")).logprobs(getLogprobs(choiceNode)).build());
    return CompletionResponse.builder().id(id).object(object).created(Instant.ofEpochSecond(createdTime)).usage(usage).choices(choices).build();
}
```
The `deserialize` method in the `CompletionResponseDeserializer` class is responsible for parsing a JSON string and creating a `CompletionResponse` object based on the data in the JSON.

Here is a step-by-step description of what the `deserialize` method does:

1. It takes a JSON string (`jsonBody`) as input.
2. It creates a new `JsonParser` using the `JsonParserBuilder` class.
3. It parses the `jsonBody` using the `parser.parse(jsonBody)` method and stores the result as an `ObjectNode` in the `objectNode` variable.
4. It gets the value of the "id" field from the `objectNode` and stores it in the `id` variable as a string.
5. It gets the value of the "object" field from the `objectNode` and stores it in the `object` variable as a string.
6. It gets the value of the "created" field from the `objectNode` and stores it in the `createdTime` variable as an integer.
7. It calls the `DeserializerUtils.deserializeUsage` method with the "usage" field value from the `objectNode` as input and stores the result in the `usage` variable as a `Usage` object.
8. It gets the value of the "choices" field from the `objectNode` and stores it in the `choicesArray` variable as an `ArrayNode`.
9. It maps over the `choicesArray` using the `mapObjectNode` method, and for each `choiceNode`, it creates a `CompletionChoice` object by calling the `CompletionChoice.builder()` method and setting the `finishReason`, `index`, `text`, and `logprobs` fields based on the corresponding values in the `choiceNode`. The resulting `CompletionChoice` objects are stored in a `List<CompletionChoice>` named `choices`.
10. It uses the `id`, `object`, `createdTime`, `usage`, and `choices` variables to create a new `CompletionResponse` object using the `CompletionResponse.builder()` method and returns it.

This method essentially takes a JSON string, extracts specific fields from the JSON, and uses those fields to construct a `CompletionResponse` object.
![sequence diagram](./images/com_cloudurable_jai_model_text_completion_CompletionResponseDeserializer_deserialize.png)
## CompletionResponse

The `CompletionResponse` class represents a response from the text completion API. It is a subclass of `TextResponse` and is used to handle and represent completion responses from the API.
## CompletionRequest

The `CompletionRequest` class is a subclass of `CommonCompletionRequest` and is used to generate text completions based on a given prompt. It represents a completion request for this purpose.
