Below is an example utility class that defines a method to convert any collection of supported types into a Protocol Buffers [[Value](https://developers.google.com/protocol-buffers/docs/reference/java/com/google/protobuf/Value)](https://developers.google.com/protocol-buffers/docs/reference/java/com/google/protobuf/Value) whose underlying kind is a ListValue. The helper supports converting elements of type:

- **null** → `null_value`
- **Number** → `number_value` (as a double)
- **Boolean** → `bool_value`
- **String** → `string_value`
- **Collection** → recursively converted to a ListValue
- **Map** → converted to a Struct (with keys as strings)
- **Value** → passed through unchanged  
- Other types are converted to a string via `toString()`

You can adjust the supported types as needed.

---

```java
import com.google.protobuf.ListValue;
import com.google.protobuf.NullValue;
import com.google.protobuf.Struct;
import com.google.protobuf.Value;

import java.util.Collection;
import java.util.Map;

public class ProtobufUtil {

    /**
     * Converts a Collection of supported objects into a protobuf Value that wraps a ListValue.
     *
     * Supported element types:
     * - null (converted to null_value)
     * - Number (converted to number_value)
     * - Boolean (converted to bool_value)
     * - String (converted to string_value)
     * - Collection (recursively converted to ListValue)
     * - Map (converted to a Struct)
     * - Value (passed through)
     * - Otherwise, falls back to using toString()
     *
     * @param collection a Collection of objects
     * @return a Value whose kind is a ListValue containing the converted elements
     */
    public static Value collectionToListValue(Collection<?> collection) {
        ListValue.Builder listBuilder = ListValue.newBuilder();
        for (Object item : collection) {
            listBuilder.addValues(convertToValue(item));
        }
        return Value.newBuilder().setListValue(listBuilder).build();
    }

    /**
     * Converts an object into a protobuf Value.
     *
     * @param o the object to convert
     * @return a Value representing the object
     */
    public static Value convertToValue(Object o) {
        if (o == null) {
            return Value.newBuilder().setNullValue(NullValue.NULL_VALUE).build();
        } else if (o instanceof Number) {
            return Value.newBuilder().setNumberValue(((Number) o).doubleValue()).build();
        } else if (o instanceof Boolean) {
            return Value.newBuilder().setBoolValue((Boolean) o).build();
        } else if (o instanceof String) {
            return Value.newBuilder().setStringValue((String) o).build();
        } else if (o instanceof Collection) {
            return collectionToListValue((Collection<?>) o);
        } else if (o instanceof Map) {
            return mapToStruct((Map<?, ?>) o);
        } else if (o instanceof Value) {
            return (Value) o;
        } else {
            // Fallback: convert to string.
            return Value.newBuilder().setStringValue(o.toString()).build();
        }
    }

    /**
     * Converts a Map into a protobuf Value that wraps a Struct.
     * All keys are converted to strings.
     *
     * @param map the Map to convert
     * @return a Value representing the Struct built from the map
     */
    public static Value mapToStruct(Map<?, ?> map) {
        Struct.Builder structBuilder = Struct.newBuilder();
        for (Map.Entry<?, ?> entry : map.entrySet()) {
            String key = String.valueOf(entry.getKey());
            structBuilder.putFields(key, convertToValue(entry.getValue()));
        }
        return Value.newBuilder().setStructValue(structBuilder).build();
    }
}
```

---

### Explanation

- **`collectionToListValue(Collection<?>)`:**  
  Iterates over each element in the input collection, converts it to a `Value` using `convertToValue(Object)`, and adds it to a `ListValue`. Finally, wraps the list inside a `Value` message.

- **`convertToValue(Object)`:**  
  Checks the type of the given object and returns the corresponding `Value`. It handles recursion for nested collections and maps.

- **`mapToStruct(Map<?, ?>)`:**  
  Converts a map to a `Struct` by iterating through each entry, converting each value to a `Value`, and using the string representation of each key.

You can now call `ProtobufUtil.collectionToListValue(yourCollection)` to obtain a protobuf `Value` that holds a `ListValue` corresponding to the elements of your collection.