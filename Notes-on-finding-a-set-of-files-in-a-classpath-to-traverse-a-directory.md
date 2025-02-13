import com.google.protobuf.ByteString;
import java.io.IOException;
import java.net.URISyntaxException;
import java.util.Collection;

public class ResourceProcessor {
    public static void main(String[] args) throws IOException, URISyntaxException {
        // Find resources in the "testdata" directory with .txt or .json extensions.
        Collection<ResourceReference> resources =
            ResourceFinder.findResources("testdata", List.of(".txt", ".json"));

        // Process each resource one at a time.
        for (ResourceReference ref : resources) {
            // This opens a fresh InputStream for the resource (even if it’s inside a jar)
            try (var is = ref.openInputStream()) {
                ByteString bs = ByteString.readFrom(is);
                System.out.println("Read " + bs.size() + " bytes from " + ref.getFilename());
                // Process the ByteString with your protocol buffers logic...
            }
        }
    }
}
