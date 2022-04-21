### EA(Enterprise Architect)小技巧

* 技巧一：修改编码，解决导入Java文件乱码问题

1. 依次选择【Project】-》【Manage Project Options】，选择【Source Code Engineering】，右下角的【Code page for source】选择【65001(UTF-8)】
  
* 技巧二：导入Java文件

1. 先新建包【New Package】，选择【Package Only】，然后菜单选择【Package】-》【Code Engineering】-》【Import】-》【Source Directory…】

2. 选择某个对象，右键依次选择【Code Engineering】-》【View Source Code…】即可查看源代码，而且不会乱码。
 
* 技巧三：只显示公有方法
1. 打开某个类图，在空白处点击右键，选择【Properties】，在【Class Diagram】面板中选择【Elements】页签，在【Show Compartments】只选择【Operations】和【Package Contents】；
2. 在【Features】页签，去掉【Protected】和【Private】选择框

* 技巧四：同步代码修改内容
1. 选择某个对象，右键依次选择【Code Engineering】-》【Synchronize with Code…】即可同步源代码修改的内容。

2. 这样，如果导入Java文件之后，这个文件有更新，通过此操作后，类图会刷新，引用的地方也会同步刷新。
