对PDF进行简单的编辑还是挺常用的功能，比如把几个PDF、图片合并成一个PDF，从一个PDF中抽离出指定页等，但是在很多办公软件上收费的功能，lwe提供了简单编辑PDF的能力。

#### pdfm 合并PDF或者图片
按照指定的文件顺序，将多个PDF、图片文件合并成一个PDF文件

使用方式：
```text
Usage:
  lwe pdfm [flags]

Examples:
lwe pdfm out.pdf in1.pdf,in2.jpg,*.png,in3.pdf ...
```
- 指定输入文件时，同时支持PDF和图片。另，如果输入单个图片等价与将图片转换成PDF格式
- 目前支持的图片格式png|jpg|jpeg
- 指定输入文件时，支持文件名模糊匹配文件，模糊时多个文件之间顺序随机

***

#### pdfc 从PDF中截取指定的页
按照指定的文件顺序，将多个PDF、图片文件合并成一个PDF文件

使用方式：
```text
Usage:
  lwe pdfc [flags]

Examples:
lwe pdfc [-m] in.pdf outDir 2,3,5,7-9,15 ...

Flags:
  -h, --help    help for pdfc
  -m, --merge   merge all selected pages into one PDF,default is false

```
- 支持按照范围指定页面，比如7-9，等价7,8,9
- 可选参数-m,默认情况下，每个截取的页都生成独立对应的PDF，如果想要截取的结果合并到一个PDF中，命令中添加-m。