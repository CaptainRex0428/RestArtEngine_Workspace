# 金属反射的粗糙度连续性与成本

引擎提交 `69873e7`、`f5ca9ed`。历次尝试见 [v1 基线](v1.md)、[v2 可见法线](v2.md)、[v3 尾部与采样中心](v3.md)、[v4 空间滤波与开销](v4.md)、[v5 首轮测量](v5.md)、[v6 球面与抗锯齿](v6.md)和 [v7 最终着色器复核](v7.md)。经验见[实时 GI 验证](../../experience/RealtimeGiVerification.md)和[抗锯齿](../../experience/AntiAliasing.md)。当前倒影受当帧采样数和体素精度限制，强光与细节仍可能产生颗粒。
