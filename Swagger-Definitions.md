# Swagger 定義

Device Connect API の仕様は Swagger 2.0 を独自拡張した形式で定義されます。
以下の節で、独自拡張した部分について説明します。

## 必須事項
### operationId の記述
[Operation Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/2.0.md#operationObject) の operationId は Swagger 2.0 上では任意のパラメータですが、Device Connect API を定義する際は必ず指定してください。

例えば、[DeviceConnectCodegen](https://github.com/DeviceConnect/DeviceConnect-Experiments/tree/master/DeviceConnectCodegen) では各APIを明確に識別するために使用します。operationId を持たないAPIの定義が入力された場合は、不定の文字列で補完されるためスケルトンコードの出力は可能ですが、APIの一意性は担保されませんのでご注意ください。その際、警告が標準出力されます。