# 公司Logo收集指南

**目的：** 快速建立金融求职内容所需的公司Logo库

---

## 一、Logo获取方法（按优先级）

### 方法1：公司官网 Media Kit（最推荐）

许多大公司提供官方Logo下载：

**示例：**
- **Goldman Sachs**: google搜索 "Goldman Sachs media kit" 或 "Goldman Sachs press resources"
- **McKinsey**: 访问官网 → About → Media Center
- **Two Sigma**: 官网底部通常有 Press/Media 链接

**优点：** 官方授权，质量最高
**缺点：** 并非所有公司都提供

---

### 方法2：维基百科 / Wikimedia Commons（公共领域）

**访问：** https://commons.wikimedia.org/

**搜索方法：**
1. 搜索公司英文名（如 "Goldman Sachs"）
2. 查找 Logo 或 Wordmark
3. 检查许可证（选择公共领域或CC BY-SA）
4. 下载SVG或PNG格式

**优点：** 合法使用，无版权风险
**缺点：** 不是所有公司都有

---

### 方法3：Brands of the World（免费Logo矢量图）

**访问：** https://www.brandsoftheworld.com/

**使用方法：**
1. 搜索公司名称
2. 下载矢量格式（AI/EPS/SVG）
3. 转换为PNG（可用 CloudConvert 在线转换）

**优点：** 矢量图，质量高，可缩放
**缺点：** 需要注册账号

---

### 方法4：官网截图（最后选择）

如果以上方法都找不到：

1. 访问公司官网
2. 截取首页Logo（高清）
3. 使用 **Remove.bg** 去除背景
4. 保存为PNG（透明背景）

**注意：** 只用于教育性案例介绍，添加版权声明

---

## 二、Logo文件规范

### 命名规则

```
公司英文名_logo.png
```

**示例：**
- `Goldman_Sachs_logo.png`
- `Jane_Street_logo.png`
- `McKinsey_logo.png`
- `Two_Sigma_logo.png`

**注意：**
- 使用下划线 `_` 连接多个单词
- 全部小写或首字母大写均可（建议首字母大写）
- 避免使用空格和特殊字符

---

### 文件格式要求

**推荐格式：** PNG（透明背景）

**技术规格：**
- 分辨率：至少 500x500 像素
- 背景：透明（PNG）或纯白色（JPG）
- 文件大小：建议 < 200KB

**格式转换工具：**
- **CloudConvert** - https://cloudconvert.com/ （SVG → PNG）
- **TinyPNG** - https://tinypng.com/ （压缩PNG）
- **Remove.bg** - https://remove.bg/ （去除背景）

---

## 三、快速批量收集（推荐工作流）

### 第1步：列出需要的公司清单

从 [`/写作参考/配图管理规范.md`](../../写作参考/配图管理规范.md) 的"2.2 行业分类清单"中选择常用公司。

**Quant优先级（前10家）：**
1. Jane Street
2. Citadel Securities
3. Two Sigma
4. Jump Trading
5. Hudson River Trading
6. Optiver
7. IMC Trading
8. DRW
9. 九坤投资
10. 幻方量化

**IBD优先级（前10家）：**
1. Goldman Sachs
2. Morgan Stanley
3. J.P. Morgan
4. Citigroup
5. Bank of America
6. 中金公司 (CICC)
7. 中信证券
8. UBS
9. Barclays
10. Credit Suisse

**Consulting优先级（前5家）：**
1. McKinsey & Company
2. Boston Consulting Group (BCG)
3. Bain & Company
4. Oliver Wyman
5. Deloitte Consulting

---

### 第2步：批量搜索和下载

**使用Wikimedia Commons批量搜索：**

1. 打开 https://commons.wikimedia.org/
2. 依次搜索每家公司
3. 下载PNG或SVG格式
4. 重命名为规范文件名
5. 保存到对应行业文件夹

**使用Google搜索：**

```
公司名 logo site:wikimedia.org
```

