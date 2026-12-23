# Feifei Gao 个人主页

网址：https://xiaolongmen0109-eng.github.io

网页文字都在 `content/` 文件夹和 `_config.yml` 里，**修改内容不需要碰 HTML**。保存后 GitHub 会自动重新生成网页，一般一两分钟生效。

## 想改什么，改哪个文件

| 要改的内容 | 文件 |
|---|---|
| 姓名、标语、地点、邮箱、GitHub 等链接 | `_config.yml` |
| 栏目的名称、顺序、显示或隐藏 | `_config.yml` 里的 `sections` |
| 个人简介、研究兴趣 | `content/about.md` |
| 工作和研究经历 | `content/experience.md` |
| 项目 | `content/projects.md` |
| 论文 | `content/publications.md` |
| 会议 | `content/conferences.md` |
| 照片 | 用同名文件替换 `assets/portrait.jpg`（建议比例 4:5） |

## 怎么修改

### 方法一：在 GitHub 网页上改（推荐）

1. 登录 GitHub，打开仓库 `xiaolongmen0109-eng.github.io`。
2. 点开要改的文件，再点右上角的铅笔图标。
3. 修改文字，点 **Commit changes** 保存。
4. 等一两分钟，刷新网页。看到的还是旧版就按 Ctrl+F5。

### 方法二：在电脑上改

用任意文本编辑器改好文件，然后在本文件夹运行：

```bash
git pull
```

```bash
git add . && git commit -m "Update content" && git push
```

如果在 GitHub 网页上改过，电脑上动手前一定要先运行 `git pull`。

## 文字格式

| 写法 | 效果 |
|---|---|
| `**文字**` | **加粗** |
| `*文字*` | *斜体*，用于物种拉丁名和期刊名 |
| `[文字](https://网址)` | 链接 |
| `- 文字` | 列表中的一条 |
| `> 文字` | 灰色小字说明 |

两段之间要空一行。在 `about.md` 里，同一段中第二处及以后的加粗会显示为绿色，用来突出研究方向。

## 常用示例

### 添加项目

在 `content/projects.md` 对应的分组下添加。`##` 是分组，`###` 是项目，时间和项目名之间用 `|` 隔开，下面是点击后展开的详情：

```
## AI for ecology

### 2026 | Project title
*Project lead.* Describe the question, your contribution and the result.
```

### 添加论文

在 `content/publications.md` 对应的小标题下加一行：

```
- **Gao F.**, Li S. (2027). Paper title. *Journal Name*, 12(3): 45–67. [doi:10.xxxx/xxxxx](https://doi.org/10.xxxx/xxxxx)
```

### 添加会议或经历

在 `content/conferences.md` 或 `content/experience.md` 里添加，`##` 后面写时间：

```
## 2026
**Session organizer**, Conference name, City; session title
```

### 添加链接（Google Scholar、ORCID、CV 等）

`_config.yml` 的 `links` 里已经写好了示例。去掉行首的 `# `，保留前面的两个空格，再换成真实网址。CV 要先把 PDF 上传到 `assets/` 文件夹。

### 添加新栏目

1. 在 `content/` 里新建文件，例如 `awards.md`。
2. 在 `_config.yml` 的 `sections` 里加一行：

```
  - { title: "Awards", file: awards.md, style: timeline, icon: file }
```

`style` 有三种：`text`（普通文字）、`timeline`（左边时间，右边内容）、`projects`（点击展开）。

## 注意事项

- `_config.yml` 对格式比较严格：用英文标点，文字放在英文双引号里，不要改动行首的空格。
- `projects.md`、`experience.md`、`conferences.md` 中，第一个 `##` 之前的文字是给编辑者看的说明，不会显示在网页上。
- 这个仓库是公开的，所有文件和修改记录都能被看到，不要放电话、身份证号等隐私信息。

## 出问题了怎么办

- **网页没有变化：**打开仓库的 **Actions** 页面。出现红色叉号说明生成失败，通常是 `_config.yml` 格式有误。这时网站会继续显示上一个正常版本。
- **想恢复以前的内容：**打开文件，点 **History**，找到之前的版本，把内容复制回来再保存。

## 其他文件

平时不用改：`index.html` 是网页模板，`style.css` 是颜色、字体和间距（主题颜色在文件最上面几行），`_includes/` 是图标和深色模式，`assets/fonts/` 是字体。

深色模式在访客当地时间 19:00 到次日 7:00 自动开启，时间可以在 `_includes/theme.html` 里修改。
