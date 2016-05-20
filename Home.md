目前使用时需要viewController继承HHBaseViewController，在需要顶部透明的Controller中，加入

`- (BOOL)useTransparentNavigationBar
{
    return YES;
}`

计划下一版用Category和associateObject做成完全透明