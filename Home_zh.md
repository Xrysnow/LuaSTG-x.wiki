## LuaSTG-x是什么？

LuaSTG-x是基于[cocos2d-x](https://github.com/cocos2d/cocos2d-x)和[LuaSTGPlus](https://github.com/9chu/LuaSTGPlus)（er+1.02）开发的STG引擎，以跨平台、高效率、丰富功能为目标。

## 关于兼容性

LuaSTG-x提供了LuaSTGPlus所提供的所有C接口，大多数接口能够实现相同的功能和特性。Lua脚本（THlib）部分来自er+1.02，做了一些调整。除自定义shader外，对于MOD的兼容性与er+1.02基本相同。区别之处见【接口变化】一节。

## 关于C++部分

主体为cocos2d-x（版本4.0），部分代码来自LuaSTGPlus、fancy2D。

主要特点：

* 基于OpenAL-soft的跨平台音频引擎，支持wav/flac/ogg/mp3格式的解码，支持从内存或文件播放，支持无缝循环播放，支持OpenAL效果。
* 基于FFmpeg的跨平台视频播放支持，目前支持基本的播放功能。
* 集成Cocos Creator支持。能够加载Cocos Creator制作的场景文件。
* 3D模型支持（来自cocos）。模型要求：http://www.cocoachina.com/bbs/read.php?tid-236693.html 。实测简单的MMD模型经过转换后可以正常显示。
* 强大的粒子系统（来自cocos）。网页版编辑器：http://www.effecthub.com/particle2dx 。
* 完整的Live2D支持（来自Cubism 4 SDK）。
* 完整的ImGui集成。
* 桌面平台提供console，在Lua中使用`print`函数会输出到console。
* 桌面平台可以在运行时修改窗口大小，切换全屏/窗口模式。
* 提供动态分辨率切换功能。

其他功能：

* 支持渲染Latex文档
* 支持渲染svg图像
* 移植了Lua5.3的`utf8`库
* 支持zip文件的创建和读写
* 支持MSAA
* 桌面平台支持透明窗体
* 支持多种碰撞体形状

## 关于Lua部分

Lua API手册：https://xrysnow.github.io/lstgx_LuaCore/index.html

THlib API手册：https://xrysnow.github.io/lstgx_THlib/index.html

* THlib的大部分代码来自er+1.02。
* `plus`模块等原有代码做了一定修改，`core.lua`做了拆分，THlib微调，增加了大量辅助开发的代码（在`src`和`data/x`下）。
* `data`和MOD既可以从zip文件加载也可以从本地文件加载（见`src/core/loading.lua`）。
* 增加插件系统，自动加载`plugin`文件夹下的脚本（见`src/core/loading.lua`）。插件管理功能尚未开发，预计在未来版本添加。
* `lstg.world`通过元表来更改`SetViewMode`所设置的参数，请勿修改其元表。（见`src/core/view.lua`）
* 安卓版提供提供了一些系统原生接口（见`src/platform/android/native.lua`）。
* 提供i18n功能，可以根据语言设置替换字符串。

## 游戏内调试工具

游戏内调试工具目前仅在桌面平台可用，提供多种实用功能。

* 游戏信息窗口
  * 游戏资源：可以查看已加载的游戏资源，可以预览图像和动画资源。
  * THlib信息：可以查看自机，replay，符卡，关卡等信息。
  * 性能：可以查看一些性能信息的实时曲线。

* 日志窗口
  * 可以查看已写出和打印的日志。

* 控制台窗口
  * 可以输入lua语句并显示结果。

* 监视窗口
  * 可以添加要监视的变量或语句的返回值。

* 设置窗口
  * 可以设置全局字体缩放和主题。

## 引擎特性介绍

### 游戏对象

* img属性除原有功能外，还可设置为可绑定的资源对象或nil，设置为nil时会释放相应资源。img属性可以设置字体资源和纹理资源。
* rect属性除原有功能外，还可设置为下表中的字符串或数字，以设置对应的判定形状。

 | 字符串值 | 数字值 | 形状 | a,b,rot的意义 |
 | - | - | - | - |
 | ‘circle’ | 0 | 圆 | a表示圆的半径 |
 | ‘obb’ | 1 | 矩形 | a,b表示半宽/半高 |
 | ‘ellipse’ | 2 | 椭圆 | a,b表示半轴长 |
 | ‘diamond’ | 3 | 菱形 | a,b表示半对角线长度 |
 | ‘triangle’ | 4 | 等腰三角形 | a,b表示高/底的一半 |
 | ‘point’ | 5 | 点 |  |

 注意`rot`属性总是表示`a`轴的方向。

* 增加了额外属性：res, rc, blend, color, A, R, G, B, rm, light，需要使用xclass定义类来启用。
* 增加了额外属性：z, dz, vz, az, zscale, quat，需要使用xclass定义类并继承object3d来启用。
* res属性：与img属性相同。
* rc属性：只读，绑定字体/粒子/纹理资源时返回一个对象，该对象从属于游戏对象。
  * 绑定字体资源时，res属性返回cocos::Label对象，通过self.res:setString()设置字符串，文档见doc/cocos/cc_2d/Label.lua。
  * 绑定粒子资源时，res属性返回粒子池对象，可以读写其参数，文档见doc/lstg/particle_pool.lua。
  * 绑定纹理资源时，res属性返回顶点数据指针，指向一个cocos::V3F_C4B_T2F数组，文档见doc/cocos/lua.lua。注意该指针没有越界保护。只读。
* blend属性：设置默认渲染的混合模式，设置后不再使用绑定资源提供的默认混合模式。返回混合模式对象。可设置混合模式对象、名称或ID。
* color属性：设置默认渲染的混合颜色，设置后不再使用绑定资源提供的默认混合颜色。返回颜色对象。可设置颜色对象。
* A, R, G, B属性：读写color属性的a, r, g, b分量。返回数值。可设置数值。
* rm属性：设置默认渲染时使用的渲染模式。可设置RenderMode对象或对应名字。
* light属性：
 * 设置数字时，会将游戏对象的光照标志设置为该值，默认值为0。
 * 设置cocos::BaseLight对象时，游戏对象会持有该对象并成为光源。当某一游戏对象的光照标志与光源的光照标志做与运算不为0时，则计算光照并设置该游戏对象使用的着色器中的变量。光源的默认光照标志为1，需通过cocos对象的方法设置。可参考[此处](https://docs.cocos2d-x.org/cocos2d-x/v4/zh/3d/lighting.html)。
 * 若已设置光源，返回cocos对象，类型与设置时相同。若已设置光照标志，返回光照标志的值。若均设置则返回前者。若均未设置返回nil。
 * 引擎提供了基于法线贴图的光照着色器，将shader属性设置为'lstg.light'即可使用。
* z, dz, vz, az, zscale属性：读写z轴方向上的变换属性。返回数值。可设置数值（dz为只读）。
* quat属性：设置四元数以实现3D旋转。若不含w分量，则根据x, y, z分量设置旋转轴，以rot属性为旋转角度；否则根据x, y, z, w分量设置旋转并更新rot属性。不要求归一化。返回包含4个分量的表。可设置包含4个或3个分量的表。

### 资源对象

* 所有内置资源都添加了lua绑定，更加简洁高效，文档见doc/x。加载资源时会返回资源对象。

### 渲染模式

* LuaSTG-x使用渲染模式RenderMode来定义游戏对象的渲染方式，接口见doc/x/RenderMode.lua。内置的渲染模式由lua代码创建，自定义的渲染模式也可以方便地创建。
* 渲染模式由[着色器对象](https://docs.cocos2d-x.org/cocos2d-x/v4/zh/advanced_topics/shaders.html)（[顶点着色器+像素着色器](http://docs.cocos2d-x.org/cocos2d-x/zh/advanced_topics/shaders.html)），[混合系数](https://www.khronos.org/registry/OpenGL-Refpages/es3/html/glBlendFunc.xhtml)和[混合操作](https://www.khronos.org/registry/OpenGL-Refpages/es3/html/glBlendEquation.xhtml)组成。
* 自定义的渲染模式可以使用CreateRenderMode函数创建。
* 对于接受渲染模式参数的接口，可以传入渲染模式对象或其名称。

### 曲线激光

* 重写了曲线激光的底层实现并导出接口至lua，提供更多功能，可以使用原有的BentLaserData函数创建。
* 接口文档：doc/x/GameObjectBentLaser.lua。
* 主要功能：双向伸缩，修改/获取每个节点的位置/宽度/颜色，限制节点个数或总长度，严格碰撞检测，逐节点着色，以纹理或图像精灵渲染。
* 修改/获取节点属性时，支持正向（从1开始）和反向（从-1开始）索引，分别表示从头部/尾部起的索引位置。
* 当从头部/尾部添加节点时，若添加后超过节点个数限制或总长度限制，会从另一侧移除节点直到满足限制。节点个数限制的最大值为512。
* 渲染函数提供1个重载，当传入图像精灵对象时，会根据其状态设置渲染时使用的混合模式和颜色。

  | 渲染函数 |
  |---|
  | render(sprite) |
  | render(texture, blendMode, color, tex_left, tex_top, tex_width, tex_height) |

* 渲染时的着色方式由2个参数控制：着色模式和着色混合模式。它们控制了渲染时如何根据渲染函数传入的颜色和节点的颜色来决定渲染颜色，可以通过setColorMode函数设置，默认值均为0。

  | 着色模式 | 参数值 | 说明 |
  |-|-|-|
  | Normal | 0 | 使用传入颜色着色，忽略节点颜色 |
  | Node | 1 | 使用节点颜色逐段着色，无颜色过渡 |
  | NodeSmooth | 2 | 使用节点颜色逐段着色，有颜色过渡 |

  | 着色混合模式 | 参数值 | 说明 |
  |-|-|-|
  | None | 0 | 使用传入颜色，忽略节点颜色 |
  | Multi | 1 | 节点颜色与传入颜色相乘 |
  | Add | 2 | 节点颜色与传入颜色相加 |

* 碰撞检测功能由3个函数提供，每个函数有1个重载。当传入游戏对象时，会根据游戏对象的属性做碰撞检测；当传入坐标时，会与该点做碰撞检测。前者更精确，后者速度更快。collisionCheck将曲线激光的每个节点视为圆形碰撞体，圆的半径是节点宽度的一半；collisionCheckExtendWidth与前者类似，只是使圆的半径增加extend的值；strictCollisionCheck则将每个节点视为（延伸到下一节点的）矩形，判定更严格，但速度慢很多。

  | 碰撞检测函数 |
  |---|
  | collisionCheck(GameObject) |
  | collisionCheck(x, y) |
  | collisionCheckExtendWidth(GameObject, extend) |
  | collisionCheckExtendWidth(x, y, extend) |
  | strictCollisionCheck(GameObject) |
  | strictCollisionCheck(x, y) |

### 随机数发生器

* 参照[Python的Random库](https://docs.python.org/3.5/library/random.html)编写了新的随机数发生器类，原有功能不变。

 <table><tr><td></td><td>函数</td><td>说明</td></tr><tr><td rowspan="4">整数方法</td></tr><tr><td>range(start)</td><td>同below</td></tr><tr><td>range(start, stop, step = 1)</td><td>[start, stop)，步长step的随机整数</td></tr><tr><td>below(start)</td><td>[0, start)的随机整数</td></tr><tr><td rowspan="14">实数方法</td></tr><tr><td>uniform(a, b)</td><td><a href='https://zh.wikipedia.org/wiki/%E9%80%A3%E7%BA%8C%E5%9E%8B%E5%9D%87%E5%8B%BB%E5%88%86%E5%B8%83'>均匀分布</a></td></tr><tr><td>triangular()</td><td rowspan="3"><a href='https://zh.wikipedia.org/wiki/%E4%B8%89%E8%A7%92%E5%BD%A2%E5%88%86%E5%B8%83'>三角形分布</a></td></tr><tr><td>triangular(low, high)</td></tr><tr><td>triangular(low, high, mode)</td></tr><tr><td>normal(mu, sigma)</td><td><a href="https://zh.wikipedia.org/wiki/%E6%AD%A3%E6%80%81%E5%88%86%E5%B8%83">正态分布</a></td></tr><tr><td>log_norml(mu, sigma)</td><td><a href="https://zh.wikipedia.org/wiki/%E5%AF%B9%E6%95%B0%E6%AD%A3%E6%80%81%E5%88%86%E5%B8%83">对数正态分布</a></td></tr><tr><td>expo(lambda)</td><td><a href="https://zh.wikipedia.org/wiki/%E6%8C%87%E6%95%B0%E5%88%86%E5%B8%83">指数分布</a></td></tr><tr><td>vonMises(mu, kappa)</td><td><a href="https://en.wikipedia.org/wiki/Von_Mises_distribution">冯·米塞斯分布</a></td></tr><tr><td>gamma(alpha, beta)</td><td><a href="https://zh.wikipedia.org/wiki/%E4%BC%BD%E7%8E%9B%E5%88%86%E5%B8%83">伽玛分布</a></td></tr><tr><td>gauss(mu, sigma)</td><td>同normal，但算法不同，速度更快</td></tr><tr><td>beta(alpha, beta)</td><td><a href="https://zh.wikipedia.org/wiki/%CE%92%E5%88%86%E5%B8%83">贝塔分布</a></td></tr><tr><td>pareto(alpha)</td><td><a href="https://zh.wikipedia.org/wiki/%E5%B8%95%E7%B4%AF%E6%89%98%E5%88%86%E5%B8%83">帕累托分布</a></td></tr><tr><td>weibull(alpha, beta)</td><td><a href="https://zh.wikipedia.org/wiki/%E9%9F%A6%E4%BC%AF%E5%88%86%E5%B8%83">韦伯分布</a></td></tr></table>

### Live2D支持

* 接口文档：doc/x/l2d_Model.lua。
* 主要功能：播放动作，设置点击/拖拽回调（lua函数），设置点击/拖拽参数，设置物理参数/模型参数/显示颜色。

### 日志系统

* 接口文档：doc/x/LogSystem.lua。
* 主要功能：获取/修改日志路径，写入字符串，设置引擎内日志显示到console的级别。

### 简易计时器

* 增加简易计时器。可以获取引擎内部的计时，也可以在lua中创建和使用，每个计时器能够保存60次计时的值。接口见doc/lstg/profiler.lua。

### 快速重启

* 快速重启功能：清空对象池，不清空资源池，重新加载所有脚本。默认快捷键为Ctrl+R。

### 手柄输入

* 手柄输入已成为完整功能。理论上支持所有平台。

## 接口变化

大多数接口与LuaSTGPlus相同。提供接口文档，适用于IDE的文档提示功能，以EmmyLua的格式编写。

### 框架函数

* SetFPS，SetVsync可以在运行中使用。

 | 函数 | 状态 |
 | - | - |
 | ChangeVideoMode | =>Lua |
 | DoFile |  |
 | ExtractRes | =>Lua |
 | GetFPS |  |
 | LoadPack | =>Lua |
 | Print |  |
 | SetFPS |  |
 | SetResolution | =>Lua |
 | SetSplash | =>Lua |
 | SetTitle | =>Lua |
 | SetVsync |  |
 | SetWindowed | =>Lua，弃用 |
 | ShowSplashWindow | 弃用 |
 | SystemLog |  |
 | UnloadPack | =>Lua |

### 绘图函数

* PostEffectCapture / PostEffectApply暂时不能使用，请使用CreateRenderTarget / PushRenderTarget / PopRenderTarget代替。由于实现原因，PostEffectCapture / PostEffectApply需要创建临时对象，出于性能考虑，只提供了一个临时对象。
* 增加函数：CreateShaderProgramFromPath, CreateShaderProgramFromString，用于编译 shader并提供错误信息。编译成功时返回cocos::backend::Program对象，否则返回nil并将错误信息写入日志。

 | 函数 | 状态 |
 | - | - |
 | BeginScene |  |
 | CreateGLProgramFromPath | 新增 |
 | CreateGLProgramFromString | 新增 |
 | EndScene |  |
 | PopRenderTarget | =>Lua |
 | PostEffect | =>Lua |
 | PostEffectApply | =>Lua，弃用 |
 | PostEffectCapture | =>Lua，弃用 |
 | PushRenderTarget | =>Lua |
 | RenderClear |  |
 | SetFog |  |
 | SetOrtho |  |
 | SetPerspective |  |
 | SetViewport |  |

### 输入控制函数

* GetLastChar暂未实现。
* 按键代码与plus不同，见src/keycode.lua。不影响使用。
* 增加一系列手柄功能相关的函数。其使用已由其他lua代码完成。
* 手柄按键不再映射到固定按键代码，而是直接影响GetKeyState和GetLastKey的返回值。

 | 函数 | 状态 |
 | - | - |
 | GetKeyState |  |
 | GetLastChar | 暂未实现 |
 | GetLastKey |  |
 | GetMousePosition | 新增 |
 | GetMouseState | 新增 |

### 对象控制函数

* 增加RegisterClass函数。其使用已由其他lua代码完成。
* 增加GetLastXY, SetLastXY, UpdateParticle, FreeObject, Clone, RawNew函数，用于提供对ex+0.80d的部分兼容。
* CollisionCheck函数可以接受游戏对象作为参数。
* 增加CollisionCheck3D函数。
* Del和Kill函数可以接受碰撞组或游戏对象数组作为参数。
* 增加函数BindNode，用于将cocos::Node对象绑定到游戏对象。

### 渲染函数

* 增加RenderSector函数，用于boss血条渲染。
* 增加DrawCollider函数，用于绘制碰撞盒。此功能主要逻辑由lua代码控制，见src/core/corefunc.lua。

 | 函数 | 状态 |
 | - | - |
 | DrawGroupCollider | 新增 |
 | Render | =>Lua |
 | Render4V | =>Lua |
 | RenderRect | =>Lua |
 | RenderSector | 新增 |
 | RenderTexture |  |

### 资源控制函数

* LoadFont仅支持HGE的纹理字体。由于cocos只支持BMFont格式，加载是通过内部转换实现的，转换存在一定限制。后续会提供加载BMFont格式的功能。
* LoadTTF参数由name, path, width, height改为name, path, size。
* LoadFX只能加载用GLSL编写的shader，支持像素着色器和顶点着色器，详见doc/lstg/resource.lua。内置的boss扭曲效果已经重写。DX与OGL的坐标系不同，不再需要翻转y轴，编写shader时请注意。
* 增加函数GetImageScale，弃用函数IsRenderTarget。
* 资源控制函数全部交由lua实现。

### 声音控制函数

* 由于实现原因，以流方式播放的声音更改播放位置时存在少量延迟，获取播放位置的精度受到限制。
* 声音控制函数全部交由lua实现。

### 文本渲染函数

* RenderTTF函数行为变化，详见doc/lstg/text.lua。
* 增加CalcTextSize函数，用于计算文字渲染后的尺寸，详见doc/lstg/text.lua。

### 杂项

* Execute函数已删除，请使用Lua提供的os.execute。

### 其它

* json/cjson模块由C实现改为cocos提供的Lua实现。
* 不推荐使用lfs模块，请改用plus或cocos提供的接口。
* 颜色对象可以通过a, r, g, b属性直接获取和设置各分量的值
