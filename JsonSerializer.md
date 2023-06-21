# JsonSerializer

If you need to serialize Java objects to JSON, the `JsonSerializer` class is a handy utility class to use. It offers various methods for beginning and concluding JSON objects, lists, and elements. Additionally, it provides methods for appending attributes and elements to the JSON string.

The class uses a stack to track the nesting level of objects and lists. This allows it to add commas between elements in a list correctly, and to add commas between attributes in an object.

The class also provides a `toString()` method that returns the JSON string representation of the object.

Here is an example of how the `JsonSerializer` class can be used:

**Using JsonSerializer**

```java
JsonSerializer serializer = new JsonSerializer();

serializer.startObject();
serializer.addAttribute("name", "John Doe");
serializer.addAttribute("age", 30);
serializer.startList("addresses");
serializer.addElement("123 Main Street");
serializer.addElement("456 Elm Street");
serializer.endList();
serializer.endObject();

String jsonString = serializer.toString();

```

The `jsonString` variable will now contain the following JSON string:

**JSON that it outputs**

```json
{
  "name": "John Doe",
  "age": 30,
  "addresses": [
    "123 Main Street",
    "456 Elm Street"
  ]
}

```

The `JsonSerializer` class is a simple and easy-to-use utility class for serializing Java objects to JSON. It can be used to serialize any Java object, regardless of its type.

### Details about the JsonSerializer

The **`JsonSerializer`** class is a utility class that provides methods to serialize objects into JSON format. It allows you to build JSON strings by sequentially adding elements, attributes, and nested objects or lists.

A detailed description of what the class does:

1. The class has a **`Stack<Integer>`** called **`stack`** and a **`StringBuilder`** called **`builder`** as instance variables.
2. The constructor initializes the **`builder`** as a new **`StringBuilder`**.
3. The class provides methods to start and end the serialization of objects and lists. The **`startObject()`** method starts the serialization of an object by pushing a **`0`** onto the **`stack`** and appending a **`'{'`** character to the **`builder`**. The **`endObject()`** method pops the top element from the **`stack`** and appends a **`'}'`** character to the **`builder`**.
4. Similarly, the **`startList()`** and **`endList()`** methods perform similar operations for lists.
5. There are methods to start the serialization of nested object attributes and nested list attributes. These methods take a **`name`** parameter representing the attribute name. The methods append the attribute name, **`':'`**, and either **`'{'`** or **`'['`** characters to the **`builder`**, push **`0`** onto the **`stack`**, and update the serialization state.
6. The class also provides methods to start the serialization of nested list elements and nested object elements. These methods are similar to the attribute methods but don't require a name parameter.
7. There are methods to add number and string elements to the serialization. The **`addElement(Number number)`** method appends the number value to the **`builder`**, while the **`addElement(String value)`** method appends the string value, enclosed in double quotes, to the **`builder`**. If the string value is **`null`**, it appends the string **`"null"`** without quotes.
8. The class provides methods to add number and string attributes to the serialization. The **`addAttribute(String name, Number number)`** method appends the attribute name, **`':'`**, and the number value to the **`builder`**. The **`addAttribute(Number key, Number number)`** method is similar but takes a numeric key instead of a name. The **`addAttribute(String name, String value)`** method appends the attribute name, **`':'`**, and the string value (enclosed in double quotes) to the **`builder`**. If the string value is **`null`**, it appends the string **`"null"`** without quotes.
9. The private method **`trackAndAddCommaIfNeeded()`** is used internally to track the serialization state and add a comma before adding a new element or attribute. It pops the top element from the **`stack`**, checks if the count is greater than zero, and if so, appends a **`','`** character to the **`builder`**. Then it increments the count, pushes it back to the **`stack`**, and updates the serialization state.
10. The private method **`addAttributeName(String name)`** is used internally to append an attribute name, enclosed in double quotes, to the **`builder`**.
11. The **`toString()`** method overrides the **`toString()`** method of the **`Object`** class and returns the serialized JSON string.

In summary, the **`JsonSerializer`** class provides a convenient way to build JSON strings by sequentially adding elements, attributes, and nested objects or lists. It maintains the serialization state using a stack and a **`StringBuilder`** for efficient string concatenation.