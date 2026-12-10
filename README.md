# Q9 学术 PPT 模板与格式适配

本仓库对应波尔赛题 **ppt-710fbc72：学术 PPT 模板与格式适配**。
本题作品位于仓库根目录，入口为 [SKILL.md](SKILL.md)，提交说明为 [SUBMISSION.md](SUBMISSION.md)。

## 功能与使用

使用真实 PPTX 模板的母版、版式、占位符和主题，适配科研演示内容或已有演示稿；保留来源映射、备注和可编辑对象，等比处理图片，并检查整册继承关系及真实导出结果。

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

完整输入输出、参数、导出与异常处理见 [SKILL.md](SKILL.md)。
合成调用示例见 [examples/synthetic_minimal.md](examples/synthetic_minimal.md)。
生成文件应放在仓库外的独立输出目录。

## 验证与边界

本地24项合成测试通过。两页合成稿经 Microsoft PowerPoint 实际打开并导出，确认原生页码显示以及图片版心边距修复。测试不代表正式案例成绩或与基础 Agent 的公平对照。

完整导出需要 LibreOffice，或 Windows PowerPoint 与 pywin32；Python 有限渲染器不能证明 Office 高保真。分组内图片、复杂图表、字体替换、对象间避让及科学事实仍需逐页复核。

本仓库仅发布文本 Skill 资源，不包含私人会话轨迹、凭证、历史运行日志、预制正式案例答案或二进制成品。
