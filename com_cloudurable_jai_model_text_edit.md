# com.cloudurable.jai.model.text.edit
![class diagram](./images/com_cloudurable_jai_model_text_edit.png)
## EditRequest

The `EditRequest` class extends the `TextRequest` class and represents an object that is used for making edit requests to modify text.
## EditChoice

The `EditChoice` class is a subclass of `Choice` and represents an edit choice in a text-based interaction. It is used to provide options for users to make edits or changes to a certain text or prompt.
## EditRequestSerializer

The `EditRequestSerializer` class is responsible for serializing `EditRequest` objects into a JSON string representation. It provides the functionality to convert the `EditRequest` object into a format compatible with the OpenAI API. The class contains a single public static method, `serialize`, which takes an `EditRequest` object as input and returns the serialized JSON string representation of the object. The serialization process involves constructing a JSON body by appending key-value pairs based on the properties of the `EditRequest` object. The `JsonSerializer` is used to efficiently build the JSON string. Overall, the `EditRequestSerializer` class enables the conversion of `EditRequest` objects into JSON strings that can be sent to the OpenAI API for chat completion requests.
### public static String serialize(EditRequest request) 
```java
public static String serialize(EditRequest request) {
    final JsonSerializer jsonBodyBuilder = new JsonSerializer();
    // start JSON request body for an open ai API chat request
    jsonBodyBuilder.startObject();
    SerializerUtils.outputModel(request, jsonBodyBuilder);
    jsonBodyBuilder.addAttribute("input", request.getInput());
    jsonBodyBuilder.addAttribute("instruction", request.getInstruction());
    SerializerUtils.outputTextParams(request, jsonBodyBuilder);
    // end JSON request body for an open ai API chat request
    jsonBodyBuilder.endObject();
    return jsonBodyBuilder.toString();
}
```
The `serialize` method, defined in the `EditRequestSerializer` class, is used to convert an `EditRequest` object into a JSON String representation.

Here is a step-by-step description of what the `serialize` method does:

1. Create a new instance of the `JsonSerializer` class, called `jsonBodyBuilder`. This class is responsible for building the JSON request body.
2. Start building the JSON request body by calling the `startObject` method on the `jsonBodyBuilder` instance. This method adds the opening curly brace `{` to the JSON.
3. Call a utility method called `outputModel` from the `SerializerUtils` class, passing the `request` object and the `jsonBodyBuilder` instance. This utility method is responsible for adding any additional model-specific attributes to the JSON.
4. Add the "input" attribute to the JSON by calling the `addAttribute` method on the `jsonBodyBuilder` instance and passing in the value of `request.getInput()`.
5. Add the "instruction" attribute to the JSON by calling the `addAttribute` method on the `jsonBodyBuilder` instance and passing in the value of `request.getInstruction()`.
6. Call another utility method called `outputTextParams` from the `SerializerUtils` class, passing the `request` object and the `jsonBodyBuilder` instance. This utility method is responsible for adding any additional text-specific attributes to the JSON.
7. Finish building the JSON request body by calling the `endObject` method on the `jsonBodyBuilder` instance. This method adds the closing curly brace `}` to the JSON.
8. Convert the `jsonBodyBuilder` instance to a JSON String by calling the `toString` method.
9. Return the JSON String representation.
![sequence diagram](./images/com_cloudurable_jai_model_text_edit_EditRequestSerializer_serialize.png)
## EditResponseDeserializer

This class, `EditResponseDeserializer`, is responsible for deserializing JSON string representations of `EditResponse` objects into Java objects. It takes a JSON body as input and parses it using the JsonParser from the `jparse` library. The deserialization process involves extracting the values from the JSON object and constructing a `EditResponse` object with the deserialized values.
### public static EditResponse deserialize(final String jsonBody) 
```java
public static EditResponse deserialize(final String jsonBody) {
    final JsonParser parser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = parser.parse(jsonBody).asObject();
    final String object = objectNode.getString("object");
    final int createdTime = objectNode.getInt("created");
    final Usage usage = DeserializerUtils.deserializeUsage(objectNode.getObjectNode("usage"));
    final ArrayNode choicesArray = objectNode.getArrayNode("choices");
    final List<EditChoice> choices = choicesArray.mapObjectNode(choiceNode -> EditChoice.builder().index(choiceNode.getInt("index")).text(choiceNode.getString("text")).build());
    return EditResponse.builder().object(object).created(Instant.ofEpochSecond(createdTime)).usage(usage).choices(choices).build();
}
```
The `deserialize` method in the `EditResponseDeserializer` class is used to deserialize a JSON string into an instance of the `EditResponse` class. Here is a step-by-step description of what the method is doing based on its body:

1. Create a new `JsonParser` object by using the `JsonParserBuilder.builder().build()` method.
2. Parse the `jsonBody` string using the `parse` method of the `JsonParser` object and cast the result into an `ObjectNode`.
3. Get the value of the `"object"` field from the `objectNode` and assign it to the `object` variable of type `String`.
4. Get the value of the `"created"` field from the `objectNode` and assign it to the `createdTime` variable of type `int`.
5. Deserialize the `"usage"` field from the `objectNode` into an instance of the `Usage` class using the `deserializeUsage` method of the `DeserializerUtils` class, and assign it to the `usage` variable of type `Usage`.
6. Get the array of `"choices"` from the `objectNode` and assign it to the `choicesArray` variable of type `ArrayNode`.
7. Map each element of the `choicesArray` into an `EditChoice` object using the `mapObjectNode` method. For each element, create a new `EditChoice` object by using the `EditChoice.builder().index(choiceNode.getInt("index")).text(choiceNode.getString("text")).build()` method, and assign it to the `choices` list variable of type `List<EditChoice>`.
8. Create a new instance of the `EditResponse` class by using the `EditResponse.builder().object(object).created(Instant.ofEpochSecond(createdTime)).usage(usage).choices(choices).build()` method, and return it as the result of the method.

Overall, this method takes a JSON string, parses it using a `JsonParser`, extracts the necessary values, deserializes the nested objects, and constructs an instance of the `EditResponse` class with the extracted data.
![sequence diagram](./images/com_cloudurable_jai_model_text_edit_EditResponseDeserializer_deserialize.png)
## EditResponse

The `EditResponse` class extends the `TextResponse` class and represents the response from an edit request in a text-based interaction.
