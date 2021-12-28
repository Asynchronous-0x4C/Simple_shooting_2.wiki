# Entity
## interface
- Egent
## extend
none
## field
- PVector prePos
<br>前フレームの座標
- PVector pos
<br>現在の座標
- PVector vel
<br>現在の加速度
- PVector LeftUP
<br>左上の座標
- PVector LeftDown
<br>左下の座標
- PVectorRightUP
<br>右上の座標
- PVector RightDown
<br>右下の座標
- java.awt.Color c
<br>描画時の色
- float rotate
<br>このオブジェクトの回転(rad)
- boolean isDead
<br>死亡判定でtrue
<br>trueの場合、次のフレームで破棄される。
## constructor
- Entity()
## method
- display()
<br>none
- update()
<br>none
- setColor(java.awt.Color c)
<br>Entityの色を c に設定