# Kafka stream


+ conflent
+ Amazon MSK
+ aiven

> akhq

> docker run -d -p 9092:9092 --name broker apache/kafka:latest
> docker exec --workdir /opt/kafka/bin/ -it broker sh

> ./kafka-topics.sh --bootstrap-server localhost:9092 --create --topic test-topic

> ./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic --from-beginning

> ./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic --from-beginning



> docker run -d \
    -p 8080:8080 \
    -v config.yml:/app/application.yml \
    tchiotludo/akhq
