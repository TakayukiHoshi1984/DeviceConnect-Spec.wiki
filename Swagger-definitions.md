# Swagger 定義

Device Connect API の仕様は Swagger 2.0 を独自拡張した形式で定義されます。
以下の節で、独自拡張した部分について説明します。

## 必須事項
### operationId の記述
[Operation Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/2.0.md#operationObject) の operationId は Swagger 2.0 上では任意のパラメータですが、Device Connect API を定義する際は必ず指定してください。
DeviceConnectCodegen 等が各APIを明確に識別するために使用します。