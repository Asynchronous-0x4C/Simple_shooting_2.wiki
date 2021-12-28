# Entity
## interface
- Egent
## extend
none
## field
- PVector prePos
<br>前フレームの座標<br><br>
- PVector pos
<br>現在の座標<br><br>
- PVector vel
<br>現在の加速度<br><br>
- PVector LeftUP
<br>左上の座標<br><br>
- PVector LeftDown
<br>左下の座標<br><br>
- PVectorRightUP
<br>右上の座標<br><br>
- PVector RightDown
<br>右下の座標<br><br>
- java.awt.Color c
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
- void setColor(java.awt.Color c)
<br>Entityの色を c に設定