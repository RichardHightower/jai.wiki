# com.cloudurable.jai.model.moderation
![class diagram](./images/com_cloudurable_jai_model_moderation.png)
## CreateModerationRequest

The `CreateModerationRequest` class is a public class that implements the `Request` interface. It represents a request to create a moderation request.
## CreateModerationRequestSerializer

`CreateModerationRequestSerializer` is a public class that is responsible for serializing and deserializing moderation requests. This class provides methods to convert moderation request objects to and from JSON format, allowing for easy communication and storage of moderation-related data.
### public static String serialize(CreateModerationRequest request) 
```java
public static String serialize(CreateModerationRequest request) {
    final JsonSerializer jsonSerializer = new JsonSerializer();
    jsonSerializer.startObject();
    jsonSerializer.addAttribute("input", request.getInput());
    jsonSerializer.addAttributeIf("model", request.getModel());
    jsonSerializer.endObject();
    return jsonSerializer.toString();
}
```
The `serialize` method defined in the `CreateModerationRequestSerializer` class is used to convert a `CreateModerationRequest` object into a JSON string representation.

Here is a step-by-step description of what the method does:

1. Create a new `JsonSerializer` object to handle the serialization process.

2. Start the JSON object by calling the `startObject` method on the `jsonSerializer`.

3. Add an attribute to the JSON object with the key "input" and the value `request.getInput()` by calling the `addAttribute` method on the `jsonSerializer`.

4. Check if the `request.getModel()` is not null using the `if` condition.

5. If the `request.getModel()` is not null, add an attribute to the JSON object with the key "model" and the value `request.getModel()` by calling the `addAttributeIf` method on the `jsonSerializer`. This step is optional and depends on whether the `request` object has a non-null `model` attribute.

6. End the JSON object by calling the `endObject` method on the `jsonSerializer`.

7. Convert the `jsonSerializer` object to a string representation of the JSON by calling the `toString` method on the `jsonSerializer`.

8. Return the string representation of the JSON as the result of the `serialize` method.

The method takes a `CreateModerationRequest` object as input and returns a JSON string representation of that object. The resulting JSON string will contain attributes for the "input" field and optionally the "model" field if it is not null.
![sequence diagram](./images/com_cloudurable_jai_model_moderation_CreateModerationRequestSerializer_serialize.png)
## CreateModerationResponse

The `CreateModerationResponse` class is a public class that implements the `Response` interface. It represents an object used to create moderation responses.
## CreateModerationResponseDeserializer

The `CreateModerationResponseDeserializer` class is a public class that is responsible for deserializing the response received from the create moderation API to a Java object. It is used to process and convert the JSON response into usable data within the application.
### public static CreateModerationResponse deserialize(String jsonBody) 
```java
public static CreateModerationResponse deserialize(String jsonBody) {
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = jsonParser.parse(jsonBody).getObjectNode();
    final CreateModerationResponse.Builder builder = CreateModerationResponse.builder();
    builder.id(objectNode.getString("id"));
    if (objectNode.containsKey("model")) {
        builder.model(objectNode.getString("model"));
    }
    if (objectNode.containsKey("results")) {
        builder.results(objectNode.getArrayNode("results"));
    }
    return builder.build();
}
```
The `deserialize` method is a static method defined in the class `com.cloudurable.jai.model.moderation.CreateModerationResponseDeserializer`. It takes a `jsonBody` parameter, which is a JSON string representing the serialized form of a `CreateModerationResponse` object. 

Here's a step-by-step description of what the `deserialize` method does:

1. It creates an instance of `JsonParser` using the `JsonParserBuilder` class.
2. It uses the `jsonParser` to parse the `jsonBody` string and retrieve the root JSON object as an `ObjectNode`.
3. It creates a new instance of `CreateModerationResponse.Builder`.
4. It sets the `id` field of the `CreateModerationResponse` object by extracting the value of the "id" key from the `objectNode` and calling the `objectNode.getString("id")` method.
5. It checks if the `objectNode` contains a key named "model" by calling the `objectNode.containsKey("model")` method.
   - If the key is present, it sets the `model` field of the `CreateModerationResponse` object by extracting the value associated with the "model" key and calling the `objectNode.getString("model")` method.
6. It checks if the `objectNode` contains a key named "results" by calling the `objectNode.containsKey("results")` method.
   - If the key is present, it sets the `results` field of the `CreateModerationResponse` object by extracting an array associated with the "results" key and calling the `objectNode.getArrayNode("results")` method.
7. It calls the `build` method on the `builder` object to construct a `CreateModerationResponse` object with the set fields.
8. It returns the created `CreateModerationResponse` object.

The `deserialize` method is responsible for deserializing the JSON string into a `CreateModerationResponse` object by extracting the relevant values from the JSON and using them to construct the object using the builder pattern.
![sequence diagram](./images/com_cloudurable_jai_model_moderation_CreateModerationResponseDeserializer_deserialize.png)
