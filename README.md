[academic_paper_workflow_Codex_README.md](https://github.com/user-attachments/files/28939337/academic_paper_workflow_Codex_README.md)
# academic_paper_workflow 在 Codex / VS Code 中的使用说明

本文档用于记录如何在 Windows + VS Code + Codex 环境中安装和使用 `academic_paper_workflow` skill，对中文课程论文、调研报告或科研报告进行审查与修改。

---

## 1. 这个 skill 是做什么的

`academic_paper_workflow` 是一个面向论文/报告写作的 Codex skill，主要用于：

- 审查论文或课程报告中的不严谨表述；
- 检查是否存在缺少证据的结论；
- 检查是否有过度表述，例如“已验证”“可部署”“真实场景验证”等；
- 防止 AI 编造数据、实验、参考文献、DOI 或真实验证；
- 帮助生成更保守、更适合作业/论文场景的修改版文本；
- 可配合脚本检查文稿清洁度、数据可追溯性、图表质量和投稿准备度。

它不是自动写论文工具，更适合作为“审稿 + 修改边界控制 + 证据检查”工具。

---

## 2. 正确的目录结构

Codex skill 的标准结构是：一个 skill 文件夹中包含 `SKILL.md`。

对于本项目，推荐结构如下：

```text
D:\大二下\海洋机器人学
└─ .agents
   └─ skills
      └─ academic_paper_workflow
         ├─ SKILL.md
         ├─ scripts
         └─ references
```

其中最关键的是：

```powershell
D:\大二下\海洋机器人学\.agents\skills\academic_paper_workflow\SKILL.md
```

可以用下面命令检查：

```powershell
Test-Path "D:\大二下\海洋机器人学\.agents\skills\academic_paper_workflow\SKILL.md"
```

如果输出为：

```text
True
```

说明 skill 安装位置正确。

---

## 3. 从 GitHub 下载 skill

在 PowerShell 中执行：

```powershell
git clone https://github.com/huier5635-cmd/academic-paper-workflow-skill.git
```

该命令会把仓库 clone 到“当前 PowerShell 所在目录”下。例如：

```powershell
PS E:\>
```

执行后会生成：

```text
E:\academic-paper-workflow-skill
```

---

## 4. GitHub clone 代理问题

如果执行 `git clone` 时出现：

```text
Failed to connect to github.com port 443
```

说明 Git 没有连上 GitHub。即使浏览器可以打开 GitHub，PowerShell 里的 Git 也不一定会自动走梯子。

可以给 Git 设置代理：

```powershell
git config --global http.proxy http://127.0.0.1:7897
git config --global https.proxy http://127.0.0.1:7897
```

查看 Git 当前代理：

```powershell
git config --global --get http.proxy
git config --global --get https.proxy
```

取消 Git 全局代理：

```powershell
git config --global --unset http.proxy
git config --global --unset https.proxy
```

更推荐单次使用代理，避免永久影响环境：

```powershell
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 clone https://github.com/huier5635-cmd/academic-paper-workflow-skill.git
```

注意：端口 `7897` 需要改成自己梯子软件里的实际 HTTP / Mixed Port。

---

## 5. 复制 skill 到论文项目

假设已经 clone 到：

```text
E:\academic-paper-workflow-skill
```

目标论文项目是：

```text
D:\大二下\海洋机器人学
```

则执行：

```powershell
cd "E:\academic-paper-workflow-skill"

New-Item -ItemType Directory -Force "D:\大二下\海洋机器人学\.agents\skills"

Copy-Item -Recurse ".agents\skills\academic_paper_workflow" "D:\大二下\海洋机器人学\.agents\skills\"
```

复制后检查：

```powershell
Test-Path "D:\大二下\海洋机器人学\.agents\skills\academic_paper_workflow\SKILL.md"
```

如果误复制成了：

```text
D:\大二下\海洋机器人学\.agents\skills\SKILL.md
```

需要修正为：

```powershell
cd "D:\大二下\海洋机器人学"

New-Item -ItemType Directory -Force ".agents\skills\academic_paper_workflow"

Move-Item ".agents\skills\SKILL.md" ".agents\skills\academic_paper_workflow\"
Move-Item ".agents\skills\scripts" ".agents\skills\academic_paper_workflow\" -ErrorAction SilentlyContinue
Move-Item ".agents\skills\references" ".agents\skills\academic_paper_workflow\" -ErrorAction SilentlyContinue
```

---

## 6. 安装 python-docx

如果需要检查 `.docx` 文档，需要安装：

```powershell
python -m pip install python-docx
```

如果 pip 因代理报错，可以先检查 Python 读到的系统代理：

```powershell
python -c "import urllib.request; print(urllib.request.getproxies())"
```

如果输出类似：

```text
{'http': 'http://127.0.0.1:7897', 'https': 'https://127.0.0.1:7897'}
```

可能会导致 pip 把本地代理当成 HTTPS 代理连接，从而失败。此时可以显式指定 HTTP 代理：

```powershell
python -m pip install python-docx -i https://pypi.tuna.tsinghua.edu.cn/simple --proxy http://127.0.0.1:7897
```

注意这里必须写：

```text
http://127.0.0.1:7897
```

不要写：

```text
https://127.0.0.1:7897
```

安装完成后测试：

```powershell
python -c "import docx; print('ok')"
```

---

## 7. 在 VS Code 中使用 Codex

打开 VS Code 后，确保当前工作区是论文项目目录，例如：

```text
D:\大二下\海洋机器人学
```

然后打开右侧 Codex 面板。

可以先让 Codex 检查 skill 是否可用：

```text
List available skills. Confirm whether academic_paper_workflow is available. Do not modify any files.
```

如果返回列表中有：

```text
academic_paper_workflow
```

并显示类似路径：

```text
D:/大二下/海洋机器人学/.agents/skills/academic_paper_workflow/SKILL.md
```

说明 skill 已经识别成功。

有些 VS Code 版本中 `/skills` 可能没有反应，不影响使用。直接在提示词中写：

```text
Use $academic_paper_workflow ...
```

即可显式调用。

---

## 8. 推荐使用流程

建议按“三步走”使用，不要一开始就让 Codex 直接大改。

### 第一步：只检查，不修改

```text
Use $academic_paper_workflow 审查当前这个中文课程调研报告。

请保持中文输出，不要翻译成英文。

先检查项目中的主要报告文件，不要修改任何文件。请重点审查：
1. 是否有缺少依据的结论；
2. 是否有表述过度、像“已验证”“可部署”“真实场景验证”等但缺少证据的说法；
3. 图表、图注、引用是否完整；
4. 文章结构是否适合课程调研报告；
5. 哪些地方需要补充参考文献或证据。

请先只给出中文的问题清单和修改建议，不要直接改文件。
```

### 第二步：根据审查结果修改

```text
Use $academic_paper_workflow 修改这篇中文报告。

请基于你刚才审查得到的问题清单逐项修改，而不是重新写一篇。

要求：
1. 保持中文写作，不要翻译成英文；
2. 尽量保持原来的章节结构、标题层级和写作风格；
3. 不要编造数据、实验结果、参考文献、DOI、真实场景验证或工程部署结论；
4. 如果某个结论缺少证据，请改成更保守、更符合课程调研报告的表述；
5. 如果某处确实需要参考文献但当前项目中没有可靠来源，请标注为“需补充参考文献”，不要自行编造；
6. 如果图表、图注或数据来源缺失，请在修改版中保守处理，并在最后列出仍需人工补充的内容；
7. 不要覆盖原文件，请另存为一个新的修改版文件；
8. 修改完成后，请给出简短的修改说明，列出主要改动和仍未解决的问题。
```

### 第三步：人工确认

Codex 修改后，需要人工检查：

- 是否真的没有覆盖原文件；
- 是否有新增但没有来源的参考文献；
- 是否有把中文改成英文；
- 是否把“缺少证据”的内容改得更保守；
- 是否仍有“需补充参考文献”“需人工核验”等标记。

---

## 9. 常用提示词模板

### 检查 skill 是否可用

```text
List available skills. Confirm whether academic_paper_workflow is available. Do not modify any files.
```

### 审查项目结构

```text
Use $academic_paper_workflow to inspect this VS Code workspace.

First verify whether the skill is installed correctly.
Then identify the main manuscript/report files in this project.
Do not modify any files.
After inspection, tell me exactly what you found and propose the next steps for reviewing the report.
```

### 中文报告审查

```text
Use $academic_paper_workflow 审查这篇中文报告。

保持中文输出，不要翻译成英文。
不要修改文件。
请列出缺少证据、表述过度、引用不足、图表说明不清和结构问题。
```

### 中文报告修改

```text
Use $academic_paper_workflow 修改这篇中文报告。

保持中文，不要翻译成英文。
不要编造数据、实验、参考文献、DOI 或真实验证。
缺少证据的结论请改成更保守的说法。
尽量保持原章节结构。
不要覆盖原文件，请另存为新的修改版文件。
```

### 运行文稿清洁度检查脚本

```text
Use $academic_paper_workflow.

Run the manuscript cleanliness checker on the main report file.
Create a reports folder if needed.
Save the result to reports/cleanliness.md.
Show me the command before running it.
```

---

## 10. 手动运行检查脚本

进入项目目录：

```powershell
cd "D:\大二下\海洋机器人学"
```

创建 reports 文件夹：

```powershell
New-Item -ItemType Directory -Force reports
```

运行文稿清洁度检查：

```powershell
python ".agents\skills\academic_paper_workflow\scripts\check_manuscript_cleanliness.py" "你的报告文件.docx" --output "reports\cleanliness.md"
```

如果是 Markdown 文件：

```powershell
python ".agents\skills\academic_paper_workflow\scripts\check_manuscript_cleanliness.py" "你的报告文件.md" --output "reports\cleanliness.md"
```

---

## 11. 建议添加 AGENTS.md

可以在论文项目根目录下新建：

```text
AGENTS.md
```

推荐内容：

```markdown
# Project Instructions

This is a Chinese academic/course report project.

When reviewing or editing the manuscript, use the academic_paper_workflow skill when relevant.

Keep all manuscript edits in Chinese unless explicitly asked otherwise.

Do not invent experimental results, source data, references, DOIs, field validation, deployment claims, or real-world verification.

Before editing manuscript files, first provide a plan and ask for confirmation.

Unsupported claims should be reported as missing evidence or rewritten conservatively, rather than being treated as verified claims.

Do not overwrite the original manuscript. Save revised versions as new files.
```

---

## 12. 注意事项

- `$academic_paper_workflow` 这个 skill 名称本身是英文，但提示词和输出可以是中文。
- 一定要明确写“保持中文，不要翻译成英文”。
- 一定要明确写“不要覆盖原文件”。
- 不要让 Codex 自行编造参考文献、DOI、实验数据或真实验证。
- 如果 Codex 要运行命令，先看清楚命令内容，再点允许。
- 如果修改结果不满意，可以让它基于“刚才的问题清单”继续局部修改，而不是重写全文。

---

## 13. 最小可用流程

如果只想快速使用，可以记住下面三步：

1. 检查 skill：

```text
List available skills. Confirm whether academic_paper_workflow is available. Do not modify any files.
```

2. 审查报告：

```text
Use $academic_paper_workflow 审查这篇中文报告。保持中文，不要修改文件，只列出问题清单和修改建议。
```

3. 修改报告：

```text
Use $academic_paper_workflow 修改这篇中文报告。保持中文，不要编造数据、实验、参考文献、DOI 或真实验证；缺少证据的结论改得更保守；不要覆盖原文件，另存为新的修改版文件。
```
