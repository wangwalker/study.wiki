# Flexbox 弹性布局
2009年，W3C提出一种新的布局——flex布局，可以更加简单、灵活的实现各种页面布局，并且还可以实现响应式变化，给予flex布局，可以完全替代之前的基于`display`+`position`+`float`的各种布局方式。

## 如何使用

任何容器都可以指定为flex布局，为`class="box"`的div设置flex布局，行内元素可以用`inline-flex`：
```css
.box {
    display: flex; 
}
```
## 基本概念
在flex弹性布局中，为了实现非常灵活的布局细节，这里定义了两个轴，
* 主轴（main axis）开始端为main start，结束端为main end
* 交叉轴（cross axis），开始端为cross start，结束端为cross end，

用它们来控制布局内项目之间的依赖、约束关系。

### 容器属性
flexbox容器一共有6个属性：
* flex-direction; 决定主轴的方向，水平row，垂直column
* flex-wrap; 在主轴方向上是否换行显示
* flex-flow; flex-direction和flex-wrap的合并
* justify-content; 容器内元素在主轴上的对齐方式
* align-items; 容器内元素在交叉轴上的对齐方式
* align-content; 有多个轴线时的对齐方式，如果容器内项目只有一根轴线，则不起任何作用

#### flex-direction 主轴显示方向
可以取的值有：
```css
.box {
  flex-direction: row | row-reverse | column | column-reverse;
}
```
* **row**; 默认值，从左到右显示
* row-reverse; 从右到左显示
* column; 从上到下显示
* column-reverse; 从下到上显示

***
row

![flex-direction-row](https://walker-files.oss-cn-beijing.aliyuncs.com/images/study/flex/flex-direction-row.png) 

***
row-reverse

![flex-direction-row](https://walker-files.oss-cn-beijing.aliyuncs.com/images/study/flex/flex-direction-row-reverse.png) 

***
column

![flex-direction-row](https://walker-files.oss-cn-beijing.aliyuncs.com/images/study/flex/flex-direction-column.png) 

***
column-reverse

![flex-direction-row](https://walker-files.oss-cn-beijing.aliyuncs.com/images/study/flex/flex-direction-column-reverse.png) 

#### flex-wrap 如果容器内项目超过了主轴长度，是否要换行显示
```css
.box {
  flex-wrap: nowrap | wrap | wrap-reverse;
}
```
* **nowrap**; 不换行，默认值，这就意味着会有一些项目会被隐藏掉
* wrap; 换行，将超出部分项目显示在下一行
* wrap-reverse; 换行，但是将前面的放在下面，后面的放在上面

#### flex-flow flex-direction和flex-wrap的简写形式
```css
.box {
  flex-flow: row nowrap | column nowrap| row wrap | column wrap | ...;
}
```

#### justify-content 主轴上的对齐方式
```css
.box {
  justify-content: flex-start | center | flex-end | space-around | space-between;
}
```
* **flex-start**; 默认值， 主轴开始端对齐，row为左对齐，column为上对齐, ...
* center; 居中对齐
* flex-end; 主轴结束端对齐，row为右对齐，column为下对齐，...
* space-around; 容器内每个项目两边的间隔都相同
* space-between; 容器内两侧的项目和容器对齐，其他项目与项目之间的间隔相同

#### align-items 交叉轴上的对齐方式
```css
.box {
  justify-content: flex-start | center | flex-end | baseline | stretch;
}
```
* **flex-start**; 默认值， 交叉轴开始端对齐
* center; 居中对齐
* flex-end; 交叉轴结束端对齐
* baseline; 按项目中第一行文字为基线对齐
* **stretch**; 默认值，如果项目未设置高度或设为auto，将占满整个容器的高度

#### align-content 有多条轴线时的对齐方式
```css
.box {
  justify-content: flex-start | center | flex-end |space-between | space-around | stretch;
}
```
和justify-content与align-items的对齐方式类似

### 项目属性
容器内项目的属性有6个，当容器大小发生变化时，或者当所有项目的布局无法被满足时，应该如何进行调整。
* order; 排列顺序，整数值，值越小越靠前
* flex-grow; 当还有多余空间是，如何分配。number类，值越大，被分配的多余空间越大
* flex-shrink; 容器尺寸不足时，如何缩小。number类，值越大，被压缩的空间越大
* flex-basic; 原始空间大小。auto表示本身大小，也可以用number指定
* flex; 上面三者的简写。两个快捷值：auto（1 1 auto)表示按等比例缩放；none（0 0 auto）表示不进行任何缩放操作
* align-self; 独自对齐方式。可选项有：flex-start; center; flex-end; baseline; stretch;

