# com.cloudurable.jai.model.finetune
![class diagram](./images/com_cloudurable_jai_model_finetune.png)
## ListFineTuneEventResponse

The `ListFineTuneEventResponse` class represents a response containing a list of fine tune events. It implements the `Response` interface.
## DeleteFineTuneResponse

The `DeleteFineTuneResponse` class represents a file delete response. It implements the `Response` interface. It contains the following properties:
- `id` (type: String): represents the ID of the file that was deleted
- `object` (type: String): represents the type of object being deleted (in this case, "file")
- `deleted` (type: boolean): indicates whether the file was successfully deleted (true if deleted, false otherwise)
## ListFineTuneResponse

The `ListFineTuneResponse` class represents a response containing a list of files. It implements the `Response` interface.
## DeleteFineTuneResponseDeserializer

The `DeleteFineTuneResponseDeserializer` class is a utility class that provides a method for deserializing JSON into a `DeleteFineTuneResponse` object.
### public static DeleteFineTuneResponse deserialize(final String json) 
```java
public static DeleteFineTuneResponse deserialize(final String json) {
    final DeleteFineTuneResponse.Builder builder = DeleteFineTuneResponse.builder();
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode node = jsonParser.parse(json).getObjectNode();
    builder.id(node.getString("id")).deleted(node.getBoolean("deleted")).object(node.getString("object"));
    return builder.build();
}
```
The `deserialize` method in the class `com.cloudurable.jai.model.finetune.DeleteFineTuneResponseDeserializer` is used to deserialize a JSON string into an instance of the `DeleteFineTuneResponse` class. 

Here is a step-by-step description of what the `deserialize` method does:

1. It takes a JSON string as input and returns an instance of `DeleteFineTuneResponse`.
2. It creates a new `DeleteFineTuneResponse.Builder` object to build the deserialized response.
3. It creates a new `JsonParser` object using the `JsonParserBuilder` class.
4. It parses the JSON string using the `parse` method of the `jsonParser` object and obtains the root JSON object node.
5. It extracts the values for the "id", "deleted", and "object" properties from the JSON object node.
6. It sets the extracted values to the corresponding properties of the `builder` object using the `id`, `deleted`, and `object` methods.
7. Finally, it builds the `DeleteFineTuneResponse` object by calling the `build` method of the `builder` object and returns it.

Overall, the `deserialize` method utilizes a JSON parser to extract specific values from a JSON string and sets them into a `DeleteFineTuneResponse` object using a builder pattern. This allows for efficient deserialization of the JSON string into a structured object representation.
![sequence diagram](./images/com_cloudurable_jai_model_finetune_DeleteFineTuneResponseDeserializer_deserialize.png)
## ListFineTuneEventResponseDeserializer

The `ListFineTuneEventResponseDeserializer` class provides methods to deserialize a JSON string into a `ListFineTuneEvent` object.
### public static ListFineTuneEventResponse deserialize(final String json) 
```java
public static ListFineTuneEventResponse deserialize(final String json) {
    final ListFineTuneEventResponse.Builder builder = ListFineTuneEventResponse.builder();
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = jsonParser.parse(json).getObjectNode();
    builder.object(objectNode.getString("object"));
    builder.data(getEventData(objectNode.getArrayNode("data")));
    return builder.build();
}
```
## Class: com.cloudurable.jai.model.finetune.ListFineTuneEventResponseDeserializer

### Method: deserialize(final String json)

This method is used to deserialize a JSON string into a ListFineTuneEventResponse object.

#### Step 1:
Create a `ListFineTuneEventResponse.Builder` object called `builder` using the `builder()` method of `ListFineTuneEventResponse.Builder` class.

#### Step 2:
Create a new `JsonParser` object called `jsonParser` using the `JsonParserBuilder.builder().build()` method.

#### Step 3:
Parse the input JSON string using the `parse(json)` method of `JsonParser` class and get the resulting `ObjectNode` called `objectNode`.

#### Step 4:
Set the value of the `object` property in the `builder` object to the value of `"object"` property in `objectNode` using the `getString("object")` method.

#### Step 5:
Get the `data` property from `objectNode` as an array using the `getArrayNode("data")` method.

#### Step 6:
Call the `getEventData()` method with the `data` array as input and set the returned value as the `data` property in the `builder` object using the `data()` method of `ListFineTuneEventResponse.Builder` class.

#### Step 7:
Build and return the final `ListFineTuneEventResponse` object using the `build()` method of `ListFineTuneEventResponse.Builder` class.
![sequence diagram](./images/com_cloudurable_jai_model_finetune_ListFineTuneEventResponseDeserializer_deserialize.png)
## CreateFineTuneRequestSerializer

