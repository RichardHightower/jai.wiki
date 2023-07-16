# com.cloudurable.jai.util
![class diagram](./images/com_cloudurable_jai_util.png)
## RequestResponseUtils

The `RequestResponseUtils` class is a utility class designed to handle requests and responses in the OpenAIClient. It provides necessary functions and methods to streamline the process of interacting with the client's API.
## JsonSerializer

The `JsonSerializer` class is a utility class that provides methods to serialize Java objects into JSON format. It allows you to build JSON strings by sequentially adding elements, attributes, and nested objects or lists. This class maintains the serialization state using a stack and a StringBuilder for efficient string concatenation.
### public void startNestedObjectAttribute(String name) 
```java
public void startNestedObjectAttribute(String name) {
    trackAndAddCommaIfNeeded();
    addAttributeName(name);
    builder.append(':');
    stack.push(0);
    builder.append('{');
}
```
## Method: startNestedObjectAttribute

### Description:
This method is defined in the `com.cloudurable.jai.util.JsonSerializer` class and it is used to start a nested object attribute in JSON format. It appends the necessary characters and updates the internal state of the JSON serializer.

### Signature:
`public void startNestedObjectAttribute(String name)`

### Parameters:
- `name`: The name of the nested object attribute.

### Steps:
1. **Track and add comma if needed:** 
   - Calls the `trackAndAddCommaIfNeeded()` method to track the current state and append a comma character if needed.

2. **Add attribute name:**
   - Calls the `addAttributeName(String name)` method to append the attribute name to the JSON string.

3. **Append a colon character:**
   - Appends the colon character (:) to the JSON string.

4. **Update stack:**
   - Pushes a 0 value to the `stack` data structure to represent the starting state of the nested object.

