---
date: 2026-04-27 16:16:57
status: done
excerpt: 操作手册
tags:
alias:
---
# 解决方法 inkscape "Extension Formula (pdflatex) failed to load" error

1. 找到扩展路径  
   前往 `Inkscape > 首选项 > 系统 > Inkscape 扩展`

2. 在扩展路径中，找到 `pdflatex.inx`

3. 注释掉以下代码：

```irc
<dependency type="executable" location="path">pdflatex</dependency>
```

以及`pdflatex.py`

```python
 call(
                "pdflatex",
                tex_file,
                output_directory=self.tempdir,
                halt_on_error=True,
                oldie=True,
            )
```

`pdflatex`替换为路径

```python
        try:
            call(
                "/usr/local/texlive/2025/bin/universal-darwin/pdflatex",
                tex_file,
                output_directory=self.tempdir,
                halt_on_error=True,
                oldie=True,
            )
```
