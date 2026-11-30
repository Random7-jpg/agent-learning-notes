3. 逐项对比：LlmClient 省掉了什么？
对比维度	原生 openai SDK	LlmClient.ask()
客户端初始化	需要手动 OpenAI(api_key=..., base_url=...)	封装在内部，外部不感知
认证信息	需要显式读取并传递 OPENAI_API_KEY	由 Provider 配置统一管理
URL / 端点	需要显式设置 base_url	根据 Provider 自动解析
消息格式	手动构造 messages=[{"role":..., "content":...}]	可直接传字符串，内部转换为标准格式
模型名称	每次调用都要传 model="..."	通常在客户端初始化时绑定，或由 Provider 决定
响应解析	需要写 response.choices[0].message.content	直接返回文本，或返回归一化的 LlmResponse 对象
切换成本	需要改代码中的 base_url / 客户端类型	通常只需改环境变量或 Provider 枚举
结论：LlmClient 省掉的主要是三类样板代码——认证与端点配置、OpenAI 特定的消息与响应格式、每次调用重复传入的模型参数。它的价值不在于“让单次调用更短”，而在于把与提供商绑定的部分隔离在一层薄薄的适配器里，使上层 Agent 逻辑对“换模型、换提供商”保持稳定。