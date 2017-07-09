
<p align="center">
  <a href ="https://github.com/joeyguo/gka"><img alt="gka" src="https://user-images.githubusercontent.com/10385585/27863888-bb5e4826-61be-11e7-8994-4b19bb49bb22.png"></a>
</p>
<p align="center">
简单的、高效的帧动画生成工具
</p>
<p align="center">
<a href="https://www.npmjs.org/package/gka"><img src="https://img.shields.io/npm/v/gka.svg?style=flat"></a>
<a href="https://github.com/joeyguo/gka#license"><img src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
</p>

--- 

## gka

[gka](https://github.com/joeyguo/gka) 是一款简单的、高效的帧动画生成工具。

通过对图片集进行处理，一键式生成序列帧动画文件，并内置相关优化。

* **一键式 :**  图片文件批量序列化重命名，生成 css keyframes，生成帧动画预览文件
* **性能佳 :**  支持图片压缩✓，支持`合图模式`✓，`相同帧图片复用`✓

查看 [github源代码](https://github.com/joeyguo/gka)

## 帧动画

帧动画是一种常见的动画形式，通过系列图片的连续播放来达到动画效果

![preview](https://cloud.githubusercontent.com/assets/10385585/24502038/ac4bd9f2-157e-11e7-87e0-a9a44aaffafa.gif)

## 使用 css animation 制作帧动画[人工]

从设计师拿到一组图片文件后，开始下面工作

1. 一般需要先修改一下每张图片的文件名
2. 计算 keyframes 中的各个百分比及匹配对应的图片
3. 当使用合图时，需要计算每一帧的位置数据
4. coding..

如果人工去做这些的话，是相当繁琐的。一旦设计师想改一改动画，重新计算将是繁琐＋痛苦..

而这些，让 [gka](https://github.com/joeyguo/gka) 去做吧！

## gka 安装

```sh
$ sudo npm install -g gka
```

## gka 使用

### `gka <options> <files>`

```
-d, --dir <string>            -d  图片文件夹地址
-p, --prefix <string>         -p  重命名前缀
-f, --frameduration <number>  -f  每帧时长 默认为 0.04
-i, --info <boolean>          -i  是否输出信息文件 默认 false

-s, --sprites <boolean>       -s  是否开启合图模式 默认 false
-a, --algorithm <string>      -a  合图布局模式 默认 binary-tree

-t, --tiny <string>           -t 图片文件夹地址 压缩图片
```

## gka 示例

### 生成帧动画 &middot; `普通模式`

```sh
$ gka -d [imageDirPath] -p [prefix] 
```

1.示例参数： 

- 图片目录：E:\gka-test\img
- 图片名前缀：joe-

2.命令

```sh
$ gka -d E:\gka-test\img -p joe-
```

3.结果： 
<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>
./img
├── 00.png
├── 01.png
├── 02.png
├── 03.png
├── 04.png
└── ...
</code></pre></td>
<td><pre><code>
./img-gka
└── gka.html
└── joe-gka.css
└── img
    ├── joe-1.png
    ├── joe-2.png
    ├── joe-3.png
    ├── joe-4.png
    └── ...
</code></pre></td>
        </tr>
    </tbody>
</table>

4.效果： 

![joe](https://user-images.githubusercontent.com/10385585/27990811-501d09e2-6495-11e7-8532-f4a98a27c97d.gif)

## 生成帧动画 &middot; `合图模式`

```sh
$ gka -d [imageDirPath] -p [prefix] -s true
```

1.示例参数： 

- 图片目录：E:\gka-test\img
- 图片名前缀：iori-
- 每帧时长：0.08

2.命令

```sh
$ gka -d E:\gka-test\img -p iori- -s true -f 0.08 
```

3.结果： 
<table>
    <thead>
        <tr><th>Before</th><th>After</th></tr>
    </thead>
    <tbody>
        <tr>
            <td><pre><code>
./img
├── 00.png
├── 01.png
├── 02.png
├── 03.png
├── 04.png
└── ...
</code></pre></td>
<td><pre><code> 
./img-gka-sprites
└── img
    └── iori-sprites.png
└── gka.html
└── iori-gka.css
</code></pre></td>
        </tr>
    </tbody>
</table>

4.效果： 

![iori](https://user-images.githubusercontent.com/10385585/27990817-776c7546-6495-11e7-8f2b-16059ea03db8.gif)

# Github

[https://github.com/joeyguo/gka](https://github.com/joeyguo/gka)

# Welcome

* 欢迎 Pull requests、Issues 一般在24小时内处理
* 讨论与咨询请+QQ 3201590286  :D
