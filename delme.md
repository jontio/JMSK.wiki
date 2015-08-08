<head>
<meta http-equiv="content-type" content="text/html; charset=utf-8">
<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>
</head>

#**Math Support**
-------------------
CuteMarkEd uses [MathJax] for its ability to enter formula. Formulas are written as they are in [ \\(\LaTeX\\) ] [latex].

To enable math support in CuteMarkEd tick "Math Support" from the "Extras" menu bar.

For simple formulas such as x^2 these can be typed as `x^2` without any delimiters. For more complicated formulas such as \\(y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}\\) requires delimiters.

The two types of formulas are displayed and inline.

->This is a displayed formula; it is large and centered<-

$$y=a\sum_{k=1}^{\infty}k^{2}$$

While this formula here \\(y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}\\) is an inline formula; it is small and inline with the text.

The displayed delimiters are $<!-- -->$ and $<!-- -->$ while the inline delimiters are \\\\( and  \\\\). Displayed delimiters need to be on a paragraph all by themselves while inline formulas can be placed within paragraphs. For example ...

```
...

$$y=a\sum_{k=1}^{\infty}k^{2}$$

...
```

produces

$$y=a\sum_{k=1}^{\infty}k^{2}$$

while

``This formula here \\(y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}\\) is a test.``

produces

This formula here \\(y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}\\) is a test.

[WYSIWYG] programs such as [Lyx] can be used, and indeed was by me when creating these examples. In this case the latex output can be copied and pasted from Lyx to CuteMarkEd finally adding the delimiters manually. 


[MathJax]: http://docs.mathjax.org/en/latest/start.html "Docs » Getting Started"
[latex]: http://www.latex-project.org/ "LaTeX – A document preparation system"
[WYSIWYG]: http://en.wikipedia.org/wiki/Wysiwyg "What you see is what you get" 
[Lyx]: http://www.lyx.org/ "LyX – The Document Processor"
