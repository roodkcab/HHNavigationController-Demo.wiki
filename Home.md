使用时 pod install

目前使用时需要Controller继承HHBaseViewController，在需要顶部透明的Controller中，加入

`- (BOOL)useTransparentNavigationBar
{
    return YES;
}`

计划下一版用Category和associateObject做成完全不需要继承，只需要引用头文件和上面一行代码即可的形式