

  private void addSaslProperties(Properties props) {
    String accessKey = "spectacular-hamster.SGWBSGQLRZXGWAU";
    String secret = "s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y";
    props.setProperty(AbstractKafkaAvroSerDeConfig.BASIC_AUTH_CREDENTIALS_SOURCE,
        "SASL_INHERIT");
    props.setProperty(AdminClientConfig.SECURITY_PROTOCOL_CONFIG, "SASL_SSL");
    props.setProperty(SaslConfigs.SASL_MECHANISM, "SCRAM-SHA-512");
    props.setProperty(
        SaslConfigs.SASL_JAAS_CONFIG,
        String.format(
            "org.apache.kafka.common.security.scram.ScramLoginModule "
                + " required username=\"%s\" password=\"%s\";",
            accessKey, secret));
  }

  public <T extends SpecificRecordBase & SpecificRecord> KafkaConsumer<String, T> createConsumer(
      String deserializer) {
    Properties props = new Properties();
    props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
        "meadow.prod.us-west-2.aws.proton.nordstrom.com:9093");
    props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
    props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, deserializer);
    props.put(ConsumerConfig.GROUP_ID_CONFIG, UUID.randomUUID().toString());
    props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "latest");
    props.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
    props.put(KafkaAvroDeserializerConfig.SPECIFIC_AVRO_READER_CONFIG, true);
    props.put(AbstractKafkaAvroSerDeConfig.SCHEMA_REGISTRY_URL_CONFIG,
        "https://schema-registry.prod.us-west-2.aws.proton.nordstrom.com");
    props.put(AbstractKafkaAvroSerDeConfig.AUTO_REGISTER_SCHEMAS, false);
    if (true) {
      addSaslProperties(props);
    }
    return new KafkaConsumer<String, T>(props);
  }

  @Test
  public void testConsuemr() {
    KafkaConsumer<String, ErtmTransaction> consumer = createConsumer(
        ErtmDeserializer.class.getName());
    consumer.subscribe(Arrays.asList("ertm_object_model_avro"));
    while (true) {
      ConsumerRecords<String, ErtmTransaction> records = consumer.poll(Duration.ofMillis(100));
      records.forEach(record -> {
            if (record.value().getSalesCollectHeader().getDataSourceCode().contains("POS")) {
              System.out.println(record.value());
            }
          }
      );

    }
  }