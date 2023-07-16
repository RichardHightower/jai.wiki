# com.cloudurable.jai.model.file
![class diagram](./images/com_cloudurable_jai_model_file.png)
## UploadFileRequestSerializer

The `UploadFileRequestSerializer` is a public class that serves as an encoder for constructing a multipart form specifically designed for an image creation request.
### public static MultipartEntityBuilder buildForm(UploadFileRequest uploadFileRequest) 
```java
public static MultipartEntityBuilder buildForm(UploadFileRequest uploadFileRequest) {
    MultipartEntityBuilder form = MultipartEntityBuilder.create();
    form.addTextBody("purpose", uploadFileRequest.getPurpose());
    form.addBinaryBody("file", uploadFileRequest.getFileContents(), "application/binary", uploadFileRequest.getFileName());
    return form;
}
```
The `buildForm` method is defined in the `com.cloudurable.jai.model.file.UploadFileRequestSerializer` class and takes an object of type `UploadFileRequest` as a parameter.

Here is a step-by-step description of what the method is doing based on its body:

1. Create a new instance of `MultipartEntityBuilder` using the `create()` method. This class is provided by the Apache HttpClient library and is used for constructing multipart/form-data HTTP request entities.

2. Add a text body to the multipart form with the key "purpose" and the value obtained from `uploadFileRequest.getPurpose()`. This is done using the `addTextBody()` method.

3. Add a binary body to the multipart form with the key "file", the contents of the file obtained from `uploadFileRequest.getFileContents()`, the content type "application/binary", and the file name obtained from `uploadFileRequest.getFileName()`. This is done using the `addBinaryBody()` method.

4. Return the constructed `MultipartEntityBuilder` instance, which represents the completed multipart form.

In summary, the `buildForm` method takes an `UploadFileRequest` object and constructs a multipart form consisting of a text body with the purpose and a binary body with the file contents.
![sequence diagram](./images/com_cloudurable_jai_model_file_UploadFileRequestSerializer_buildForm.png)
## FileListResponse

The `FileListResponse` class is a public class that represents a response containing a list of files. It implements the `Response` interface.
## FileListResponseDeserializer

The `FileListResponseDeserializer` class provides methods to deserialize a JSON string into a `FileListResponse` object.
### public static FileListResponse deserialize(final String json) 
```java
public static FileListResponse deserialize(final String json) {
    final FileListResponse.Builder builder = FileListResponse.builder();
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode objectNode = jsonParser.parse(json).getObjectNode();
    builder.object(objectNode.getString("object"));
    final List<FileData> data = objectNode.getArrayNode("data").mapObjectNode(node -> FileData.builder().id(node.getString("id")).createdAt(Instant.ofEpochSecond(node.getInt("created_at"))).bytes(node.getInt("bytes")).object(node.getString("object")).purpose(node.getString("purpose")).build());
    builder.data(data);
    return builder.build();
}
```
The `deserialize` method in the `FileListResponseDeserializer` class is responsible for deserializing a JSON string into a `FileListResponse` object. Here's a step-by-step description of what this method does based on its body:

1. Declare a new instance of `FileListResponse.Builder` and assign it to the variable `builder`.
2. Create a new instance of `JsonParser` using the `JsonParserBuilder` and assign it to the variable `jsonParser`.
3. Parse the input `json` string using the `jsonParser.parse(json)` method and assign the resulting `ObjectNode` to the variable `objectNode`.
4. Set the `object` property of the `builder` to the value of the `object` property in the `objectNode` using `objectNode.getString("object")`.
5. Create a new `List<FileData>` variable `data`.
6. Retrieve the `data` property from the `objectNode` as an array using `objectNode.getArrayNode("data")`.
7. Map each element of the array to an `ObjectNode` and convert it to a `FileData` object using the `FileData.builder()` method.
8. Set the `id`, `createdAt`, `bytes`, `object`, and `purpose` properties of each `FileData` object using the corresponding properties from the `ObjectNode`.
9. Add each `FileData` object to the `data` list.
10. Set the `data` property of the `builder` to the value of the `data` list.
11. Return the `build()` method of the `builder` to create the final `FileListResponse` object.

This method essentially parses the input JSON string, extracts the necessary properties, and constructs a `FileListResponse` object with the deserialized data.
![sequence diagram](./images/com_cloudurable_jai_model_file_FileListResponseDeserializer_deserialize.png)
## FileDeleteResponse

The `FileDeleteResponse` class represents a response when a file is deleted. It contains the unique identifier (`id`) of the deleted file and a boolean value (`deleted`) indicating whether the file was successfully deleted.
## FileData

The `FileData` class represents file data.
## FileDeleteResponseDeserializer

The `FileDeleteResponseDeserializer` class is a utility class that provides a method for deserializing JSON into a `FileDeleteResponse` object. It is used to handle the deserialization of the response received when deleting a file.
### public static FileDeleteResponse deserialize(final String json) 
```java
public static FileDeleteResponse deserialize(final String json) {
    final FileDeleteResponse.Builder builder = FileDeleteResponse.builder();
    final JsonParser jsonParser = JsonParserBuilder.builder().build();
    final ObjectNode node = jsonParser.parse(json).getObjectNode();
    builder.id(node.getString("id")).deleted(node.getBoolean("deleted")).object(node.getString("object"));
    return builder.build();
}
```
The `deserialize` method, defined in the `com.cloudurable.jai.model.file.FileDeleteResponseDeserializer` class, is responsible for deserializing a JSON string into a `FileDeleteResponse` object. 

Here is a step-by-step description of what the method does:

1. The method takes a JSON string as input and returns a `FileDeleteResponse` object.
2. It starts by creating a new `FileDeleteResponse.Builder` object.
3. Next, it creates a new `JsonParser` object using the `JsonParserBuilder` and its `build` method.
4. The JSON string is then parsed into an `ObjectNode` using the `parse` method of the `jsonParser` object.
5. The values from the `node` object are then retrieved and set in the `builder` object using the following methods:
   - `id(node.getString("id"))`: Sets the value of the "id" field in the `builder` object to the corresponding value from the JSON.
   - `deleted(node.getBoolean("deleted"))`: Sets the value of the "deleted" field in the `builder` object to the corresponding value from the JSON.
   - `object(node.getString("object"))`: Sets the value of the "object" field in the `builder` object to the corresponding value from the JSON.
6. Finally, the `builder` object is used to build a `FileDeleteResponse` object using the `build` method, which will have all the values set in the previous steps.
7. The `FileDeleteResponse` object is then returned as the result of the `deserialize` method.

This method essentially takes a JSON string, extracts specific fields from it, and uses those fields to construct a `FileDeleteResponse` object.
![sequence diagram](./images/com_cloudurable_jai_model_file_FileDeleteResponseDeserializer_deserialize.png)
## UploadFileRequest

The `UploadFileRequest` class is a public class that represents a request to upload a file. It implements the `Request` interface.
## FileDataDeserializer

The `FileDataDeserializer` class is a utility class that is used to deserialize JSON into a `FileData` object. It provides a method for this purpose. This class is designed to assist in the parsing and conversion of JSON data into a format that can be easily consumed and processed by other parts of the software system.
