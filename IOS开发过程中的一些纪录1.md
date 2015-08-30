一.关于fram和bound
* 1）fame是相对父view的坐标系统；bound是自己的坐标系统；
* 2）bound默认x,y的是（0，0）；
* 3）改变bound影响它子view的显示，它本身的显示位置相对它自己的父view显示位置不变
* 4）改变view bound的x,y后，子view的变化用一句话表示：本身先移动(x,y),子不变。将新的显示效果放在view的fram表示的位置。

***
二.关于kvo,NSNotification,delegate三种观察者模式。
* 1）kvo用于model改变view需要对应改变的场景；
* 2）NSNotification用于一个地方改变，很多地方需要变化的场景，有点类似广播的场景；NSNotification不要滥用，会影响代码的可读性。
* 3）观察者模式，最先考虑delegate。虽然写法稍微麻烦，但是代码可读性高。
