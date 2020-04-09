这个页面详细列出了类别（Category）json 文件中可以包含的所有键（key）。

因为其不是一个格式键（format key），有必要指出类别的 "category ID" 是相对于 /en_us/categories 的路径。所以如果你的类别文件是 "/en_us/categories/misc/cool_stuff.json"，ID 就会是 "misc/cool_stuff"。

* **name**（字符串，_必需_）

类别的名字。

* **description**（字符串，_必需_）

类别的简介。它会显示在类别的主页面，可以被[添加样式](https://github.com/Vazkii/Patchouli/wiki/Text-Formatting-101)。

* **icon**（字符串，_必需_）

这个类别的图标。如果你想用一个物品作为图标，可以填写一个 [ItemStack 字符串](https://github.com/Vazkii/Patchouli/wiki/ItemStack-String-Format)，也可以填写一个指向正方形图片的资源路径。如果你想要使用一个资源路径，确保图片的后缀为 .png。

* **parent**（字符串）  

这个类别的父级类别。如果这是一个子类别，只需要写上父级类别的名字（译者注：指 ID，也就是没有后缀的文件名），如果不是，不要定义此项。

* **flag**（字符串）  

一个用于判定类别是否存在的配置标记表达式（config flag expression）。阅读 [使用配置标记](https://github.com/Vazkii/Patchouli/wiki/Using-Config-Flags) 获取更多有关信息。

* **sortnum**（字符串）  

这个类别的排序等级（sorting number）。默认为0。类别在主页按照排序等级从低到高的顺序排列，所以如果你为每个类别指定了此项，你可以排出它们显示的次序。（译者注：排序等级相同时，按照字母顺序排列）

* **secret**（布尔值）

默认为 false。将其设置为 true 使其成为一个隐藏分类。隐藏分类在被锁定时不会显示一个锁定图标，而是直到解锁前什么都不显示。

