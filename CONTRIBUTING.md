# Contributing to Gaokao-Math-Problems-Compilation

Thank you for helping improve this open-source LaTeX & TikZ Gaokao math corpus!

## Ways to Contribute / 参与方式

1. **Report Errata (勘误反馈)**
   - Open an [Issue](https://github.com/DxAThing/Gaokao-Math-Problems-Compilation/issues) specifying the **year, exam region/version, and problem number** (年份、卷别与题号).
   - If reporting a figure defect or typo against an original scan, a screenshot or brief description of the mismatch is very helpful.
2. **Fix Problems or Solutions (修正题目与解析)**
   - Edit the corresponding `.tex` file under `content/`.
   - Keep LaTeX macros and formatting consistent with `styles.tex`.
3. **Improve TikZ Vector Figures (改进 TikZ 矢量图)**
   - Vector figure sources live in `img_repaint/`, `templates/`, and `statistical-charts.tex`.
   - Ensure file names and referenced paths match exact letter case so builds succeed on both Linux and Windows.
4. **Build & Tooling Improvements (构建与组卷工具)**
   - Check the pinned [Roadmap (#8)](https://github.com/DxAThing/Gaokao-Math-Problems-Compilation/issues/8) for ongoing work on the LaTeX exam-assembly toolkit and CI verification.

## Local Verification Before Opening a PR / 提交 PR 前本地验证

Prerequisites: TeX Live (`xelatex`, `latexmk`) with `SimSun`, `SimHei`, `KaiTi`, `Times New Roman`, and `STIX` fonts.

```bash
# Build both Compilation.pdf and Compilation-answer.pdf
make pdf

# Or build a single target
make pdf-main
make pdf-answer

# Clean build artifacts before committing
make clean
```

Please keep PRs focused and verify that `make pdf` compiles cleanly without introducing new LaTeX errors.

## License / 许可协议

By contributing, you agree that your contributions will be licensed under the repository's [CC BY-SA 4.0](./LICENSE) license.
