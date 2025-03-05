import org.apache.tika.metadata.Metadata;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.Arrays;
import java.util.stream.Collectors;

public class MetadataToJsonConverter {
    private static final ObjectMapper MAPPER = new ObjectMapper();

    public static String convertMetadataToJson(Metadata metadata) {
        var map = Arrays.stream(metadata.names())
                        .collect(Collectors.toMap(name -> name, metadata::get));
        try {
            return MAPPER.writeValueAsString(map);
        } catch (Exception e) {
            e.printStackTrace();
            return "{}";
        }
    }

    public static void main(String[] args) {
        var metadata = new Metadata();
        metadata.set("Author", "John Doe");
        metadata.set("Title", "Sample Document");
        System.out.println("Metadata in JSON: " + convertMetadataToJson(metadata));
    }
}
