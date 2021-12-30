# Entity
## interface
- [Egent](https://github.com/0b1001100/Simple_shooting_2/wiki/Egent)
## file
[Shooting_entities.pde](https://github.com/0b1001100/Simple_shooting_2/blob/master/Shooting_entities.pde)
## extend
none
## field
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) prePos
<br>前フレームの座標<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) pos
<br>現在の座標<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) vel
<br>現在の加速度<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) LeftUP
<br>左上の座標<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) LeftDown
<br>左下の座標<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) RightUP
<br>右上の座標<br><br>
- [PVector](https://processing.github.io/processing-javadocs/core/processing/core/PVector.html) RightDown
<br>右下の座標<br><br>
- [Color](https://docs.oracle.com/javase/jp/7/api/java/awt/Color.html) c
<br>描画時の色<br><br>
- float rotate
<br>このオブジェクトの回転(rad)<br><br>
- boolean isDead
<br>死亡判定でtrue
<br>trueの場合、次のフレームで破棄される。
## constructor
- Entity()
## method
- void display()
<br>none<br><br>
- void update()
<br>none<br><br>
- void setColor([Color](https://docs.oracle.com/javase/jp/7/api/java/awt/Color.html) c)
<br>Entityの色を c に設定