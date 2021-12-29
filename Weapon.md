# Weapon
## extend
none
## implement
- [Equipment](https://github.com/0b1001100/Simple_shooting_2/wiki/Equipment)
## field
- heatCapacity heat
<br>現在の熱容量と温度に関するパラメータ<br><br>
- [Entity](https://github.com/0b1001100/Simple_shooting_2/wiki/Entity) parent
<br>この武器を使用しているEntity<br><br>
- boolean autoShot
<br>true-マウスを押している間射撃
<br>false-マウスを押したタイミングで射撃<br><br>
- boolean pHeat
<br>前のフレームでオーバーヒートしていたか<br><br>
- boolean empty
<br>発射する弾が残っているか<br><br>
- String name
<br>武器変更時に表示される名前<br><br>
- float power
<br>武器の攻撃力<br><br>
- float speed
<br>発射する弾の速度<br><br>
- float diffuse
<br>発射する弾の拡散する範囲(rad)<br><br>
- float coolTime
- float heatUP
- float coolDown
- int bulletNumber
<br>発射する弾の数<br><br>
- int bulletMaxAge
<br>発射する弾の残留時間<br><br>
- int Attribute
- int itemNumber
- int loadNumber
- int loadedNumber
- int reloadTime
- int maxReloadTime
- int type
- [Color](https://docs.oracle.com/javase/jp/7/api/java/awt/Color.html) bulletColor
## Constructor
- Weapon([Entity](https://github.com/0b1001100/Simple_shooting_2/wiki/Entity) e)
<br>e : 親となるEntity
## Method
- void setType(int t)
<br>この武器の種類の設定<br><br>
- void setPower(float p)
<br>この武器の発射する弾の攻撃力の設定<br><br>
- void setSpeed(float s)
<br>この武器の発射する弾の速度の設定<br><br>
- void setColor([Color](https://docs.oracle.com/javase/jp/7/api/java/awt/Color.html) c)
<br>この武器の発射する弾の色の設定<br><br>
- void setColor(int r,int g,int b)
<br>この武器の発射する弾の色の設定(RGB)<br><br>
- void setDiffuse(float rad)
<br>この武器の発射する弾の拡散範囲の設定<br><br>
- void setCoolTime(float t)
- void setName(String s)
<br>この武器の名前の設定<br><br>
- void setAttribute(int a)
- void setAutoShot(boolean a)
- void setMaxAge(int i)
- void setBulletNumber(int n)
<br>この武器の発射する弾の数の設定<br><br>
- void setHeatUP(float h)
- void setCoolDown(float c)
- void setLoadNumber(int i)
- void setLoadedNumber(int i)
- void setReloadTime(int t)
- String getName()
<br>この武器の名前の取得<br><br>
- void heatUP()
- void absHeatUP()
- void overHeat()
- void coolDown()
- void reload()
- void shot()