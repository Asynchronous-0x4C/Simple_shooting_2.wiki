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
- boolean pHeat
- boolean empty
- String name
- float power
- float speed
- float diffuse
- float coolTime
- float heatUP
- float coolDown
- int bulletNumber
- int bulletMaxAge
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
- void setPower(float p)
- void setSpeed(float s)
- void setColor([Color](https://docs.oracle.com/javase/jp/7/api/java/awt/Color.html) c)
- void setColor(int r,int g,int b)
- void setDiffuse(float rad)
- void setCoolTime(float t)
- void setName(String s)
- void setAttribute(int a)
- void setAutoShot(boolean a)
- void setMaxAge(int i)
- void setBulletNumber(int n)
- void setHeatUP(float h)
- void setCoolDown(float c)
- void setLoadNumber(int i)
- void setLoadedNumber(int i)
- void setReloadTime(int t)
- String getName()
- void heatUP()
- void absHeatUP()
- void overHeat()
- void coolDown()
- void reload()
- void shot()