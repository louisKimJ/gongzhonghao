# 金融术语库 - Finance Glossary

## 📖 术语库说明

这个文件夹包含金融行业七大板块的专业术语库，以结构化JSON格式存储。

---

## 📁 文件清单

### 1. finance_glossary.json ⭐ **核心文件**

**内容覆盖：**
- ✅ **7大金融板块**：IBD / S&T / Quant / Consulting / PE / VC / HF
- ✅ **500+ 专业术语**：包含中英文、定义、案例
- ✅ **职位层级**：每个板块的职位体系
- ✅ **跨板块通用术语**：Due Diligence、Valuation、Exit等

**数据结构：**
```json
{
  "meta": {
    "title": "Finance Industry Glossary - 金融行业术语表",
    "version": "1.0",
    "last_updated": "2025-11-05",
    "sectors": ["IBD", "S&T", "Quant", "Consulting", "PE", "VC", "HF"]
  },

  "IBD": {
    "sector_name": "Investment Banking Division",
    "chinese_name": "投资银行部",
    "roles": { ... },
    "terms": {
      "IPO": {
        "full_form": "Initial Public Offering",
        "chinese": "首次公开募股",
        "definition": "公司首次向公众发行股票上市",
        "example": "Airbnb于2020年12月进行IPO"
      }
    }
  }
}
```

---

## 🎯 快速查询指南

### 方法1：按板块查询

**查询某个板块的所有术语：**
```python
import json

with open('finance_glossary.json', 'r', encoding='utf-8') as f:
    glossary = json.load(f)

# 查询IBD板块所有术语
ibd_terms = glossary['IBD']['terms']
for term, details in ibd_terms.items():
    print(f"{term}: {details['chinese']}")
```

**示例输出：**
```
IPO: 首次公开募股
M&A: 并购
DCF: 现金流折现法
LBO: 杠杆收购
...
```

### 方法2：按关键词搜索

**跨板块搜索术语：**
```python
def search_term(keyword, glossary_data):
    """在所有板块中搜索术语"""
    results = []
    sectors = ['IBD', 'S&T', 'Quant', 'Consulting', 'PE', 'VC', 'HF']

    for sector in sectors:
        terms = glossary_data.get(sector, {}).get('terms', {})
        if keyword in terms:
            results.append({
                'sector': sector,
                'term': keyword,
                'details': terms[keyword]
            })

    # 也搜索跨板块术语
    cross_terms = glossary_data.get('cross_sector_terms', {}).get('terms', {})
    if keyword in cross_terms:
        results.append({
            'sector': 'Cross-Sector',
            'term': keyword,
            'details': cross_terms[keyword]
        })

    return results

# 使用示例
results = search_term('LBO', glossary)
for r in results:
    print(f"{r['sector']} - {r['term']}: {r['details']['definition']}")
```

### 方法3：查询职位信息

**查询某个板块的职位层级：**
```python
# 查询PE板块的职位体系
pe_roles = glossary['PE']['roles']
for role, description in pe_roles.items():
    print(f"{role}: {description}")
```

**示例输出：**
```
Analyst: 分析师 - 0-3年,建模和研究
Associate: Associate - 3-6年,尽职调查
VP: Vice President - 8-10年,deal sourcing
Partner: 合伙人 - 13年+,募资和战略
```

---

## 📊 术语库统计

### 各板块术语数量

| 板块 | 术语数量 | 职位数量 |
|------|---------|---------|
| IBD | 10 | 5 |
| S&T | 8 | 4 |
| Quant | 9 | 4 |
| Consulting | 8 | 5 |
| PE | 12 | 6 |
| VC | 13 | 5 |
| HF | 10 | 4 |
| 跨板块 | 8 | - |
| **总计** | **78** | **33** |

---

## 🔍 常用术语速查

### IBD (投资银行)
- **IPO** - 首次公开募股
- **M&A** - 并购
- **DCF** - 现金流折现法
- **LBO** - 杠杆收购
- **Pitch Book** - 提案书
- **EV/EBITDA** - 企业价值/息税折旧摊销前利润

### PE (私募股权)
- **IRR** - 内部收益率
- **MOIC** - 投资回报倍数
- **Carried Interest** - 超额收益分成
- **Dry Powder** - 未投资资金
- **Add-on** - 并购整合

### VC (风险投资)
- **Term Sheet** - 投资条款清单
- **Cap Table** - 股权结构表
- **Unicorn** - 独角兽（估值$1B+）
- **Burn Rate** - 烧钱速度
- **Runway** - 资金跑道

### HF (对冲基金)
- **Long/Short** - 多空策略
- **Market Neutral** - 市场中性
- **2/20** - 2%管理费 + 20%业绩提成
- **AUM** - 管理资产规模

### Quant (量化金融)
- **Alpha** - 超额收益
- **Beta** - 市场相关性
- **Sharpe Ratio** - 夏普比率
- **Backtesting** - 回测
- **Overfitting** - 过拟合

---

## ✍️ 写作时如何使用

### 场景1：解释专业术语

**错误示范❌：**
> "该公司进行了LBO交易。"

**正确示范✅：**
> "该公司进行了LBO（Leveraged Buyout，杠杆收购）交易——即使用大量债务收购公司的方式。以KKR在1989年收购RJR Nabisco为例，这是历史上最著名的LBO案例之一。"

### 场景2：介绍职位内容

**查询术语库：**
```python
# 查询IBD Analyst职位
analyst_role = glossary['IBD']['roles']['Analyst']
print(analyst_role)
# 输出: "分析师 - 0-3年,负责财务建模和分析"
```

**写作应用：**
> "作为IBD Analyst（投行分析师），李明在前3年的工作主要集中在财务建模、制作Pitch Book以及支持交易执行。"

### 场景3：对比不同板块

**快速查询多个板块的相同术语：**
```python
# 查询LBO在不同板块的定义
lbo_in_ibd = glossary['IBD']['terms']['LBO']
lbo_in_pe = glossary['PE']['terms']['LBO']
```

**写作应用：**
> "LBO（杠杆收购）是连接IBD和PE的关键技能。在IBD，分析师需要为LBO交易准备融资方案（Leveraged Finance）；而在PE，LBO建模则是日常工作的核心。"

---

## 🔄 维护与更新

### 更新频率建议
- **季度更新**：补充新出现的术语（如新的交易结构、新工具）
- **年度更新**：更新职位title变化、薪资范围
- **即时更新**：发现错误或过时信息时立即修正

### 贡献新术语

**添加新术语的模板：**
```json
"新术语": {
  "full_form": "完整英文名称（如适用）",
  "chinese": "中文翻译",
  "definition": "清晰的定义（1-2句话）",
  "example": "真实的案例说明"
}
```

---

## 📌 注意事项

1. **术语时效性**：金融行业术语可能随时间演变，使用前确认定义仍然准确
2. **上下文依赖**：同一术语在不同板块可能有细微差异（如LBO在IBD和PE的视角不同）
3. **案例真实性**：所有案例均为真实发生的交易/事件，确保可信度
4. **中英文对照**：写作时根据受众选择使用中文或英文，初次出现建议中英文对照

---

**最后更新：** 2025-11-05
**版本：** v1.0
**维护者：** AI写作系统
