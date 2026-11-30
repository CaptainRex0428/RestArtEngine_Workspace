# UE 材质编辑中的参数、输入引脚与代码编辑

阅读样本为本地 UE 5.7.4，源码提交 `f4a09164cd32`。RestArtEngine 对照版本为 `fb598fa`。下列 UE 路径相对于 Engine/Source，记录设计观察和本引擎的取舍。

| 用户操作 | UE 实现线索 | 可借用的设计 |
| --- | --- | --- |
| 在材质实例里找一个可调值 | `Runtime/Engine/Public/Materials/MaterialExpressionParameter.h` 定义参数名、分组和顺序；`MaterialExpressionScalarParameter.h` 提供滑块范围；`MaterialInstanceEditor.cpp` 消费参数组 | 用显式暴露的参数生成调参面板。控件读取资产元数据，复用实时值更新。实例覆盖与默认值分别保存。 |
| 在 Custom 节点引用一根线 | `Runtime/Engine/Public/Materials/MaterialExpressionCustom.h` 的 FCustomInput 同时保存输入名和连接；`Private/Materials/HLSLMaterialTranslator.cpp` 的 CustomExpression 按名称和传入表达式类型生成声明 | 为消费端引脚定义代码名和类型。一个来源可以在不同节点中承担不同语义；修改来源节点的显示名无需使已有代码失效。 |
| 输入代码、查看错误并定位 | `Editor/MaterialEditor/Private/MaterialNodes/SGraphNodeMaterialCustom.cpp` 使用 HLSL 着色器文本组件；MaterialStats 也使用同一 marshaller。MaterialEditor 可以依据表达式引用跳到图节点 | 着色复用现有组件，提示的数据来自实际绑定。复用现有逐节点 #line，从诊断定位具体节点和函数体行。 |
| 编辑引擎 C++ | `Developer/SourceCodeAccess/Public/ISourceCodeAccessor.h` 抽象打开解决方案和文件行列 | 保留 IDE 的项目索引；有具体文件诊断时，再扩展当前只能打开解决方案的入口。 |

## 对 RestArtEngine 的建议顺序（提案）

1. 先为 Custom 的三个现有插槽提供稳定代码名和显式类型，例如 BaseColor（float3）和 Strength（float）。可在现有 float4 传输接口内生成类型化局部绑定。着色程序缓存键必须包括引脚名与类型；改数值仍只更新常量。旧资产默认保留 A/B/C 的 float4 语义。
2. 同一份绑定描述同时驱动只读函数签名、当前节点的候选词和诊断。先做准确的局部提示，再决定是否集成可解析工程 includes 的语义服务。引脚需要检查标识符、重名、保留字，以及重命名后对已有草稿的影响。
3. 增加暴露参数和实例覆盖，区分亲自设计材质算法与日常调参。参数身份独立于可改的显示名；覆盖只能影响绑定的实例。用两实例同屏验证，一边拖动强度，另一边保持原值，着色程序版本不变。

后续实现见[逐节点输入声明与默认值](../tasks/2026-11-30-material-graph/v5.md)和[只读 HLSL 提示](../tasks/2026-11-30-material-graph/v4.md)。材质实例的参数分组、稳定 ID 与逐实例覆盖仍是提案。
