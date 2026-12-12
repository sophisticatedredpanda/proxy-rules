# 规则维护

- `ruleset/` 根目录只放 Surge 和 Clash（Mihomo）共用的规则。
- `ruleset/surge/` 和 `ruleset/clash/` 只放平台差异。同名列表叠加使用，通用条目只写一次。
- 保留仍被引用的空列表。
- 按功能分步提交，提交信息末尾不附测试或验证过程。
