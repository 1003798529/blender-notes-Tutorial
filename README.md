## 目录

- [01.钩挂修改、衰减编辑物体](./01-钩挂修改、衰减编辑物体.md/)

-5.3、姿态模式是没有衰减编辑
```
-9个点、4个面的圆速度最快
-9个点各占1.0，用骨骼挂上去就行
中间命名0，其他顺时针1-8
```
<img width="1919" height="1079" alt="QQ20261206-195532" src="https://github.com/user-attachments/assets/2e19ab03-41c9-4f98-a71c-ba0eb3cf5469" />

```
-钩挂修改器得在编辑模式
-用3d游标-也是一个个按shift+s、2
-Recenter|重回中心
-不然默认是物体的原点，而不是空物体的
```

<img width="469" height="758" alt="QQ20261206-203456" src="https://github.com/user-attachments/assets/83fca758-fed9-43be-8ebf-3018d1279547" />


```
-如果要把空物体的位置重置为0
-CTRL+A,Location to Deltas | 位置 -> 增量
-选上面的无效，不知道什么原理，但是网格物体是可以的
```

<img width="1458" height="1079" alt="QQ20261206-195738" src="https://github.com/user-attachments/assets/38798d7f-da7d-4b4b-acea-46f0bc6cbad6" />

```
-如果细分1下难度攀升
-想省事可以在原来的圆添加细分修改器，应用，虽然不太准确
```

```
-也是9个点，各占1.0  
-上下左右相邻各2个占0.5  
-斜着的4个各占0.25  
-编辑模式，顶点组无法ALT一起修改，bug  
```

-如果不想应用表面细分，表面细分要放在钩挂和骨架的修改器下面，不然会出错