例如：
```
Jane Street logo site:wikimedia.org
Goldman Sachs logo site:wikimedia.org
```

---

### 第3步：组织文件

按行业分类保存：

```
images/company_logos/
├── quant/
│   ├── Jane_Street_logo.png
│   ├── Two_Sigma_logo.png
│   └── Citadel_Securities_logo.png
├── ibd/
│   ├── Goldman_Sachs_logo.png
│   ├── Morgan_Stanley_logo.png
│   └── JP_Morgan_logo.png
└── consulting/
    ├── McKinsey_logo.png
    ├── BCG_logo.png
    └── Bain_logo.png
```

---

## 四、使用Logo时的注意事项

### 法律合规

**✅ 安全使用场景：**
- 学员案例介绍（"XX同学拿到了Goldman Sachs的offer"）
- 行业分析（"头部投行包括Goldman Sachs、Morgan Stanley..."）
- 求职指南（"这些公司的面试流程..."）

**⚠️ 需要添加声明：**

在文章末尾添加：

```markdown
---
**声明：** 本文中使用的公司Logo仅用于案例展示和教育分享目的，所有商标权归各公司所有。如有侵权，请联系删除。
```

**❌ 避免的情况：**
- 暗示与公司有合作关系
- 用于商业推广
- 篡改或丑化Logo

---

## 五、Logo库维护

### 定期更新

**更新频率：** 每季度检查一次

**检查内容：**
- [ ] 公司是否更换了新Logo
- [ ] 是否有新的重点公司需要添加
- [ ] 文件是否损坏或缺失

### 版本控制

如果公司更换Logo：

1. 保留旧版本：`Goldman_Sachs_logo_old.png`
2. 保存新版本：`Goldman_Sachs_logo.png`
3. 在文档中注明更换时间

---

## 六、常见问题

**Q1: 找不到某公司的Logo怎么办？**
A: 先尝试官网、Wikimedia、Brands of the World。如果都没有，可以官网截图并去背景，但要添加版权声明。

**Q2: Logo有多个版本（彩色/黑白/简化），用哪个？**
A: 优先使用彩色完整版。如果文章背景深色，准备一个白色版本。

**Q3: 中国公司Logo去哪里找？**
A:
- 官网（如中金公司、中信证券都有官网）
- 百度百科（有些公司Logo在百度百科）
- 官方公众号头像（截图并去背景）

**Q4: Logo太大/太小怎么办？**
A: 使用在线工具调整大小：
- **Resize Image** - https://resizeimage.net/
- 目标尺寸：500-1000px宽度

**Q5: Logo背景不透明怎么办？**
A: 使用 **Remove.bg** (https://remove.bg/) 自动去除背景，导出PNG格式。

---

## 七、推荐工具汇总

| 工具 | 用途 | 网址 |
|-----|------|------|
| Wikimedia Commons | 公共领域Logo | https://commons.wikimedia.org/ |
| Brands of the World | 矢量Logo下载 | https://www.brandsoftheworld.com/ |
| CloudConvert | 格式转换（SVG→PNG） | https://cloudconvert.com/ |
| Remove.bg | 去除背景 | https://remove.bg/ |
| TinyPNG | 压缩PNG | https://tinypng.com/ |
| Resize Image | 调整大小 | https://resizeimage.net/ |

---

## 八、快速启动检查清单

开始收集Logo前，确认：

- [ ] 已创建文件夹结构（quant/ibd/consulting等）
- [ ] 已列出优先收集的公司清单（前20家）
- [ ] 已注册Brands of the World账号（如需要）
- [ ] 已准备好格式转换工具
- [ ] 理解Logo使用的法律边界

---

**预计时间：** 收集前20家公司Logo约需 1-2 小时

**建议策略：** 先收集最常用的10家，后续按需添加

**下一步：**
- 查看 [`/写作参考/配图管理规范.md`](../../写作参考/配图管理规范.md) 了解完整配图系统
- 开始收集你最常提到的公司Logo