5. **Append opening curly brace:**
   - Appends the opening curly brace ({) to the JSON string to start the nested object.

### Example Usage:
```java
JsonSerializer serializer = new JsonSerializer();
serializer.startNestedObjectAttribute("nestedObject");
```
![sequence diagram](./images/com_cloudurable_jai_util_JsonSerializer_startNestedObjectAttribute.png)
### public void startNestedArrayAttribute(String name) 
```java
public void startNestedArrayAttribute(String name) {
    trackAndAddCommaIfNeeded();
    addAttributeName(name);
    builder.append(':');
    stack.push(0);
    builder.append('[');
}
```
## Method: startNestedArrayAttribute

The `startNestedArrayAttribute` method is defined in the class `com.cloudurable.jai.util.JsonSerializer`. This method is used to start a nested array attribute in a JSON object.

### Signature

```java
public void startNestedArrayAttribute(String name)
```

### Body

The method implementation is as follows:

```java
public void startNestedArrayAttribute(String name) {
    trackAndAddCommaIfNeeded();
    addAttributeName(name);
    builder.append(':');
    stack.push(0);
    builder.append('[');
}
```

#### Step 1: Track and Add Comma if Needed
This step ensures that a comma is added before the nested array attribute, if needed. It calls the `trackAndAddCommaIfNeeded` method to handle this logic.

#### Step 2: Add Attribute Name
This step adds the specified attribute name to the JSON object. It calls the `addAttributeName` method, passing the `name` parameter.

#### Step 3: Append Colon
This step appends a colon (`:`) to the JSON object. It is used to separate the attribute name and the attribute value.

#### Step 4: Push 0 to the Stack
This step pushes the value `0` to the stack. This is used to keep track of the depth of nested arrays in the JSON object.

#### Step 5: Append Left Square Bracket
This step appends a left square bracket (`[`) to the JSON object. This marks the start of the nested array.

### Example

Suppose we have the following statement:

```java
startNestedArrayAttribute("items");
```

The method would perform the following steps:

1. If needed, add a comma before the nested array attribute.
2. Add the attribute name `"items"` to the JSON object.
3. Append a colon (`:`) to the JSON object.
4. Push the value `0` to the stack.
5. Append a left square bracket (`[`) to the JSON object.

As a result, the JSON object would have the following structure:

```
{
  "items": [
```

(Note: This is just a partial JSON object representation to demonstrate the method's functionality. The complete JSON object structure would depend on the further usage of the `JsonSerializer` class.)
![sequence diagram](./images/com_cloudurable_jai_util_JsonSerializer_startNestedArrayAttribute.png)
### public void addElement(String value) 
```java
public void addElement(String value) {
    trackAndAddCommaIfNeeded();
    if (value == null) {
        builder.append("null");
    } else {
        StringBuilder strBuilder = encodeString(value);
        builder.append('"').append(strBuilder).append('"');
    }
}
```
The `addElement` method in the class `com.cloudurable.jai.util.JsonSerializer` is used to add an element to a JSON string. Here is a step-by-step description of what the method does:

1. Check if a comma needs to be added before adding the element:
   - Call the `trackAndAddCommaIfNeeded` method to add a comma if it is needed.

2. Determine the type of the value being added:
   - Check if the `value` parameter is `null`.

3. Encode and add the value to the JSON string:
   - If the value is `null`, add the string "null" to the `builder` object.
   - If the value is not `null`, create a new `StringBuilder` object called `strBuilder`.
   - Call the `encodeString` method with the `value` parameter to encode the string.
   - Append double quotes, the `strBuilder` value, and another double quote to the `builder` object, effectively adding the encoded value to the JSON string.

Note: The `builder` object referred to in the code is not explicitly mentioned in the provided code snippet. It is assumed that `builder` is a member variable or a variable within the scope of the class or code block.
![sequence diagram](./images/com_cloudurable_jai_util_JsonSerializer_addElement.png)
### //TODO FIX
//    /**
//     * Adds a JSON attribute to the current object.
//     *
//     * @param key   The key of the attribute.
//     * @param value The value of the attribute.
//     */
//    public void addAttribute(Number key, Number value) 
```java
//TODO FIX
//    /**
//     * Adds a JSON attribute to the current object.
//     *
//     * @param key   The key of the attribute.
//     * @param value The value of the attribute.
//     */
//    public void addAttribute(Number key, Number value) {
//        trackAndAddCommaIfNeeded();
//        builder.append(key).append(':').append(value);
//    }
/**
 * Adds a JSON attribute to the current object.
 *
 * @param name  The name of the attribute.
 * @param value The value of the attribute.
 */
/**
 * Adds a JSON attribute to the current object.
 *
 * @param name  The name of the attribute.
 * @param value The value of the attribute.
 */
public void addAttribute(String name, String value) {
    trackAndAddCommaIfNeeded();
    addAttributeName(name);
    if (value == null) {
        builder.append(':').append("null");
    } else {
        StringBuilder strBuilder = encodeString(value);
        builder.append(":\"").append(strBuilder).append('"');
    }
}
```### private static StringBuilder encodeString(String value) 
```java
private static StringBuilder encodeString(String value) {
    StringBuilder strBuilder = new StringBuilder(value.length());
    char[] charArray = value.toCharArray();
    for (int i = 0; i < charArray.length; i++) {
        char ch = charArray[i];
        switch(ch) {
            case '"':
                strBuilder.append("\\\"");
                break;
            case '\n':
                strBuilder.append("\\\\n");
                break;
            case '\r':
                strBuilder.append("\\\\r");
                break;
            case '\t':
                strBuilder.append("\\\t");
                break;
            default:
                strBuilder.append(ch);
        }
    }
    return strBuilder;
}
```### public void addAttributeIf(String name, String value) 
```java
public void addAttributeIf(String name, String value) {
    if (value != null && !value.isBlank()) {
        trackAndAddCommaIfNeeded();
        addAttributeName(name);
        builder.append(":\"").append(value).append('"');
    }
}
```### public void addAttributeIf(String name, Number value) 
```java
public void addAttributeIf(String name, Number value) {
    if (value != null) {
        trackAndAddCommaIfNeeded();
        addAttributeName(name);
        builder.append(":\"").append(value).append('"');
    }
}
```### private void trackAndAddCommaIfNeeded() 
```java
private void trackAndAddCommaIfNeeded() {
    int count = stack.pop();
    if (count > 0) {
        builder.append(',');
    }
    count++;
    stack.push(count);
}
```
## Method: trackAndAddCommaIfNeeded

This method is defined in the `JsonSerializer` class of the `com.cloudurable.jai.util` package. The purpose of this method is to track the number of elements processed and append a comma to the `builder` if needed.

### Steps:
1. Retrieve the value from the top of the `stack` and store it in the variable `count`.
2. Check if the `count` is greater than 0.
   - If true, proceed to next step. Otherwise, skip to step 6.
3. Append a comma to the `builder`.
4. Increment the `count` by 1.
5. Push the updated `count` back on to the `stack`.
6. Method execution completes.
![sequence diagram](./images/com_cloudurable_jai_util_JsonSerializer_trackAndAddCommaIfNeeded.png)
## MultipartEntityBuilder

The `MultipartEntityBuilder` class is responsible for building a multipart entity for HTTP requests that require multipart/form-data content type. It allows adding text and binary parts to the entity and generates the byte array representation of the entity.
### public byte[] build() 
```java
public byte[] build() {
    try {
        ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
        for (Part part : parts) {
            outputStream.write(getBoundaryLine().getBytes(StandardCharsets.UTF_8));
            outputStream.write(LINE_BREAK.getBytes(StandardCharsets.UTF_8));
            outputStream.write(part.buildHeader().getBytes(StandardCharsets.UTF_8));
            outputStream.write(LINE_BREAK.getBytes(StandardCharsets.UTF_8));
            outputStream.write(LINE_BREAK.getBytes(StandardCharsets.UTF_8));
            outputStream.write(part.buildBody());
            outputStream.write(LINE_BREAK.getBytes(StandardCharsets.UTF_8));
        }
        outputStream.write(getFinalBoundaryLine().getBytes(StandardCharsets.UTF_8));
        outputStream.write(LINE_BREAK.getBytes(StandardCharsets.UTF_8));
        return outputStream.toByteArray();
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
}
```
The `build` method in the `MultipartEntityBuilder` class is responsible for constructing a byte array representation of the multipart entity. Here is a step-by-step description of what this method is doing based on its body:

1. Create a new `ByteArrayOutputStream` named `outputStream` to hold the byte array of the multipart entity.

2. Iterate over each `Part` object in the `parts` list.

3. Write the boundary line to the `outputStream` using the `getBoundaryLine` method. The boundary line is converted to bytes using the UTF-8 character set.

4. Write the line break to the `outputStream` using the `LINE_BREAK` constant. The line break is also converted to bytes using the UTF-8 character set.

5. Write the header of the current `Part` to the `outputStream` using the `buildHeader` method. The header is also converted to bytes using the UTF-8 character set.

6. Write another line break to the `outputStream`.

7. Write one more line break to the `outputStream`.

8. Write the body of the current `Part` to the `outputStream` by calling the `buildBody` method. The body is already in byte array form.

9. Write a line break to the `outputStream`.

10. Repeat steps 3-9 for each `Part` in the `parts` list.

11. Write the final boundary line to the `outputStream` using the `getFinalBoundaryLine` method. The final boundary line is also converted to bytes using the UTF-8 character set.

12. Write a line break to the `outputStream`.

13. Convert the contents of the `outputStream` to a byte array by calling the `toByteArray` method.

14. Return the resulting byte array.

15. If an `IOException` is caught during any of the writing operations, a `RuntimeException` is thrown with the caught exception as the cause.
![sequence diagram](./images/com_cloudurable_jai_util_MultipartEntityBuilder_build.png)
