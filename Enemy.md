# Enemy
## extend
- [Entity](https://github.com/0b1001100/Simple_shooting_2/wiki/Entity)
## implement
none
## field
- Weapon useWeapon
<br>使用しているWeapon<br><br>
- Weapon ShotWeapon
<br>衝突したBulletを生成したWeapon<br><br>
- float size
<br>自身の大きさ<br><br>
- protected double maxHP
<br>上限HP<br><br>
- protected double HP
<br>現在のHP<br><br>
## Constructor
- Enemy()
## Method
- display()
<br>none<br><br>
- update()
<br>none<br><br>
- setSize(float size)
<br>大きさを引数に設定<br><br>
- printHP()
<br>HPの表示<br><br>
- setHP(double HP)
<br>上限HPと現在のHPを引数に設定<br><br>
- updateVertex()
<br>左上、左下、右上、右下の頂点座標を更新<br><br>
- BulletCollision()
<br>Bulletとの衝突判定<br><br>
- Down()
<br>HP<=0で呼び出される<br><br>
- Collision()
<br>壁との衝突判定、押し出し<br><br>