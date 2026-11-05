# Majdata Alpha 0.6.1 扩展语法介绍

本文面向已掌握 Simai 的使用者，适用版本： MajdataViewAlpha / MajdataEdit Alpha 0.6.1 

## 目录

- [一、阅读规则](#reading)
- [二、编辑与时间标记](#editor)
- [三、扩展音符与轨迹](#extensions)
- [四、音符控制命令](#notes)
- [五、显示控制命令](#display)
- [六、画面滤镜命令](#filters)
- [七、媒体控制命令](#media)
- [八、组合示例](#combined)
- [九、语法边界与参考资料](#reference)

<a id="reading"></a>

## 一、阅读规则

### 记号与参数

- 函数头里的中文是参数说明，写谱时替换为实际值。
- `A|B|C` 表示任选一个值，不输入竖线。
- 函数头里的 `[,参数]` 表示该逗号和参数可一起省略；音符时长中的 `[8:1]` 则是必须输入的方括号。
- 命令写成 `<名称*参数>`。名称不区分大小写。
- 命令放在所在槽位的音符之前。命令不占槽位；槽位中可以连续写多条命令。
- 时间参数写秒数或 `分音:个数`，例如 `0.5`、`8:1`、`16:3`。后者按该位置的 BPM 换算。
- `True`、`False`、`Instant` 只用于支持它们的命令；`NULL` 清除音符属性，`Default` 恢复显示设置。它们不是所有命令都可互换的通用值。

<a id="editor"></a>

## 二、编辑与时间标记

### 块注释：|* … *|

**举例**

```simai
(120){4}1,2,
|* 这里可以换行
1,2,<SV*2> 都属于注释
*|
3,4,
```

**介绍**

`|*` 到 `*|` 忽略一整块内容，可跨行包住音符和 Alpha 命令，且不推进时间。

**补充**

块注释不可嵌套，缺少 `*|` 会一直注释到正文结尾；独立音符流内也可使用。单行注释仍沿用 Simai 的 `||`，此处不另展开。

### 拍号：@分子/分母

**举例**

```simai
(120){4}
@3/4
1,2,3,
@7/8
{8}1,2,3,4,5,6,7,
```

**介绍**

修改波形图的小节拍号和对应显示。默认 4/4；分子、分母都是正整数。

**补充**

拍号标记独占一行，读取整行（一般来说带@的语法都会读取整行）；后面的音符或 `<命令>` 写到下一行。它不改变当前 BPM、分音、音符绝对时间或歌曲播放速度。`@3/4` 不能按 `3/4` 双压解释。

![拍号：@分子/分母 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/meter.gif)

### 独立音符流：@{分音}

**举例**

```simai
(120)
@{4}<COLOR*FF0000>1h,2h,3h,
{8}1,2,3,4,5,6,
```

**介绍**

行首 `@{分音}` 开启一条单行独立音符流，从主谱当前时间开始，按自己的分音前进，不推进主谱游标。

**补充**

放在要叠加的主谱行之前。同时间的音符会合并显示；各流可有自己的 Alpha 状态。末尾逗号同样不可省略。光标位于流内时可使用编辑器“合并音符流”。

![独立音符流：@{分音} 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/streams.gif)

### 多行独立音符流：@* … *@

**举例**

```simai
(120){8}
@*{4}<COLOR*00BBFF>1,2,
{8}3,4,5,6,
*@
1,2,3,4,5,6,7,8,
```

**介绍**

`@*` 和 `*@` 之间是一条可跨行的独立音符流，分音、BPM 和 Alpha 状态按流内顺序延续。

**补充**

结束标记是 `*@`。换行不会结束这条流。它从主谱当前时间开始，完成后主谱仍从原来的时间继续。

![多行独立音符流：@* … *@ 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/streams.gif)

### 编辑区分段背景色：@RRGGBB / @NULL

**举例**

```simai
@3A587A
(120){4}1,2,3,4,
@NULL
1,2,3,4,
```

**介绍**

给后续编辑文本区设置分段底色，`@NULL` 恢复当前主题背景。

**补充**

只改变编辑器底色，不是音符染色、PV 调色或画面滤镜。独占一行。

![编辑区分段背景色：@RRGGBB / @NULL 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/editor-color.gif)

### 录制范围：@start / @end

**举例**

```simai
(120){4},,,,
@start
1,2,3,4,
@end
5,6,7,8,
```

**介绍**

在当前主谱时间记录导出区段的开始与结束位置。

**补充**

两个标记独占一行，名字不区分大小写；它们本身不占槽位。标记用于编辑器的录制 / 导出范围，不替代音符时间和正文结束符 `E`。

<a id="extensions"></a>

## 三、扩展音符与轨迹

### 自转星形 Tap：$$

**举例**

```simai
1$$,2b$$,1$$~[1-5[1:1]],
```

**介绍**

`$$` 将 Tap 显示为持续自转的星形 Tap，本身不创建 Slide 轨迹。单个 `$` 则是不自转的星形 Tap，仅作对照。

**补充**

转速为400°每秒。可与 Break、图片继承或轨迹继承组合。轨迹继承中的 `1$$~[...]` 保留星形 Tap 的自转。`$$` 在原版 Majdata 中也有支持，这里保留为与 Alpha 继承及外观控制配合的补充用法。

![自转星形 Tap：$$ 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/star-tap.gif)

### 外键烟花扩展：f

**举例**

```simai
1f,1hf[8:1],1f-5[8:1],1df,
```

**介绍**

Alpha 将烟花效果扩展到 Tap、Hold 和 Slide 头，成功击打时播放烟花。Slide 的 `f` 写在起点后。

**补充**

不改变时长、速度或物量。Touch / TouchHold 的 `f` 沿用基础写法，不单独展开；Mine 被打成 Miss 时不额外触发烟花。

![外键烟花扩展：f 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/firework.gif)

### 非 C 区 TouchHold

**举例**

```simai
A1h[4:1],B1h[8:1],D2h[8:1],E3hf[8:1],
```

**介绍**

在 A、B、D、E Touch 区后添加 `h`，将该区音符写为 TouchHold。持续时间与中心 TouchHold 相同。

**补充**

区域字母后必须有 1–8 编号。它仍使用该 Touch 区判定；`D1h` 是 TouchHold，`1dh` 是 D 区键位 Hold，两者不是同一种音符。

![非 C 区 TouchHold 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/touchhold.gif)

### Break / EX Touch 与 TouchHold

**举例**

```simai
B1b,E3b,Chb[4:1],B1hb[8:1],
```

**介绍**

`b` 可用于 Touch 和 TouchHold，`h` 与 `b` 的顺序均可。

**补充**

保护套 Touch 可以读取但是没有任何作用。

![Break / EX Touch 与 TouchHold 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/touch-break.gif)

### d：D 区键位

**举例**

```simai
1d,4dh[8:1],1d-5[8:1],1-5d[8:1],1d-5d[8:1],
```

**介绍**

数字后的 `d` 将外圈键位移到相邻键之间的 D 区方向：1d 位于 8 与 1 之间，较 1 号方向偏转 22.5°。可用于 Tap、Hold 和 Slide 的起终点。

**补充**

`d` 必须跟在相应数字位置之后；起点和终点分别指定。1d 的设定为，击打内屏 D1 区或击打外键的 1 或 8 号键均可触发。D 区 Slide 使用对应几何轨迹与判定区。注意 `1d` 与 Touch `D1` 的显示 / 音符类型不同。

![d：D 区键位 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/d-zone.gif)

### m：Mine地雷

**举例**

```simai
1m,2hm[8:1],B1m,
1m-5[8:1],1-5m[8:1],1m-5m[8:1],
{4}1^4m[1:1],2,3,4,
```

**介绍**

`m` 将音符设为地雷。DJAuto 不会主动击打或占用一只手去处理 Mine；其他操作把它蹭中或把 Mine Slide 划完时判 Miss，未触发则按 Mine 的正常成功规则结束。

**补充**

`1m-5` 只地雷头，`1-5m` 只地雷轨迹与运动星，`1m-5m` 两者都地雷。在 Play 中，Mine Slide 判定只与最后一个区是否由玩家触发有关。Mine 不与其他音符组成 EACH：`1m/1` 中普通 1 仍为粉色。

![m：Mine地雷 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/mine-d.gif)

### rp / rq：反向侧绕圆弧

**举例**

```simai
1rp3[8:1],1rq7[8:1],
```

**介绍**

`rp`、`rq` 分别按 `pp`、`qq` 的反向绕行。

**补充**

暂无。

![rp / rq：反向侧绕圆弧 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/rprq.gif)

### TouchSlide：Touch星星

**举例**

```simai
A1-A3[8:1],A1<A3<A5[8:1],1d-E5[8:1],
A1VCE2[8:1],A1pE5[8:1],B1ppB5[8:1],
A1b-A2b[8:1],A1?-A2[8:1],A1!-A2[8:1],
```

**介绍**

起点或终点含 A / B / C / D / E Touch 位置时，按 TouchSlide 路径处理。另一端可接普通数字键或 D 区键。支持直线、圆弧、中心折线、显式转折及 p/q/pp/qq 等扩展路径。

**补充**

TouchSlide 沿用无头修饰，星星的绕行沿用对应的键位。连接 TouchSlide 目前只写整条总时长，不支持每段独立时长。判定分区由路径与触控区的经过关系决定。

![TouchSlide：Touch星星 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/touch-slide.gif)

### TouchSlide 多圈螺旋

**举例**

```simai
A1<<E5[8:1],A1<<<E5[8:1],A1>>>E5[8:1],E5>E5[8:1],
```

**介绍**

重复同向 `<` 或 `>`，在正常弧线之外增加整圈绕行，并在起终点半径之间形成连续螺旋。两个符号增加一圈，三个增加两圈。

**补充**

多圈是 Alpha 扩展，只用于 TouchSlide；不可用混合的 `<>` 代替同向多圈。起终点同方向的单个圆弧也可绕一整圈。

![TouchSlide 多圈螺旋 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/touch-slide-multi.gif)

### 大 P / Q：自定义绕行圆

**举例**

```simai
1P35[8:1],1Q95[8:1],1P0E5[8:1],
A1P9A5[8:1],1P5A8-B4[8:1],1dQ05d[8:1],
```

**介绍**

`起点P圆编号终点[时长]` 或 `起点Q圆编号终点[时长]` 指定绕行圆；P 逆时针，Q 顺时针。可用于普通 Slide、D 区和 TouchSlide。

**补充**

圆编号 0 为中央圆，1–8 为各方向侧边圆，9 为最外圆。例如 `1P35` 是起点 1、绕 3 号圆、终点 5。TouchSlide 的大 P/Q 同样属于 Alpha 扩展。没有 K 时 `A8` / `B4` 是 Touch 区，`1P5A8-B4` 表示绕圆到 A8 再直线到 B4。带 K 的 SlideCode 有另一套节点与连接规则。

![大 P / Q：自定义绕行圆 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/pq.gif)

### SlideCode：A / B / C / P / Q / K

**举例**

```simai
1A3B5K7[8:1],2B4K6[4:1],
1A3571P0K1[4:1],5Q9A1P98CQ49K5[8:1],
8P9K1[8:1],1Q8K5[8:1],
```

**适用表**

| 指令 | 参数 | 含义 |
| --- | --- | --- |
| 起始数字 | 1–8 | 起点外键 |
| `A` | 1–8，可连续 | 判定线上的几何节点 |
| `B` | 1–8，可连续 | 内侧几何交点，并非 Touch B 区中心 |
| `C` | 不带数字 | 中心几何节点 |
| `P` / `Q` | 0–9，可连续 | 逆 / 顺时针绕圆，以切线与前后连接 |
| `K` | 1–8，仅末尾一次 | 最终外键与整条路径的结束 |

**介绍**

从数字起点开始，用 A/B/C 几何节点及 P/Q 圆弧拼接路径，最后必须用 `K1`–`K8` 结束。末尾接 Slide 时长。

**补充**

同字母后可连续写参数：`A357` 依次到 A3、A5、A7；`P98` 依次经过 9、8 号圆。P 与 Q 不可直接互接，0 与 9 号圆不可直接互转；中间需有 A/B/C 节点。几何上无法作切线的连接仍不合法。判定区使用 MajdataPlay 原版采样阈值和分区转移表。

![SlideCode：A / B / C / P / Q / K 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/slidecode.gif)

### 轨迹继承：音符~[完整 Slide]

**举例**

```simai
1~[5-7[8:1]],1b~[5-7[8:1]],
1$$~[1-5[1:1]],
1~[C1-A5[8:1]],1~[2P35[8:1]],
```

**介绍**

让 `~[]` 前的音符外观沿括号内的完整 Slide 轨迹运动。载体从借用轨迹自己的起点出发，使用该轨迹的移动时长，在载体槽位立即开始移动。

**补充**

只绘制载体，不额外生成星星头、轨迹箭头或原位置的 Tap，载体与普通形态大小一致；载体不判定、不计物量与分数。普通 Tap 仍是普通 Tap 外观。Wifi 有三个运动星，不能用作单载体借用轨迹。图片与轨迹可叠加，借用完成后不再接另一条外部 Slide。

![轨迹继承：音符~[完整 Slide] 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/inherit-path.gif)

### Touch 距离继承：区域~[距离]

**举例**

```simai
E1~[4.8],B3~[1.5],A5~[4.8]b,
```

**介绍**

改变有方向 Touch 的绘制半径，方向仍由区域编号决定。使用与 SPAWN / DESTROY 相同的半径单位。

**补充**

距离必须大于 0 且不大于 10。只改显示位置，不移动判定区。参考半径：判定圈 4.8，B 区 2.3，E 区 3.0，A/D 区 4.1。C 区、TouchHold 和轨迹内部不使用此写法。

![Touch 距离继承：区域~[距离] 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/inherit-distance.gif)

### 图片继承：音符~[图片路径]

**举例**

```simai
1~[tap.png],1b~[break.png],
1h[8:1]~[hold.png],1$$~[star.png],A1~[touch.png],
1~[star.png]-5[8:1],1-5~[slide.png][8:1],
1~[tap.png]~[B1-B4[8:3]],
```

**适用表**

| 原音符 / 注解位置 | 替换对象 |
| --- | --- |
| 普通 Tap | Tap 皮肤 |
| Break Tap | Break 皮肤 |
| Hold | Hold 皮肤 |
| `$$` 或 Slide 起点 | Star 皮肤 |
| Touch | Touch 皮肤 |
| Slide 终点后 | Slide 轨迹皮肤 |

**介绍**

图片继承只替换对应音符皮肤，原音符的判定、物量和分数不变；普通 Tap 换成 tap.png 后，大小不变。若同时继承轨迹，则按轨迹载体的显示规则处理。

**补充**

PNG / JPG / JPEG 路径相对歌曲文件夹，可包含子目录。起点后的图片替换 Slide 头，终点后的图片替换轨迹；两者独立。普通 Tap 图片和 Tap 图片轨迹载体以普通 Tap 的基准尺寸显示，再应用 SIZE；星形载体保留自身旋转规则。

![图片继承：音符~[图片路径] 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/inherit-image.gif)

### X：噪域 BlockArea

**举例**

```simai
(120){4}
XD1[8:1],XE7[4:1],XB6[8:1],
XE1[1:1]/XC[1:1]/XE2[1:1],
XD1[384:1],XD1[1:0],XA1,
<COLOR*blockarea=00BBFF><SIZE*blockarea=(0.8,1.2)><ALPHA*blockarea=0.5>XD1[4:1],
```

**适用表**

| 命令 | 全局默认 | 显式控制 |
| --- | --- | --- |
| SV / HS | 包含噪域预警 | `blockarea=` |
| COLOR / COLORV | 不包含 | `blockarea=` |
| SIZE / SIZEV | 不包含 | `blockarea=` |
| ALPHA / ALPHAV | 不包含 | `blockarea=` |
| ANGLE / ANGLEV | 不支持噪域 | 无 |
| 画面滤镜 | 参与谱面画面处理 | 使用对应滤镜命令 |

**介绍**

`X` 后接完整触控区，按 Hold 写法给持续时间。区域先以暖红外框和柔和白光预警；到槽位时成为带边沿 Glitch、辉光、溶解和折射的活动噪域。真正相邻的块会合并外框，新增块沿共享边扩张，结束块向相邻块或自身中心缩回。

**补充**

预警出现时间与同流速 Touch 一致，受 SV / HS 影响；例如有效倍率 2 会缩短预警提前量。活动区间为 `[槽位时刻, 槽位时刻+时长)`：到起点立即禁用，到终点立即恢复，预警期不禁用。`[1:0]` 只有预警，完全不生成活动区；`[384:1]` 严格按真实短时长结束。不写时长也按零时长短噪域读取，仅预警。请尽量不要在禁用的A区对应的外键放置 note，这样会被认为是内无。缩放、颜色和透明度只改显示，不改原触控区和禁用时长。噪域不计物量、分数和占手；其结束时刻计入谱面持续时间。效果参考 Phira-Pro。

![X：噪域 BlockArea 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/blockarea.gif)

<a id="notes"></a>

## 四、音符控制命令

### 类型选择与优先级

| 类型键 | 对象 |
| --- | --- |
| `tap` | Tap |
| `hold` | Hold |
| `touch` / `touchhold` | Touch / TouchHold |
| `star` | 星形 Tap 与 Slide 头 |
| `slidestar` | 沿轨迹运动的星星；仅视觉类命令提供这个独立键 |
| `slide` | Slide 轨迹；SV 控制运动，HS 控制显现，视觉命令控制轨迹外观 |
| `each` | 符合 EACH 分类的对应音符或轨迹 |
| `break` | 对应绝赞音符或绝赞轨迹 |
| `mine` | 地雷；优先按其独立分类解析 |
| `blockarea` | 噪域 |

同一属性存在多个分类值时，通常按 `mine → break → each → 具体类型 → 全局值` 选择有效覆盖。分类的 `NULL` 清除该覆盖，不表示隐藏音符；再由其余适用值接管。全局 V 命令不会自动清空更具体的分类覆盖；需修改指定类别时直接写该类型。Mine 颜色是例外：只读 `mine=`，不借用普通音符和全局颜色。

Alpha 音符状态按音符流独立保存。

### 数值渐变与计时

函数头：

```text
(起始值,终止值,持续时间,函数[,幂次])
((起始X,起始Y),(终止X,终止Y),持续时间,函数[,幂次])
```

举例：

```simai
<SV*tap=(1,2,8:1,linear)>
<HS*(0.5,2,4:1,sineinout)>
<SIZE*tap=((1,1),(2,0.5),8:1,easeinout,3)>
<ALPHAV*touch=(0,1,8:1,easeout,2)>
<COLORV*(FF0000,00BBFF,8:1,linear)>
```

| 函数 | 变化方式 | 可选函数参数 |
| --- | --- | --- |
| `linear` | 线性，匀速 | 无第五参数 |
| `easein` | 幂函数，慢到快 | 幂次，默认 2 |
| `easeout` | 幂函数，快到慢 | 幂次，默认 2 |
| `easeinout` | 幂函数，两端慢、中间快 | 幂次，默认 2 |
| `sinein` | 正弦，慢到快 | 无第五参数 |
| `sineout` | 正弦，快到慢 | 无第五参数 |
| `sineinout` | 正弦，两端慢、中间快 | 无第五参数 |
| `expoin` | 指数，慢到快 | 无第五参数 |
| `expoout` | 指数，快到慢 | 无第五参数 |
| `expoinout` | 指数，两端慢、中间快 | 无第五参数 |
| `circin` | 圆弧，慢到快 | 无第五参数 |
| `circout` | 圆弧，快到慢 | 无第五参数 |
| `circinout` | 圆弧，两端慢、中间快 | 无第五参数 |
| `smoothstep` | 平滑 S 曲线 | 无第五参数 |
| `smootherstep` | 更平滑的 S 曲线 | 无第五参数 |
| `backin` | 回拉与超调，进入 | 无第五参数 |
| `backout` | 回拉与超调，退出 | 无第五参数 |
| `backinout` | 回拉与超调，进入与退出 | 无第五参数 |
| `elasticin` | 弹性振荡，进入 | 无第五参数 |
| `elasticout` | 弹性振荡，退出 | 无第五参数 |
| `elasticinout` | 弹性振荡，进入与退出 | 无第五参数 |
| `bouncein` | 弹跳，进入 | 无第五参数 |
| `bounceout` | 弹跳，退出 | 无第五参数 |
| `bounceinout` | 弹跳，进入与退出 | 无第五参数 |

ease 系列幂次范围为 0.1–100；2 / 3 / 4 / 5 对应二次 / 三次 / 四次 / 五次曲线。其他函数不填第五参数。持续时间不能为负；0 表示立即到终值，结束后保持终值。Back / Elastic 可超出起止值；颜色和透明度的结果仍限制在 0–1。

`SV` 从命令槽位计时并积分速度。带 V 的视觉命令从命令槽位计时，也影响在场音符。HS 及不带 V 的视觉渐变从每颗后续音符的出现时刻计时。SIZE 的固定 `(X,Y)` 与渐变的四 / 五参数形式分开读取。

数值单值可加括号，例如 `<SV*(2)>`。BOUNCE 只有往返时长，FAKE 是开关，SPAWNMODE 是枚举；这三种不使用起始值 / 终止值渐变。

![数值渐变与计时 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/transition.gif)

### SV — 真实滚动速度

**函数头**

```text
<SV*倍率|NULL>
<SV*类型=倍率|NULL,类型=倍率|NULL>
<SV*类型=(起始倍率,终止倍率,持续时间,函数[,幂次])>
```

**举例**

```simai
<SV*2>
<SV*slide=0.5,blockarea=2>
<SV*tap=(1,2,8:1,linear)>
<SV*tap=NULL>
<SV*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 否 | `slide=`（与轨迹共用） |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 是 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

有效倍率 1 是原速，2 是双速，0 暂停视觉滚动，负值向反方向运动。SV 按时间积分，因此可组合停顿、倒退与恢复。

**补充**

全局不改变 Slide 轨迹运动和其运动星进度；需要显式 `slide=`。轨迹在原定移动时长内积分：净积分为正时归一化到原终点时间，0 或负积分可停 / 倒退，但到标记结束时截断。`NULL` 恢复全局 1；`类型=NULL` 清除该分类覆盖。渐变从指令时刻开始，不从每颗音符出现时开始。

![SV — 真实滚动速度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/sv.gif)

### HS — 传统下落 / 显现速度

**函数头**

```text
<HS*倍率>
<HS*类型=倍率|NULL,类型=倍率|NULL>
<HS*类型=(起始倍率,终止倍率,持续时间,函数[,幂次])>
```

**举例**

```simai
<HS*2>
<HS*slide=0.5,blockarea=2>
<HS*tap=(0.5,2,4:1,easein,2)>
<HS*tap=NULL>
<HS*1>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 否 | `slide=`（与轨迹共用） |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 是 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

HS 的 `slide=` 控制轨迹与引导星的显现，不改变星星沿轨迹运动的时长。

**介绍**

控制后续音符的下落 / 出现倍率。全局包含噪域预警。`HS*slide` 只调轨迹显现，不改变轨迹移动时长。

**补充**

Slide 显现倍率小于 1 时可更早进入渐入阶段，完整出现仍以头部时刻为边界；很大倍率使显现接近瞬间。全局恢复原速写 `HS*1`；当前全局写法不接受 `HS*NULL`，分类可写 `类型=NULL`。渐变从每颗音符出现时开始。

![HS — 传统下落 / 显现速度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/hs.gif)

### SPAWN — 视觉出生半径

**函数头**

```text
<SPAWN*半径|NULL>
<SPAWN*类型=半径|NULL>
```

**举例**

```simai
<SPAWN*1.225>
<SPAWN*tap=-4.8,hold=0>
<SPAWN*tap=(0,4.8,8:1,linear)>
<SPAWN*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 否 | — |
| TouchHold | 否 | — |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | — |
| 沿轨迹运动的星 | 否 | — |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

Mine / EACH / Break 只对上述环形头或 Hold 生效，不把触控区或轨迹变成环形运动。

**介绍**

指定环形音符的视觉出生半径。默认 1.225，0 是中心，4.8 是本侧判定线，-4.8 是对侧判定线。

**补充**

半径不限于 ±4.8，可写任意有限数值。不会因为改变出生点而移动该音符的实际判定时间。`NULL` 恢复默认出生点；渐变从后续音符各自出现时计时。

![SPAWN — 视觉出生半径 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/spawn.gif)

### SPAWNMODE — 出生后的回退显示

**函数头**

```text
<SPAWNMODE*Rewind|Once|NULL>
<SPAWNMODE*类型=Rewind|Once|NULL>
```

**举例**

```simai
<SPAWNMODE*Rewind>
<SPAWNMODE*tap=Once,hold=Rewind>
<SPAWNMODE*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 否 | — |
| TouchHold | 否 | — |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | — |
| 沿轨迹运动的星 | 否 | — |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

Mine / EACH / Break 只对上述环形头或 Hold 生效，不把触控区或轨迹变成环形运动。

**介绍**

控制 SV 把音符拉回出生位置之前时的显示行为。Rewind 会重新缩小 / 隐藏；Once 在第一次越过出生点后保留已出生状态。

**补充**

默认 Rewind。Once 只改变是否重新隐藏，不停止坐标计算，也不改变判定。`NULL` 恢复默认；不使用数值渐变。

![SPAWNMODE — 出生后的回退显示 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/spawnmode.gif)

### DESTROY — 视觉终点半径

**函数头**

```text
<DESTROY*半径|NULL>
<DESTROY*类型=半径|NULL>
```

**举例**

```simai
<DESTROY*4.8>
<DESTROY*tap=0,hold=-4.8>
<DESTROY*tap=(4.8,0,8:1,linear)>
<DESTROY*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 否 | — |
| TouchHold | 否 | — |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | — |
| 沿轨迹运动的星 | 否 | — |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

Mine / EACH / Break 只对上述环形头或 Hold 生效，不把触控区或轨迹变成环形运动。

**介绍**

改变环形音符运动到的视觉终点。默认 4.8。与 SPAWN 组合可让音符向内、向外或穿过中心运动。

**补充**

保留所写的有限半径，不限制在判定圈内。视觉终点不改变判定时刻和输入位置。`NULL` 恢复 4.8；渐变从音符出现时开始。

![DESTROY — 视觉终点半径 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/destroy.gif)

### BOUNCE — 判定线往返运动

**函数头**

```text
<BOUNCE*往返时长|NULL|False>
<BOUNCE*类型=往返时长|NULL|False>
```

**举例**

```simai
<BOUNCE*8:1>
<BOUNCE*tap=16:1,hold=4:1>
<BOUNCE*False>
<BOUNCE*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 否 | — |
| TouchHold | 否 | — |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | — |
| 沿轨迹运动的星 | 否 | — |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

Mine / EACH / Break 只对上述环形头或 Hold 生效，不把触控区或轨迹变成环形运动。

**介绍**

让后续环形音符在 DESTROY 与 SPAWN 之间完成往返运动。参数表示完整往返时长，受 SV 运动控制，SV 为 0 时停止。

**补充**

时长必须大于 0，写秒数或分音时长。`NULL` / `False` 取消往返。配合 SPAWNMODE 控制倒退隐藏。Hold 长度仍按时长和实际运动计算；BOUNCE 没有起始值 / 终止值渐变参数。

![BOUNCE — 判定线往返运动 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/bounce.gif)

### FAKE — 仅显示音符

**函数头**

```text
<FAKE*True|False|1|0>
<FAKE*类型=True|False|1|0>
```

**举例**

```simai
<FAKE*True>1/2,
<FAKE*tap=False,slide=True>1-5[8:1],
<FAKE*False>1,
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 是 | `slide=` |
| 沿轨迹运动的星 | 是 | `slide=`（与轨迹共用） |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

FAKE 的 `slide=` 同时决定其轨迹 / 运动星的显示用途；噪域本身不判定，无需 FAKE。

**介绍**

将当前流后续音符改成只用于显示的音符。它们不进入判定、物量、分数，不触发击打特效、判定文字或打击音。

**补充**

`True` 开启、`False` 关闭，也接受 1 / 0。头与轨迹可按类型分别控制；不是全局播放模式。轨迹继承载体自身已经是显示用途，不需要再加 FAKE。

![FAKE — 仅显示音符 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/fake.gif)

### COLOR — 后续音符颜色

**函数头**

```text
<COLOR*RRGGBB|NULL>
<COLOR*类型=RRGGBB|NULL,类型=RRGGBB|NULL>
<COLOR*类型=(起始RGB,终止RGB,持续时间,函数[,幂次])>
```

**举例**

```simai
<COLOR*00BBFF>
<COLOR*star=FF77AA,slidestar=FFFFFF,slide=66DDFF>
<COLOR*mine=00BBFF,blockarea=FF6666>
<COLOR*tap=(FF0000,00BBFF,8:1,linear)>
<COLOR*mine=NULL>
<COLOR*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 是 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 否 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

使用六位 RGB 设置音符颜色。由后续音符所在槽位选择颜色；渐变从音符出现时开始。

**补充**

全局默认不染 Mine 和噪域；分别写 `mine=`、`blockarea=`。`mine=NULL` 恢复地雷原有灰色，其他 `NULL` 清除对应颜色覆盖。`star` 是星形头，`slidestar` 是运动星，`slide` 是轨迹。RGB 渐变按三个通道分别插值，从每颗音符出现时计时。

![COLOR — 后续音符颜色 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/color.gif)

### COLORV — 在场音符颜色

**函数头**

```text
<COLORV*RRGGBB|NULL>
<COLORV*类型=RRGGBB|NULL,类型=RRGGBB|NULL>
<COLORV*类型=(起始RGB,终止RGB,持续时间,函数[,幂次])>
```

**举例**

```simai
<COLORV*00BBFF>
<COLORV*star=FF77AA,slidestar=FFFFFF,slide=66DDFF>
<COLORV*mine=00BBFF,blockarea=FF6666>
<COLORV*tap=(FF0000,00BBFF,8:1,linear)>
<COLORV*mine=NULL>
<COLORV*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 是 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 否 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

使用六位 RGB 设置音符颜色。从指令槽位开始作用于在场音符和后续音符。

**补充**

全局默认不染 Mine 和噪域；分别写 `mine=`、`blockarea=`。`mine=NULL` 恢复地雷原有灰色，其他 `NULL` 清除对应颜色覆盖。`star` 是星形头，`slidestar` 是运动星，`slide` 是轨迹。RGB 渐变按三个通道分别插值，从命令所在槽位计时。

![COLORV — 在场音符颜色 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/colorv.gif)

### SIZE — 后续音符尺寸

**函数头**

```text
<SIZE*倍率|NULL>
<SIZE*(X倍率,Y倍率)>
<SIZE*类型=倍率|NULL>
<SIZE*类型=(X倍率,Y倍率)>
<SIZE*类型=((起始X,起始Y),(终止X,终止Y),持续时间,函数[,幂次])>
```

**举例**

```simai
<SIZE*1.2>
<SIZE*(1.2,0.8)>
<SIZE*slide=1.25,slidestar=0.8,blockarea=(0.8,1.2)>
<SIZE*tap=((1,1),(2,0.5),8:1,easeinout,3)>
<SIZE*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

单值等比缩放；`(X,Y)` 分别控制贴图局部宽高，1 为原尺寸。对后续音符选择尺寸。

**补充**

全局不缩放 Slide 轨迹和噪域，需要 `slide=`、`blockarea=`。运动星可用 `slidestar=` 单独缩放。`NULL` 清除覆盖；数值渐变从每颗音符出现时开始。隐藏音符使用 ALPHA=0，不以 SIZE=0 代替。

![SIZE — 后续音符尺寸 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/size.gif)

### SIZEV — 在场音符尺寸

**函数头**

```text
<SIZEV*倍率|NULL>
<SIZEV*(X倍率,Y倍率)>
<SIZEV*类型=倍率|NULL>
<SIZEV*类型=(X倍率,Y倍率)>
<SIZEV*类型=((起始X,起始Y),(终止X,终止Y),持续时间,函数[,幂次])>
```

**举例**

```simai
<SIZEV*1.2>
<SIZEV*(1.2,0.8)>
<SIZEV*slide=1.25,slidestar=0.8,blockarea=(0.8,1.2)>
<SIZEV*tap=((1,1),(2,0.5),8:1,easeinout,3)>
<SIZEV*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

单值等比缩放；`(X,Y)` 分别控制贴图局部宽高，1 为原尺寸。从槽位起更新在场音符。

**补充**

全局不缩放 Slide 轨迹和噪域，需要 `slide=`、`blockarea=`。运动星可用 `slidestar=` 单独缩放。`NULL` 清除覆盖；数值渐变从命令槽位开始。隐藏音符使用 ALPHA=0，不以 SIZE=0 代替。

![SIZEV — 在场音符尺寸 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/sizev.gif)

### ALPHA — 后续音符不透明度

**函数头**

```text
<ALPHA*不透明度|NULL>
<ALPHA*类型=不透明度|NULL>
<ALPHA*类型=(起始不透明度,终止不透明度,持续时间,函数[,幂次])>
```

**举例**

```simai
<ALPHA*0.5>
<ALPHA*star=0.4,slidestar=0.6,slide=0.8>
<ALPHA*blockarea=0.7>
<ALPHA*touch=(0,1,8:1,easeout,2)>
<ALPHA*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 是 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

0 为完全透明，1 为完全不透明。对后续音符设置显示透明度。

**补充**

全局包含 Mine、Slide 轨迹和运动星，但不包含噪域；噪域写 `blockarea=`。Touch 同位置重叠的白框跟随其不透明度。隐藏后判定仍存在；需要不判定用 FAKE。`NULL` 恢复未覆盖状态，渐变从每颗音符出现时开始。

![ALPHA — 后续音符不透明度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/alpha.gif)

### ALPHAV — 在场音符不透明度

**函数头**

```text
<ALPHAV*不透明度|NULL>
<ALPHAV*类型=不透明度|NULL>
<ALPHAV*类型=(起始不透明度,终止不透明度,持续时间,函数[,幂次])>
```

**举例**

```simai
<ALPHAV*0.5>
<ALPHAV*star=0.4,slidestar=0.6,slide=0.8>
<ALPHAV*blockarea=0.7>
<ALPHAV*touch=(0,1,8:1,easeout,2)>
<ALPHAV*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 是 | `slide=` |
| 沿轨迹运动的星 | 是 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | `blockarea=` |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

0 为完全透明，1 为完全不透明。从指令槽位更新在场音符。

**补充**

全局包含 Mine、Slide 轨迹和运动星，但不包含噪域；噪域写 `blockarea=`。Touch 同位置重叠的白框跟随其不透明度。隐藏后判定仍存在；需要不判定用 FAKE。`NULL` 恢复未覆盖状态，渐变从命令时刻开始。

![ALPHAV — 在场音符不透明度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/alphav.gif)

### ANGLE — 后续音符贴图朝向

**函数头**

```text
<ANGLE*角度|NULL>
<ANGLE*类型=角度|NULL>
<ANGLE*类型=(起始角度,终止角度,持续时间,函数[,幂次])>
```

**举例**

```simai
<ANGLE*30>
<ANGLE*tap=45,hold=-30,slidestar=90>
<ANGLE*tap=(0,90,8:1,linear)>
<ANGLE*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 否 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

绕各自贴图中心旋转指定角度，单位为度，允许正负。音符位置、运动路径和判定区不跟着绕谱面圆心移动。

**补充**

全局不影响 Slide 轨迹和运动星；它们可显式写 `slide=`、`slidestar=`。噪域完全不属于 ANGLE 的适用类型。0 / NULL 恢复未附加旋转。渐变从后续每颗音符出现时开始。

![ANGLE — 后续音符贴图朝向 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/angle.gif)

### ANGLEV — 在场音符贴图朝向

**函数头**

```text
<ANGLEV*角度|NULL>
<ANGLEV*类型=角度|NULL>
<ANGLEV*类型=(起始角度,终止角度,持续时间,函数[,幂次])>
```

**举例**

```simai
<ANGLEV*30>
<ANGLEV*tap=45,hold=-30,slidestar=90>
<ANGLEV*tap=(0,90,8:1,linear)>
<ANGLEV*NULL>
```

**适用表**

| 对象 / 分类 | 不指定类型的全局命令 | 分类控制写法 |
| --- | --- | --- |
| 普通 / D 区 Tap | 是 | `tap=` |
| 普通 / D 区 Hold | 是 | `hold=` |
| Touch | 是 | `touch=` |
| TouchHold | 是 | `touchhold=` |
| 星形 Tap / Slide 头 | 是 | `star=` |
| Slide / Wifi / TouchSlide 轨迹 | 否 | `slide=` |
| 沿轨迹运动的星 | 否 | `slidestar=` |
| Mine（本命令支持的音符部分） | 是 | `mine=` |
| 噪域 | 否 | — |
| EACH 分类 | 是 | `each=` |
| Break 分类 | 是 | `break=` |

**介绍**

绕各自贴图中心旋转指定角度，单位为度，允许正负。音符位置、运动路径和判定区不跟着绕谱面圆心移动。

**补充**

全局不影响 Slide 轨迹和运动星；它们可显式写 `slide=`、`slidestar=`。噪域完全不属于 ANGLE 的适用类型。0 / NULL 恢复未附加旋转。渐变从命令槽位开始。

![ANGLEV — 在场音符贴图朝向 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/anglev.gif)

<a id="display"></a>

## 五、显示控制命令

### JLINE — 判定线颜色

**函数头**

```text
<JLINE*RRGGBB|RRGGBBAA|NULL>
<JLINE*(RRGGBB|RRGGBBAA|NULL[,过渡时间])>
```

**举例**

```simai
<JLINE*(00BBFF,8:1)>
<JLINE*(FFCC0080,0.5)>
<JLINE*NULL>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 判定线的颜色 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | NULL：皮肤颜色 |

**介绍**

设置判定线颜色。支持六位 RGB，也能读取八位 RRGGBBAA 颜色文本。

**补充**

过渡时间可省略，省略立即改变。`NULL` 恢复皮肤原色；颜色可带前导 `#`。当前显示层统一由 JUDGELINE 控制透明度，八位输入的 AA 不独立控制判定线显隐；显示 / 隐藏与样式选择使用 JUDGELINE。

![JLINE — 判定线颜色 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/jline.gif)

### TEXT — 字幕

**函数头**

```text
<TEXT*("内容"[,持续时间][,x][,y][,字号][,字体][,index][,Fade|Typewriter][,过渡时间][,RRGGBB])>
<TEXT*("内容"[,持续时间],x=值,y=值,size=字号,font=字体,index=编号,style=Fade|Typewriter,transition=时间,color=RRGGBB)>
```

**举例**

```simai
<TEXT*("副歌开始",2:1,0.2,0.3,44,Allerta,0,Fade,0.3,00BBFF)>
<TEXT*("逐字字幕",,0.2,,44,Allerta,1,Typewriter,1)>
<TEXT*("文件字体",2,x=0.1,y=0.2,size=40,font=MyFont.otf,index=2,style=Fade,transition=0.3,color=FF8800)>
<TEXT*("第一行
第二行
第三行",2,index=3)>
<TEXT*("",index=1)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 指定 index 的字幕层 |
| 持续时间 | 秒数或分音时长；省略则保留 |
| 字体 | 字体别名或 TTF / OTF / TTC 文件路径 |
| 不同 index | 可以同时显示，不互相替换 |
| 同一 index | 后写字幕接管该索引 |

**介绍**

添加带独立索引的屏幕字幕。使用位置参数时按函数头顺序填写，中间省略项保留空逗号；也可在持续时间后使用命名参数。双引号内可以直接换行。

**补充**

持续时间省略时保留到同 index 的下一条字幕；空字符串可清空该 index。默认 index 0、颜色 FFFFFF、样式 Fade，字号未指定时为 32，位置未指定时在左上侧。x / y 是相对画面的水平 / 竖直偏移（0–1，向右 / 向下增加）；实现会保留约 28 / 22 像素边距。字号范围 8–200。Fade 的 transition 是渐入时间；Typewriter 的 transition 是全部文字显示完的时间。可省略 transition，省略则立即显示。内容中的逗号保留在双引号内；内容需要双引号时写 `\"`。多行内容直接在双引号内换行。

#### TEXT 字体补充

- 字体文件集中放在程序根目录的 `Fonts`，可以自行增加、删除和替换。Edit / View 设置每次打开时重新扫描，列表名称不带扩展名。
- TEXT 的文件路径要保留 `.ttf`、`.otf` 或 `.ttc`，例如 `font=MyFont.otf`、`font=Chinese/MyFont.ttf`，都可相对 Fonts 读取。
- 与歌曲一起携带的相对字体文件会优先在歌曲文件夹中查找，再查 Fonts；也接受本机绝对路径。需要分享谱面时使用可一起分发的相对路径。
- 字体别名包括 `Default`、`CascadiaMono`、`CascadiaCode`、`MicrosoftYaHei`（`YaHei`）、`NotoSansSC`、`SimSun`、`DengXian`、`NotoSerifSC`、`GlobalMonospace`、`Aileron`、`Allerta`。可用字体仍取决于实际安装或打包资源。

![TEXT — 字幕 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/text.gif)

### JUDGELINE — 判定线样式与显隐

**函数头**

```text
<JUDGELINE*(0|False|1|2|3|Default[,过渡时间])>
<JUDGELINE*样式编号>
```

**举例**

```simai
<JUDGELINE*(3,8:1)>
<JUDGELINE*(False,0.2)>
<JUDGELINE*(Default)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 判定线显示样式，不改输入区域 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：设置中的样式 |

**介绍**

按样式编号切换判定线：0 或 False 关闭，1 默认，2 判定区，3 Magical。

**补充**

过渡时间可省略。`Default` 恢复用户设置中的样式。4–65535 是预留编号，当前未实现的编号按默认样式显示，不代表已经增加了一种样式。判定区属于样式 2，当前不提供独立 JUDGEAREA 命令。

![JUDGELINE — 判定线样式与显隐 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/judgeline.gif)

### JUDGELINEEXPAND — 展开附加判定线

**函数头**

```text
<JUDGELINEEXPAND*(True[,过渡时间][,1|-1|CW|CCW])>
<JUDGELINEEXPAND*(False)>
<JUDGELINEEXPAND*(过渡时间,1|-1|CW|CCW)>
```

**举例**

```simai
<JUDGELINEEXPAND*(True,8:1,CW)>
<JUDGELINEEXPAND*(True,0.5,-1)>
<JUDGELINEEXPAND*(False)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 附加白色判定线 |
| 目标 | 与原位置相差 22.5° |
| 输入区域 | 不移动、不扩大 |
| False | 仅移除附加线 |

**介绍**

在原判定线之外增加一条白色原版判定线，从原位置旋转到相差 22.5° 的位置，用于对齐 1d–8d。

**补充**

True 开启，False 立即移除附加白线；不移除原线。开启时过渡时间默认 0，方向默认 1 / CW（顺时针），-1 / CCW 为逆时针。关闭形式不再填写时间和方向，也不使用 Instant。

![JUDGELINEEXPAND — 展开附加判定线 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/judgelineexpand.gif)

### SHOWJUDGETEXT — 判定文字

**函数头**

```text
<SHOWJUDGETEXT*(True|False|Default[,过渡时间])>
```

**举例**

```simai
<SHOWJUDGETEXT*(True,8:1)>
<SHOWJUDGETEXT*(False,0.2)>
<SHOWJUDGETEXT*(Default)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | Critical Perfect 等判定文字 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：用户设置 |

**介绍**

True 显示，False 隐藏Critical Perfect 等判定文字。

**补充**

过渡时间可省略，省略立即切换；`Default` 恢复用户设置中的开关。这类显示命令没有 Instant 形式。隐藏文字不改变实际计分。

![SHOWJUDGETEXT — 判定文字 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/showjudgetext.gif)

### SHOWJUDGEINFO — 判定统计

**函数头**

```text
<SHOWJUDGEINFO*(True|False|Default[,过渡时间])>
```

**举例**

```simai
<SHOWJUDGEINFO*(True,8:1)>
<SHOWJUDGEINFO*(False,0.2)>
<SHOWJUDGEINFO*(Default)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 左侧判定数量统计 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：用户设置 |

**介绍**

True 显示，False 隐藏左侧判定数量统计。

**补充**

过渡时间可省略，省略立即切换；`Default` 恢复用户设置中的开关。这类显示命令没有 Instant 形式。隐藏文字不改变实际计分。

![SHOWJUDGEINFO — 判定统计 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/showjudgeinfo.gif)

### SHOWCOMBOINFO — 右侧信息

**函数头**

```text
<SHOWCOMBOINFO*(True|False|Default[,过渡时间])>
```

**举例**

```simai
<SHOWCOMBOINFO*(True,8:1)>
<SHOWCOMBOINFO*(False,0.2)>
<SHOWCOMBOINFO*(Default)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 右侧 Combo / 达成率等信息 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：用户设置 |

**介绍**

True 显示，False 隐藏右侧 Combo / 达成率等信息。

**补充**

过渡时间可省略，省略立即切换；`Default` 恢复用户设置中的开关。这类显示命令没有 Instant 形式。隐藏文字不改变实际计分。

![SHOWCOMBOINFO — 右侧信息 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/showcomboinfo.gif)

### COMBODISPLAY — 中央显示数据

**函数头**

```text
<COMBODISPLAY*(模式名称|模式编号|Default[,过渡时间])>
```

**举例**

```simai
<COMBODISPLAY*(Combo,8:1)>
<COMBODISPLAY*(DxScore)>
<COMBODISPLAY*(None)>
<COMBODISPLAY*(Default)>
```

**适用表**

| 编号 | 模式与同义名称 | 含义 |
| --- | --- | --- |
| 0 | None / Off | 隐藏 |
| 1 | Combo | 连击数 |
| 2 | Score / ScoreClassic | 标准分数 |
| 3 | ACC / Achievement / AchievementClassic | 标准达成率 |
| 4 | ACCDown / AchievementDownClassic | 标准达成率倒扣 |
| 11 | DXACC / AchievementDeluxe | DX 达成率 |
| 12 | DXACCDown / AchievementDownDeluxe | DX 达成率倒扣 |
| 13 | DXScore / ScoreDeluxe | DX 分数 |
| 101 | CScore / CScoreDeDX / CScoreDeDeluxe | DeDX 正向分数 |
| 102 | CScoreDeDXDown / CScoreDownDeDeluxe | DeDX 倒扣分数 |

**介绍**

选择谱面中央显示的数据类型。None 隐藏，Default 恢复设置中的模式。

**补充**

模式选择本身是离散切换；可写时间参数，但不会在两种统计公式之间插值。模式名不区分大小写，也可使用表中的编号。

![COMBODISPLAY — 中央显示数据 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/combodisplay.gif)

### INNERBRIGHTNESS — 内圈亮度

**函数头**

```text
<INNERBRIGHTNESS*(遮暗值|Default[,过渡时间])>
```

**举例**

```simai
<INNERBRIGHTNESS*(0.5,8:1)>
<INNERBRIGHTNESS*(0)>
<INNERBRIGHTNESS*(Default,0.2)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 谱面内圈背景 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：用户设置 |

**介绍**

参数实际表示遮暗程度：0 全亮，1 最暗；不是越大越亮。

**补充**

显示时将数值限制在 0–1。过渡时间可省略，省略立即切换；`Default` 回到设置中的亮度。该命令不等同于作用整个画面的 BRIGHTNESS 滤镜。

![INNERBRIGHTNESS — 内圈亮度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/innerbrightness.gif)

### OUTERBRIGHTNESS — 外圈亮度

**函数头**

```text
<OUTERBRIGHTNESS*(遮暗值|Default[,过渡时间])>
```

**举例**

```simai
<OUTERBRIGHTNESS*(0.5,8:1)>
<OUTERBRIGHTNESS*(0)>
<OUTERBRIGHTNESS*(Default,0.2)>
```

**适用表**

| 项目 | 行为 |
| --- | --- |
| 作用对象 | 谱面外圈背景 |
| 省略过渡时间 | 立即切换 |
| 恢复值 | Default：用户设置 |

**介绍**

参数实际表示遮暗程度：0 全亮，1 最暗；不是越大越亮。

**补充**

显示时将数值限制在 0–1。过渡时间可省略，省略立即切换；`Default` 回到设置中的亮度。该命令不等同于作用整个画面的 BRIGHTNESS 滤镜。

![OUTERBRIGHTNESS — 外圈亮度 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/outerbrightness.gif)

<a id="filters"></a>

## 六、画面滤镜

### 状态、过渡与包络

以下每条滤镜都有完整函数头；选择 False 时不再填写强度、角度等开启参数。

| 形式 | 时间参数的意义 | 生效过程 |
| --- | --- | --- |
| `True,效果参数[,过渡时间]` | 可省略的过渡时间 | 从当前值变到目标，保持到下一条状态命令 |
| `False[,过渡时间]` | 可省略的关闭时间 | 回到无该滤镜状态 |
| `Instant,效果参数,持续时间` | 必填的持续时间 | 立即开启，持续指定时长后结束 |
| `持续时间,效果参数` | 整个效果时长 | 自动进入、退出的脉冲 |
| `渐入时间,保持时间,渐出时间,效果参数` | 三段包络 | 指定进入、保持、退出过程 |

省略过渡时间表示立即改变；`8:1` 等时间按命令处 BPM 换算。Instant 不是“省略持续时间的 True”。False 关闭持续状态，不提前取消已经触发且尚未结束的 Instant / 包络；这些效果按各自持续时间结束。

滤镜不移动实际判定区，也不改变音符判定时间。画面变换与贴图 ANGLE 的旋转中心不同。多种滤镜可叠加；同一种滤镜重叠时按其状态轨及脉冲强度选择，不能当作简单强度相加。True 常用于持续状态，Instant / 包络适合单次效果。

下文“谱面画面”包括其渲染的背景、音符与噪域；滤镜命令不使用 `tap=`、`mine=` 等音符类型键。MOVE / ROTATE / ZOOM 只改变展示，输入坐标仍按原谱面。

### GAUSSIAN — 高斯模糊

**函数头**

```text
<GAUSSIAN*(True,强度[,过渡时间])>
<GAUSSIAN*(False[,过渡时间])>
<GAUSSIAN*(Instant,强度,持续时间)>
<GAUSSIAN*(持续时间,强度)>
<GAUSSIAN*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<GAUSSIAN*(True,0.6,8:1)>
<GAUSSIAN*(False,0.2)>
<GAUSSIAN*(Instant,0.6,8:1)>
<GAUSSIAN*(0.1,0.3,0.1,0.6)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

对画面作高斯模糊，强度越大越模糊。

**补充**

0 为无模糊，非负值逐渐增强。多个需要额外采样的滤镜同时开启时，渲染负载会增加。 过渡时间省略时立即改变；Instant 的持续时间必填。

![GAUSSIAN — 高斯模糊 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/gaussian.gif)

### NEON — 霓虹与 RGB 分离

**函数头**

```text
<NEON*(True,强度[,过渡时间])>
<NEON*(False[,过渡时间])>
<NEON*(Instant,强度,持续时间)>
<NEON*(持续时间,强度)>
<NEON*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<NEON*(True,0.7,8:1)>
<NEON*(False,0.2)>
<NEON*(Instant,0.7,8:1)>
<NEON*(0.1,0.3,0.1,0.7)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将明亮边沿分离成带红绿蓝错位的发光效果。

**补充**

它同时含彩色边沿分离；只需要高亮泛光可使用 BLOOM。0 关闭可见强度。 过渡时间省略时立即改变；Instant 的持续时间必填。

![NEON — 霓虹与 RGB 分离 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/neon.gif)

### TRAIL — 残影

**函数头**

```text
<TRAIL*(True,强度[,过渡时间])>
<TRAIL*(False[,过渡时间])>
<TRAIL*(Instant,强度,持续时间)>
<TRAIL*(持续时间,强度)>
<TRAIL*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<TRAIL*(True,0.55,8:1)>
<TRAIL*(False,0.2)>
<TRAIL*(Instant,0.55,8:1)>
<TRAIL*(0.1,0.3,0.1,0.55)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

混合之前的画面帧，留下运动拖尾。

**补充**

0 无残影，1 强残影。它依赖画面历史，观感会随音符运动而变化。 过渡时间省略时立即改变；Instant 的持续时间必填。

![TRAIL — 残影 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/trail.gif)

### FADE — 淡黑

**函数头**

```text
<FADE*(True,强度[,过渡时间])>
<FADE*(False[,过渡时间])>
<FADE*(Instant,强度,持续时间)>
<FADE*(持续时间,强度)>
<FADE*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<FADE*(True,0.8,8:1)>
<FADE*(False,0.2)>
<FADE*(Instant,0.8,8:1)>
<FADE*(0.1,0.3,0.1,0.8)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

向黑色覆盖画面。

**补充**

0 原画，1 全黑。与 FLASH 共用同一覆盖效果轨，FADE 写入负向覆盖；两者不要理解为互不相干的两个乘法层。 过渡时间省略时立即改变；Instant 的持续时间必填。

![FADE — 淡黑 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/fade.gif)

### FLASH — 闪白

**函数头**

```text
<FLASH*(True,强度[,过渡时间])>
<FLASH*(False[,过渡时间])>
<FLASH*(Instant,强度,持续时间)>
<FLASH*(持续时间,强度)>
<FLASH*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<FLASH*(True,0.8,8:1)>
<FLASH*(False,0.2)>
<FLASH*(Instant,0.8,8:1)>
<FLASH*(0.1,0.3,0.1,0.8)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

向白色覆盖画面。

**补充**

0 原画，1 全白。与 FADE 共用覆盖轨；任意颜色覆盖使用 TINT。 过渡时间省略时立即改变；Instant 的持续时间必填。

![FLASH — 闪白 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/flash.gif)

### BRIGHTNESS — 画面增亮

**函数头**

```text
<BRIGHTNESS*(True,强度[,过渡时间])>
<BRIGHTNESS*(False[,过渡时间])>
<BRIGHTNESS*(Instant,强度,持续时间)>
<BRIGHTNESS*(持续时间,强度)>
<BRIGHTNESS*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<BRIGHTNESS*(True,0.4,8:1)>
<BRIGHTNESS*(False,0.2)>
<BRIGHTNESS*(Instant,0.4,8:1)>
<BRIGHTNESS*(0.1,0.3,0.1,0.4)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

整体提高渲染画面的亮度。

**补充**

0 原亮度，正值增亮；它不是内外背景的遮暗设置。淡黑使用 FADE 或黑色 TINT。 过渡时间省略时立即改变；Instant 的持续时间必填。

![BRIGHTNESS — 画面增亮 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/brightness.gif)

### SATURATION — 去饱和

**函数头**

```text
<SATURATION*(True,强度[,过渡时间])>
<SATURATION*(False[,过渡时间])>
<SATURATION*(Instant,强度,持续时间)>
<SATURATION*(持续时间,强度)>
<SATURATION*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<SATURATION*(True,0.8,8:1)>
<SATURATION*(False,0.2)>
<SATURATION*(Instant,0.8,8:1)>
<SATURATION*(0.1,0.3,0.1,0.8)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将画面逐渐变为灰度。

**补充**

0 保留原色，1 完全灰度；该参数是去饱和强度，不是普通软件中“1 表示原饱和度”的倍率。 过渡时间省略时立即改变；Instant 的持续时间必填。

![SATURATION — 去饱和 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/saturation.gif)

### CONTRAST — 对比度增强

**函数头**

```text
<CONTRAST*(True,强度[,过渡时间])>
<CONTRAST*(False[,过渡时间])>
<CONTRAST*(Instant,强度,持续时间)>
<CONTRAST*(持续时间,强度)>
<CONTRAST*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<CONTRAST*(True,0.6,8:1)>
<CONTRAST*(False,0.2)>
<CONTRAST*(Instant,0.6,8:1)>
<CONTRAST*(0.1,0.3,0.1,0.6)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

拉开亮暗差异。

**补充**

0 原对比度，正值增加对比；高值可能损失亮部和暗部细节。 过渡时间省略时立即改变；Instant 的持续时间必填。

![CONTRAST — 对比度增强 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/contrast.gif)

### RAINBOW — 流动彩虹

**函数头**

```text
<RAINBOW*(True,强度[,过渡时间])>
<RAINBOW*(False[,过渡时间])>
<RAINBOW*(Instant,强度,持续时间)>
<RAINBOW*(持续时间,强度)>
<RAINBOW*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<RAINBOW*(True,0.5,8:1)>
<RAINBOW*(False,0.2)>
<RAINBOW*(Instant,0.5,8:1)>
<RAINBOW*(0.1,0.3,0.1,0.5)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

按位置与时间叠加循环色相的彩虹色调。

**补充**

0 不叠加，1 为完整彩虹混合强度；固定色相旋转使用 HUE。 过渡时间省略时立即改变；Instant 的持续时间必填。

![RAINBOW — 流动彩虹 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/rainbow.gif)

### GLITCH — 故障位移

**函数头**

```text
<GLITCH*(True,强度[,过渡时间])>
<GLITCH*(False[,过渡时间])>
<GLITCH*(Instant,强度,持续时间)>
<GLITCH*(持续时间,强度)>
<GLITCH*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<GLITCH*(True,0.5,8:1)>
<GLITCH*(False,0.2)>
<GLITCH*(Instant,0.5,8:1)>
<GLITCH*(0.1,0.3,0.1,0.5)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

产生条带错位与故障扰动。

**补充**

有效显示强度为 0–1；0 原画。它作用整个谱面画面，不创建噪域或禁用输入。 过渡时间省略时立即改变；Instant 的持续时间必填。

![GLITCH — 故障位移 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/glitch.gif)

### TVNOISE — 电视噪声

**函数头**

```text
<TVNOISE*(True,强度[,过渡时间])>
<TVNOISE*(False[,过渡时间])>
<TVNOISE*(Instant,强度,持续时间)>
<TVNOISE*(持续时间,强度)>
<TVNOISE*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<TVNOISE*(True,0.5,8:1)>
<TVNOISE*(False,0.2)>
<TVNOISE*(Instant,0.5,8:1)>
<TVNOISE*(0.1,0.3,0.1,0.5)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

加入移动扫描线、条带闪动和电视噪声。

**补充**

有效显示强度为 0–1；与 GLITCH 的位移部分可以组合。 过渡时间省略时立即改变；Instant 的持续时间必填。

![TVNOISE — 电视噪声 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/tvnoise.gif)

### HUE — 色相旋转

**函数头**

```text
<HUE*(True,角度[,过渡时间])>
<HUE*(False[,过渡时间])>
<HUE*(Instant,角度,持续时间)>
<HUE*(持续时间,角度)>
<HUE*(渐入时间,保持时间,渐出时间,角度)>
```

**举例**

```simai
<HUE*(True,90,8:1)>
<HUE*(False,0.2)>
<HUE*(Instant,90,8:1)>
<HUE*(0.1,0.3,0.1,90)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

旋转画面的整体色相。

**补充**

单位为度，允许正负；0 不改变色相。它改变颜色，不旋转画面位置。 过渡时间省略时立即改变；Instant 的持续时间必填。

![HUE — 色相旋转 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/hue.gif)

### SHATTER — 厚玻璃碎裂

**函数头**

```text
<SHATTER*(True,强度[,过渡时间])>
<SHATTER*(False[,过渡时间])>
<SHATTER*(Instant,强度,持续时间)>
<SHATTER*(持续时间,强度)>
<SHATTER*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<SHATTER*(True,0.65,8:1)>
<SHATTER*(False,0.2)>
<SHATTER*(Instant,0.65,8:1)>
<SHATTER*(0.1,0.3,0.1,0.65)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

从中央冲击形成放射裂纹，将带厚边、反射、折射和高光的玻璃碎片向外震开。

**补充**

强度 0–1，0 完全复原。持续开启后由该事件的相位推进碎裂动画；用 False 复原，再触发可开始下一次冲击。 过渡时间省略时立即改变；Instant 的持续时间必填。

![SHATTER — 厚玻璃碎裂 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/shatter.gif)

### RADIALBLUR — 径向模糊

**函数头**

```text
<RADIALBLUR*(True,强度[,过渡时间])>
<RADIALBLUR*(False[,过渡时间])>
<RADIALBLUR*(Instant,强度,持续时间)>
<RADIALBLUR*(持续时间,强度)>
<RADIALBLUR*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<RADIALBLUR*(True,0.25,8:1)>
<RADIALBLUR*(False,0.2)>
<RADIALBLUR*(Instant,0.25,8:1)>
<RADIALBLUR*(0.1,0.3,0.1,0.25)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

从中心向外拉出径向拖影。

**补充**

强度 0–1；与高斯模糊的均匀模糊方向不同。 过渡时间省略时立即改变；Instant 的持续时间必填。

![RADIALBLUR — 径向模糊 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/radialblur.gif)

### RIPPLE — 冲击波

**函数头**

```text
<RIPPLE*(True,强度[,过渡时间])>
<RIPPLE*(False[,过渡时间])>
<RIPPLE*(Instant,强度,持续时间)>
<RIPPLE*(持续时间,强度)>
<RIPPLE*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<RIPPLE*(True,0.35,8:1)>
<RIPPLE*(False,0.2)>
<RIPPLE*(Instant,0.35,8:1)>
<RIPPLE*(0.1,0.3,0.1,0.35)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

让圆环从中心反复扩散，沿波纹折射画面。

**补充**

强度 0–1；动画随该事件的时间推进。它不生成可判定音符。 过渡时间省略时立即改变；Instant 的持续时间必填。

![RIPPLE — 冲击波 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/ripple.gif)

### PIXELATE — 像素化

**函数头**

```text
<PIXELATE*(True,强度[,过渡时间])>
<PIXELATE*(False[,过渡时间])>
<PIXELATE*(Instant,强度,持续时间)>
<PIXELATE*(持续时间,强度)>
<PIXELATE*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<PIXELATE*(True,0.15,8:1)>
<PIXELATE*(False,0.2)>
<PIXELATE*(Instant,0.15,8:1)>
<PIXELATE*(0.1,0.3,0.1,0.15)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将画面采样为像素块。

**补充**

强度 0–1，越大像素块越大，0 原样。可先用较低值保留谱面可读性。 过渡时间省略时立即改变；Instant 的持续时间必填。

![PIXELATE — 像素化 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/pixelate.gif)

### LENSDISTORT — 镜头畸变

**函数头**

```text
<LENSDISTORT*(True,强度[,过渡时间])>
<LENSDISTORT*(False[,过渡时间])>
<LENSDISTORT*(Instant,强度,持续时间)>
<LENSDISTORT*(持续时间,强度)>
<LENSDISTORT*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<LENSDISTORT*(True,0.4,8:1)>
<LENSDISTORT*(False,0.2)>
<LENSDISTORT*(Instant,0.4,8:1)>
<LENSDISTORT*(0.1,0.3,0.1,0.4)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

使画面产生鼓起或向内收缩的镜头畸变。

**补充**

强度 -1–1，正值向外鼓起，负值向内收缩，0 原样。 过渡时间省略时立即改变；Instant 的持续时间必填。

![LENSDISTORT — 镜头畸变 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/lensdistort.gif)

### SPLIT — 分屏错位

**函数头**

```text
<SPLIT*(True,强度[,过渡时间])>
<SPLIT*(False[,过渡时间])>
<SPLIT*(Instant,强度,持续时间)>
<SPLIT*(持续时间,强度)>
<SPLIT*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<SPLIT*(True,0.3,8:1)>
<SPLIT*(False,0.2)>
<SPLIT*(Instant,0.3,8:1)>
<SPLIT*(0.1,0.3,0.1,0.3)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

让水平条带交替向左右错位。

**补充**

强度 0–1，0 原样。不是多窗口布局，也不拆分音符判定。 过渡时间省略时立即改变；Instant 的持续时间必填。

![SPLIT — 分屏错位 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/split.gif)

### KALEIDOSCOPE — 万花筒

**函数头**

```text
<KALEIDOSCOPE*(True,角度[,过渡时间])>
<KALEIDOSCOPE*(False[,过渡时间])>
<KALEIDOSCOPE*(Instant,角度,持续时间)>
<KALEIDOSCOPE*(持续时间,角度)>
<KALEIDOSCOPE*(渐入时间,保持时间,渐出时间,角度)>
```

**举例**

```simai
<KALEIDOSCOPE*(True,45,8:1)>
<KALEIDOSCOPE*(False,0.2)>
<KALEIDOSCOPE*(Instant,45,8:1)>
<KALEIDOSCOPE*(0.1,0.3,0.1,45)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将画面折叠为六个镜像扇区，并按指定角度旋转扇区方向。

**补充**

第 2 参数是角度，允许正负，不是 0–1 强度。0° 仍开启万花筒；关闭必须写 False。True 的过渡时间控制逐渐旋转到目标角度。 过渡时间省略时立即改变；Instant 的持续时间必填。

![KALEIDOSCOPE — 万花筒 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/kaleidoscope.gif)

### BLOOM — 高亮泛光

**函数头**

```text
<BLOOM*(True,强度[,过渡时间])>
<BLOOM*(False[,过渡时间])>
<BLOOM*(Instant,强度,持续时间)>
<BLOOM*(持续时间,强度)>
<BLOOM*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<BLOOM*(True,0.8,8:1)>
<BLOOM*(False,0.2)>
<BLOOM*(Instant,0.8,8:1)>
<BLOOM*(0.1,0.3,0.1,0.8)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

提取亮部并向邻近区域扩散光晕。

**补充**

强度 0–4；不附加 NEON 的 RGB 错位。 过渡时间省略时立即改变；Instant 的持续时间必填。

![BLOOM — 高亮泛光 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/bloom.gif)

### INVERT — 反色

**函数头**

```text
<INVERT*(True,强度[,过渡时间])>
<INVERT*(False[,过渡时间])>
<INVERT*(Instant,强度,持续时间)>
<INVERT*(持续时间,强度)>
<INVERT*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<INVERT*(True,1,8:1)>
<INVERT*(False,0.2)>
<INVERT*(Instant,1,8:1)>
<INVERT*(0.1,0.3,0.1,1)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

混合 RGB 反色。

**补充**

强度 0–1，1 完全反色；不是画面上下左右翻转。 过渡时间省略时立即改变；Instant 的持续时间必填。

![INVERT — 反色 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/invert.gif)

### POSTERIZE — 色阶压缩

**函数头**

```text
<POSTERIZE*(True,强度[,过渡时间])>
<POSTERIZE*(False[,过渡时间])>
<POSTERIZE*(Instant,强度,持续时间)>
<POSTERIZE*(持续时间,强度)>
<POSTERIZE*(渐入时间,保持时间,渐出时间,强度)>
```

**举例**

```simai
<POSTERIZE*(True,0.5,8:1)>
<POSTERIZE*(False,0.2)>
<POSTERIZE*(Instant,0.5,8:1)>
<POSTERIZE*(0.1,0.3,0.1,0.5)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将连续色彩压缩为更少的颜色层级。

**补充**

强度 0–1，越大层级越少，0 原样。 过渡时间省略时立即改变；Instant 的持续时间必填。

![POSTERIZE — 色阶压缩 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/posterize.gif)

### VIGNETTE — 圆形黑角

**函数头**

```text
<VIGNETTE*(True,强度[,过渡时间][,渐变开关])>
<VIGNETTE*(True,强度,渐变开关)>
<VIGNETTE*(False[,过渡时间])>
<VIGNETTE*(Instant,强度,持续时间[,渐变开关])>
<VIGNETTE*(持续时间,强度[,渐变开关])>
<VIGNETTE*(渐入时间,保持时间,渐出时间,强度[,渐变开关])>
```

**举例**

```simai
<VIGNETTE*(True,0.5,8:1,True)>
<VIGNETTE*(True,0.5,False)>
<VIGNETTE*(Instant,0.6,8:1,True)>
<VIGNETTE*(False,0.2)>
<VIGNETTE*(0.1,0.3,0.1,0.5,True)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

收缩中心圆形可见范围，让外侧变黑。强度越大，可见圆越小。

**补充**

强度有效范围为 0–1。渐变开关默认 True，也可省略或留空；True 从圆周向外逐渐变黑，False 为硬边。关闭形式只写 False 和可选关闭时间，不再写强度或渐变开关。

![VIGNETTE — 圆形黑角 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/vignette.gif)

### ZOOM — 画面缩放

**函数头**

```text
<ZOOM*(True,倍率[,过渡时间])>
<ZOOM*(False[,过渡时间])>
<ZOOM*(Instant,倍率,持续时间)>
<ZOOM*(持续时间,缩放增量)>
<ZOOM*(渐入时间,保持时间,渐出时间,缩放增量)>
```

**举例**

```simai
<ZOOM*(True,1.5,8:1)>
<ZOOM*(True,0.6)>
<ZOOM*(Instant,1.5,8:1)>
<ZOOM*(False,0.2)>
<ZOOM*(0.1,0.3,0.1,0.5)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

围绕画面中心缩放。状态 / Instant 形式的倍率 1 为原大小，0.6 为 60%，1.5 为 150%。

**补充**

实际缩放限制在 0.1–8。True 的时间省略立即改变，Instant 时间必填。直接时间式和三段包络的最后一项是相对 1 的缩放增量：例如增量 0.5 对应 1.5 倍，与 True / Instant 的倍率参数不同。

![ZOOM — 画面缩放 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/zoom.gif)

### TINT — 任意颜色覆盖

**函数头**

```text
<TINT*(True,RRGGBB,强度[,过渡时间])>
<TINT*(False[,过渡时间])>
<TINT*(Instant,RRGGBB,强度,持续时间)>
<TINT*(持续时间,强度)>
<TINT*(渐入时间,保持时间,渐出时间,强度[,RRGGBB])>
```

**举例**

```simai
<TINT*(True,00BBFF,0.5,8:1)>
<TINT*(False,0.2)>
<TINT*(Instant,FF8800,0.4,8:1)>
<TINT*(0.1,0.3,0.1,0.5,00BBFF)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

将整幅谱面画面与指定 RGB 混合，0 保留原画，1 完全变成该颜色。

**补充**

三段包络先写强度，再写颜色；状态 / Instant 形式先写颜色再写强度。两参数时间式只提供白色覆盖。True 的过渡时间可省略，False 后的时间是关闭时间，Instant 的持续时间必填。它不同于只染音符的 COLOR。

![TINT — 任意颜色覆盖 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/tint.gif)

### MOVE — 画面平移

**函数头**

```text
<MOVE*(True,dx,dy[,过渡时间])>
<MOVE*(False[,过渡时间])>
<MOVE*(Instant,dx,dy,持续时间)>
<MOVE*(持续时间,dx)>
<MOVE*(渐入时间,保持时间,渐出时间,dx[,dy])>
```

**举例**

```simai
<MOVE*(True,0.08,-0.04,8:1)>
<MOVE*(False,0.2)>
<MOVE*(Instant,0.1,0,8:1)>
<MOVE*(0.1,0.3,0.1,0.08,-0.04)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

相对原画面中心平移。dx 为水平偏移，正值向右；dy 为竖直偏移，正值向上。

**补充**

参数按画面尺寸的相对比例表示，例如 0.1 表示相应方向尺寸的约 10%。目标是相对原位置的偏移，不是每写一次继续叠加位移。False 返回原位。两参数时间式只设置水平位移。

![MOVE — 画面平移 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/move.gif)

### ROTATE — 画面旋转

**函数头**

```text
<ROTATE*(True,角度[,过渡时间][,旋转PV])>
<ROTATE*(False[,过渡时间][,旋转PV])>
<ROTATE*(Instant,角度,持续时间[,旋转PV])>
<ROTATE*(持续时间,角度[,旋转PV])>
<ROTATE*(渐入时间,保持时间,渐出时间,角度[,旋转PV])>
```

**举例**

```simai
<ROTATE*(True,90,8:1,False)>
<ROTATE*(True,-30,True)>
<ROTATE*(Instant,90,4:1,False)>
<ROTATE*(False,0.2)>
<ROTATE*(0.1,0.3,0.1,30,False)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |
| PV / PVOVERLAY | 默认不随旋转，末参数 True 时参与 |

**介绍**

围绕谱面中心旋转画面，角度以度为单位，可写正负。与绕音符自身中心的 ANGLE 不同。

**补充**

末尾可追加是否旋转 PV，默认 False；True 同时旋转歌曲 PV 和 PVOVERLAY。这个布尔值也可附在省略过渡时间的形式后。True 的时间省略立即改变；False 的时间表示回正过渡，Instant 时间必填。

![ROTATE — 画面旋转 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/rotate.gif)

### SHAKE — 方向震动

**函数头**

```text
<SHAKE*(True,强度,频率[,角度][,过渡时间])>
<SHAKE*(True,强度,频率,,过渡时间)>
<SHAKE*(False[,过渡时间])>
<SHAKE*(Instant,强度,频率,持续时间)>
<SHAKE*(Instant,强度,频率,角度,持续时间)>
<SHAKE*(持续时间,强度)>
<SHAKE*(渐入时间,保持时间,渐出时间,强度[,频率])>
```

**举例**

```simai
<SHAKE*(True,0.5,12)>
<SHAKE*(True,0.5,12,90,0.2)>
<SHAKE*(True,0.5,12,,0.2)>
<SHAKE*(Instant,1,10,90,0.2)>
<SHAKE*(False,0.2)>
<SHAKE*(0.1,0.3,0.1,0.5,12)>
```

**适用表**

| 项目 | 说明 |
| --- | --- |
| 作用对象 | 当前谱面画面 |
| 音符分类参数 | 不使用 `tap=` / `mine=` 等类型键 |
| 判定影响 | 不改判定时间与判定区 |

**介绍**

按强度和频率震动画面。强度 1 约对应画面尺寸 5% 的位移；频率表示每秒震动次数。

**补充**

方向 0° 水平，90° 竖直；省略方向为二维震动。True 的第 4 参数始终是角度，只填关闭 / 过渡时间时要留空角度，例如 `(True,0.5,12,,0.2)`。Instant 的最后一个参数是持续时间，方向可选；频率使用正数。三段包络形式不提供方向，省略频率时用 18。两参数时间式没有频率和方向。

![SHAKE — 方向震动 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/shake.gif)

<a id="media"></a>

## 七、媒体控制命令

### AUDIO — 附加音频

**函数头**

```text
<AUDIO*(True,相对音频路径)>
<AUDIO*(False)>
```

**举例**

```simai
<AUDIO*(True,media/voice.ogg)>
<AUDIO*(True,se/alert.wav)>
<AUDIO*(True,se/alert.mp3)>
<AUDIO*(False)>
```

**适用表**

| 对象 | 支持 |
| --- | --- |
| 附加音频 | OGG / WAV / MP3 |
| 原曲 track | 不是此命令的替换目标 |
| 路径 | 歌曲文件夹中的相对路径 |

**介绍**

播放一次歌曲文件夹内的附加音频。True 后给相对路径；False 停止当前附加片段。

**补充**

支持 OGG / WAV / MP3。路径相对歌曲根目录，不能使用 `..` 越级或绝对路径。此命令不改变 track 本身，也不调整音符时间。没有 Instant、额外过渡时间或类型参数。

### PVOVERLAY — 图片 / 视频覆盖

**函数头**

```text
<PVOVERLAY*(True,相对图片或视频路径[,过渡时间])>
<PVOVERLAY*(False[,过渡时间])>
```

**举例**

```simai
<PVOVERLAY*(True,media/cutin.png,8:1)>
<PVOVERLAY*(True,media/movie.mp4,0.5)>
<PVOVERLAY*(False,0.2)>
```

**适用表**

| 对象 | 支持 |
| --- | --- |
| 图片 | PNG / JPG / JPEG |
| 视频 | MP4 |
| 省略过渡时间 | 立即切换 |
| False | 回到歌曲原 PV |

**介绍**

用图片或视频覆盖歌曲 PV，可与前一覆盖或原 PV 交叉过渡。False 恢复原来的 PV。

**补充**

支持 PNG / JPG / JPEG / MP4。True 的第 2 参数是路径，第 3 参数是可省略的过渡时间；False 的第 2 参数直接是可省略的关闭时间。没有 Instant 形式。路径相对歌曲文件夹；需随谱面一起携带素材。ROTATE 只有显式开启旋转 PV 时才带动覆盖素材旋转。

![PVOVERLAY — 图片 / 视频覆盖 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/pvoverlay.gif)

<a id="combined"></a>

## 八、组合示例

### 分流表演音符与正常谱面

```simai
(120){8}
@*{4}<FAKE*True><COLOR*00BBFF><SIZE*1.2>
1,2,3,4,
*@
5,6,7,8,5,6,7,8,
```

独立流只画表演 Tap，主流保留正常音符。两条流从同一时刻开始，状态各自保存。

![分流表演音符与正常谱面 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/combine-streams.gif)

### 同拍显示控制、字幕与滤镜

```simai
(160){16}
<COLOR*star=FF66CC><SIZE*star=1.15>1-5[8:1],2,3,4,
<TEXT*("间奏",2,index=1)><FADE*(True,0.65,8:1)>,,
<FADE*(False,8:1)><COLOR*star=NULL><SIZE*star=NULL>,E
```

![同拍显示控制、字幕与滤镜 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/combine-display.gif)

### 相邻噪域先后出现、分块结束

```simai
(120){8}
<COLOR*blockarea=FF6666>
XA1[2:1],XD1[4:1],XA8[8:1],,,,,,
```

每个区都拥有自己的时长；真正相邻时合并外框，先结束的区按自己的结束时刻退出。

![相邻噪域先后出现、分块结束 演示](https://raw.githubusercontent.com/wiki/Jian04/MajdataViewAlpha/gifs/combine-noise.gif)

<a id="reference"></a>

## 九、语法边界与参考资料

### 读取与错误处理

- 单个错误音符或命令会产生诊断，可恢复的错误不会阻止后续时间轴播放；未知音符不应被当成另一种正常音符。
- 错误不是“任意内容都可安全跳过”。未闭合的括号、引号或多行流会影响边界识别，需先修正。
- 末尾未加逗号的音符槽不会作为完成槽读取；编辑器可保留尚未写完的内容。
- 无 K 的大 P/Q 路径中，`A1` / `B4` 是 Touch 区；有 `K终点` 的 SlideCode 中，A/B 是几何指令。不要跨两套规则解释同一个例子。
- 本文只为已实现的命令列出 Default / NULL / True / False / Instant；没有列出的组合不应由其他条目的格式推导。

### 核对清单

| 分类 | 已列条目 |
| --- | --- |
| 音符控制（15） | SV、HS、SPAWN、SPAWNMODE、DESTROY、BOUNCE、FAKE、COLOR、COLORV、SIZE、SIZEV、ALPHA、ALPHAV、ANGLE、ANGLEV |
| 显示控制（10） | JLINE、TEXT、JUDGELINE、JUDGELINEEXPAND、SHOWJUDGETEXT、SHOWJUDGEINFO、SHOWCOMBOINFO、COMBODISPLAY、INNERBRIGHTNESS、OUTERBRIGHTNESS |
| 画面滤镜（28） | GAUSSIAN、NEON、TRAIL、FADE、FLASH、BRIGHTNESS、SATURATION、CONTRAST、RAINBOW、VIGNETTE、ZOOM、GLITCH、TVNOISE、HUE、TINT、MOVE、ROTATE、SHAKE、SHATTER、RADIALBLUR、RIPPLE、PIXELATE、LENSDISTORT、SPLIT、KALEIDOSCOPE、BLOOM、INVERT、POSTERIZE |
| 媒体控制（2） | AUDIO、PVOVERLAY |
| 编辑标记 | 块注释、拍号、单行 / 多行音符流、背景色、start / end |
| 扩展与补充音符 | 自转星形 Tap、外键烟花、非 C TouchHold、Touch 修饰、D 区、Mine、rp/rq、TouchSlide、多圈、大 P/Q、SlideCode、三类继承、X 噪域 |

### 参考资料与致谢

- [Simai 官方记法](https://w.atwiki.jp/simai/pages/1002.html)：未在本文展开的基础格式与记号。
- [MajdataView 写谱文档](https://github.com/LingFeng-bbben/MajdataView/wiki/怎样写谱？)：基础制谱说明。
- [MajdataViewAlpha](https://github.com/Jian04/MajdataViewAlpha)：本文对应的编辑器与 View。
- [MajdataPlay](https://github.com/TeamMajdata/MajdataPlay) 与 [MajdataPlay 文档](https://docs.majdata.net/)：SlideCode 的来源与上游实现。
- [Phira-Pro](https://github.com/Phira-Pro/Phira-Pro)：BlockArea 噪域的效果实现与素材参考。

Simai 由 Celeca 定义。Alpha 扩展由 Jian04 维护；感谢 MajdataView / MajdataEdit、MajdataPlay、Phira-Pro 及相关贡献者。