The `CreateFineTuneRequestSerializer` class provides methods to serialize a `CreateFineTuneRequest` object to JSON.
### public static String serialize(CreateFineTuneRequest request) 
```java
public static String serialize(CreateFineTuneRequest request) {
    final JsonSerializer jsonSerializer = new JsonSerializer();
    jsonSerializer.startObject();
    jsonSerializer.addAttribute("training-file", request.getTrainingFile());
    jsonSerializer.addAttributeIf("validation_file", request.getValidationFile());
    jsonSerializer.addAttributeIf("model", request.getModel());
    if (request.getNEpochs() != 4) {
        jsonSerializer.addAttributeIf("n_epochs", request.getNEpochs());
    }
    if (request.getBatchSize() != -1) {
        jsonSerializer.addAttribute("batch_size", request.getBatchSize());
    }
    if (request.getLearningRateMultiplier() != -1) {
        jsonSerializer.addAttribute("learning_rate_multiplier", request.getLearningRateMultiplier());
    }
    if (request.getPromptLossWeight() != 0.01) {
        jsonSerializer.addAttribute("prompt_loss_weight", request.getPromptLossWeight());
    }
    if (!request.isComputeClassificationMetrics()) {
        jsonSerializer.addAttribute("compute_classification_metrics", request.isComputeClassificationMetrics());
    }
    if (request.getClassificationNClasses() != -1) {
        jsonSerializer.addAttribute("classification_n_classes", request.getClassificationNClasses());
    }
    jsonSerializer.addAttributeIf("classification_positive_class", request.getClassificationPositiveClass());
    if (request.getClassificationBetas() != null) {
        jsonSerializer.startNestedArrayAttribute("classification_betas");
        for (float f : request.getClassificationBetas()) {
            jsonSerializer.addElement(f);
        }
        jsonSerializer.endArray();
    }
    jsonSerializer.addAttributeIf("suffix", request.getSuffix());
    jsonSerializer.endObject();
    return jsonSerializer.toString();
}
```
The `serialize` method in the class `com.cloudurable.jai.model.finetune.CreateFineTuneRequestSerializer` is used to convert a `CreateFineTuneRequest` object into a serialized JSON string.

1. Create a new `JsonSerializer` object.
2. Start the JSON object.
3. Add the attribute `"training-file"` with the value of `request.getTrainingFile()`.
4. Add the attribute `"validation_file"` only if `request.getValidationFile()` is not null.
5. Add the attribute `"model"` only if `request.getModel()` is not null.
6. Add the attribute `"n_epochs"` only if `request.getNEpochs()` is not equal to 4.
7. Add the attribute `"batch_size"` with the value of `request.getBatchSize()` only if it is not equal to -1.
8. Add the attribute `"learning_rate_multiplier"` with the value of `request.getLearningRateMultiplier()` only if it is not equal to -1.
9. Add the attribute `"prompt_loss_weight"` with the value of `request.getPromptLossWeight()` only if it is not equal to 0.01.
10. Add the attribute `"compute_classification_metrics"` with the value of `request.isComputeClassificationMetrics()` only if it is false.
11. Add the attribute `"classification_n_classes"` with the value of `request.getClassificationNClasses()` only if it is not equal to -1.
12. Add the attribute `"classification_positive_class"` only if `request.getClassificationPositiveClass()` is not null.
13. Add the attribute `"classification_betas"` as a nested array attribute only if `request.getClassificationBetas()` is not null. 
14. Iterate over each float value in `request.getClassificationBetas()` and add it to the array.
15. End the array.
16. Add the attribute `"suffix"` only if `request.getSuffix()` is not null.
17. End the JSON object.
18. Return the serialized JSON string representation of the `JsonSerializer` object using `toString()` method.
![sequence diagram](./images/com_cloudurable_jai_model_finetune_CreateFineTuneRequestSerializer_serialize.png)
## FineTuneEvent

The `FineTuneEvent` class is a public class that represents a fine-tuning event. It encapsulates various properties and behaviors related to fine-tuning in a software engineering context. This class provides a convenient way to manage and manipulate fine-tune events within a software application.
## FineTuneDataDeserializer

The `FineTuneDataDeserializer` class is a utility class that provides a method for deserializing JSON into a `FileData` object.
## CreateFineTuneRequest

The `CreateFineTuneRequest` class is a public class that implements the `Request` interface. It represents a request object for fine-tuning a model.
## FineTuneData

The `FineTuneData` class represents fine-tuned data for a specific application or model. It is used to enhance and improve the performance of the application or model by fine-tuning the existing data.
## ListFineTuneResponseDeserializer

The `ListFineTuneResponseDeserializer` class is responsible for deserializing a JSON string into a `ListFineTuneResponse` object. It provides various methods for this purpose.
### public static ListFineTuneResponse deserialize(final String json) 
```java
public static ListFineTuneResponse deserialize(final String json) {
    final ListFineTuneResponse.Builder builder = ListFineTuneResponse.builder();
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = jsonParser.parse(json).getObjectNode();
    builder.object(objectNode.getString("object"));
    final List<FineTuneData> data = objectNode.getArrayNode("data").mapObjectNode(FineTuneDataDeserializer::getFineTuneData);
    builder.data(data);
    return builder.build();
}
```
The `deserialize` method defined in the `ListFineTuneResponseDeserializer` class is used to deserialize a JSON string into a `ListFineTuneResponse` object.

Here are the steps of the `deserialize` method:

1. Create a new instance of `ListFineTuneResponse.Builder` called `builder`.
2. Create a new instance of `JsonParser` using the `JsonParserBuilder` builder class.
3. Parse the input `json` string using the `parse` method of the `jsonParser` object. This returns an `ObjectNode` which represents the JSON object.
4. Set the `object` field of the `builder` to the value of the "object" field in the `objectNode` using the `getString` method.
5. Retrieve the "data" field from the `objectNode` using the `getArrayNode` method and convert it to a list of `FineTuneData` objects using the `mapObjectNode` method with the `FineTuneDataDeserializer::getFineTuneData` method reference as a parameter.
6. Set the `data` field of the `builder` to the list of `FineTuneData` objects.
7. Call the `build` method on the `builder` to create a new instance of `ListFineTuneResponse`.
8. Return the newly created `ListFineTuneResponse` object.

This method takes a JSON string as input, extracts the necessary fields from the JSON object, and constructs a `ListFineTuneResponse` object with the extracted data.
![sequence diagram](./images/com_cloudurable_jai_model_finetune_ListFineTuneResponseDeserializer_deserialize.png)
