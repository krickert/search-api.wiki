Yes – you can externalize all AWS Glue Schema Registry–specific settings in your YAML configuration instead of hardcoding them via annotations. When Micronaut builds your Kafka producer (or consumer) properties, it merges the values from your application.yml with the default configuration. For example, you might have an application.yml that looks like this:

```yaml
kafka:
  enabled: true
  key:
    serializer: org.apache.kafka.common.serialization.UUIDSerializer
    deserializer: org.apache.kafka.common.serialization.UUIDDeserializer
  value:
    # Use the AWS Glue Schema Registry Protobuf serializer/deserializer classes
    serializer: software.amazon.glue.schema.registry.serdes.protobuf.GlueSchemaRegistryKafkaSerializer
    deserializer: software.amazon.glue.schema.registry.serdes.protobuf.GlueSchemaRegistryKafkaDeserializer
    # Additional AWS Glue properties to be passed to the serializer/deserializer
    properties:
      aws.region: us-east-1
      aws.registry.name: my-glue-registry
      aws.schema.name: com.krickert.search.model.document.IndexDocument
      aws.data.format: PROTOBUF
      aws.protobuf.message.type: POJO
```

In this configuration:

- The **key** configuration remains unchanged (using UUID serializer/deserializer).
- The **value** configuration now points to the AWS Glue Schema Registry SerDe classes.
- Under the `properties` sub-node (or you could use a flattened format if you prefer), you specify your AWS-specific settings:
  - `aws.region` tells the SerDe which AWS region to use.
  - `aws.registry.name` is the name of your Glue schema registry.
  - `aws.schema.name` identifies the specific Protobuf schema (typically the fully qualified message name) that should be used.
  - `aws.data.format` is set to `PROTOBUF` so the library knows what format to expect.
  - `aws.protobuf.message.type` can be set to either `POJO` (if you want to work with generated Protobuf classes) or `DYNAMIC_MESSAGE` (if you prefer dynamic message handling).

When you inject a Kafka client (for example, via `@KafkaClient` on your producer interface), Micronaut will automatically load these properties from your YAML configuration and pass them to the underlying Kafka producer configuration. This approach keeps your code clean and lets you adjust AWS Glue settings without recompiling your code.

For more details on the required properties and their names, refer to the AWS Glue Schema Registry documentation (for example, see citeturn0search2 and citeturn0search3).


