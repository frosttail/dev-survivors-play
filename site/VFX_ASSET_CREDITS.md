# VFX assets

## CSS Laser และ Vue Impact

ใช้ `PNG/Lasers/laserBlue14.png` และ `PNG/Lasers/laserGreen14.png` จาก [Space Shooter Redux](https://opengameart.org/content/space-shooter-redux) โดย Kenney Vleugels (CC0) คัดลอกไฟล์เดิมไปที่ `public/assets/vfx/` และปรับขนาดกับทิศใน Phaser

## ไฟล์ต้นฉบับ

เก็บ ZIP จากผู้สร้างโดยไม่ดัดแปลง ตรวจ LICENSE.txt ภายในทุกไฟล์แล้วเป็น CC0 1.0 หมายเลขอ้างอิงผู้สร้างและลิงก์ในรายการด้านล่าง เกมโหลดเฉพาะภาพที่จัดเตรียมไว้ด้านล่าง

- 06 [tiny-pixel-fx-vol1.zip](assets-source/vfx/tiny-pixel-fx-vol1.zip) · 500 PNG
- 04 [magic-shield-pixel-fx-v1.zip](assets-source/vfx/magic-shield-pixel-fx-v1.zip) · 2 PNG
- 12 [pixel-art-explosion-sprite-sheet-v1.zip](assets-source/vfx/pixel-art-explosion-sprite-sheet-v1.zip) · 97 PNG
- 02 [sword-slash-pixel-fx-v1.zip](assets-source/vfx/sword-slash-pixel-fx-v1.zip) · 2 PNG
- 02 [sword-slash-pixel-fx-v2.zip](assets-source/vfx/sword-slash-pixel-fx-v2.zip) · 216 PNG

[SHA-256](assets-source/vfx/SHA256SUMS)

## ไฟล์ที่ใช้ในเกมหลัก

[combat.png](public/assets/vfx/combat.png) มาจาก [Tiny Pixel FX Vol.1](https://yema7582.itch.io/tiny-pixel-fx-vol1) โดย yema7582 ชุด 06 ใช้ [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) ไม่บังคับเครดิต ใช้เชิงพาณิชย์และดัดแปลงได้

นำ PNG จาก `tiny-pixel-fx-vol1/sheets_32px/` ใน ZIP มาเรียงแนวตั้งตามตาราง โดยคงพิกเซลและสีเดิม ขนาดรวม 256×352 พิกเซล แถวละ 8 เฟรม ปรับเวลา ขนาดและทิศทางใน Phaser ตามเหตุการณ์

| แถว | ไฟล์ | ใช้เมื่อ |
| --- | --- | --- |
| 0 | hit_spark_frost.png | โจมตีโดน |
| 1 | hit_spark_ember.png | คริติคอลหรือผู้เล่นรับดาเมจ |
| 2 | impact_ring_frost.png | กำจัดศัตรู |
| 3 | zap_arcane.png | สำรอง |
| 4 | heal_plus_venom.png | Git Revert |
| 5 | slash_arc_frost.png | ยิง API |
| 6 | dash_dust_ember.png | บอสเริ่มพุ่ง |
| 7 | explosion_ember.png | บอสตาย |
| 8 | sparkle_venom.png | เก็บ EXP |
| 9 | fire_burst_ember.png | กำแพง HTML |
| 10 | impact_ring_arcane.png | บอสปรากฏตัว |

## ตัวอย่างและ Prototype

ผู้สร้างระบุ [CC0](https://creativecommons.org/publicdomain/zero/1.0/) สำหรับงานภาพ ใช้เชิงพาณิชย์และดัดแปลงได้โดยไม่บังคับเครดิต เก็บ GIF ต้นทางไว้สำหรับเปรียบเทียบเท่านั้น ไม่ใช้เสียง เพลง หรือโค้ดจากแพ็ก

แปลงเฉพาะ [GIF ชุดที่ 6](docs/vfx/samples/6.gif) เป็น `docs/vfx/combat.png` สำหรับหน้า dev โดยแยกประกาย Frost, Ember และวง Frost จากภาพรวม 8 เฟรม ตัดสีพื้น #181425 และลดสเกลแบบ nearest จากช่อง 64×64 เป็น 32×32 จัดเป็น 3 แถว ปรับเวลาเป็น 140/240/240 ms ไม่ได้ใช้ ZIP หรือสไปรต์ต้นฉบับจาก ZIP

- 06 [Tiny Pixel FX Vol.1](https://yema7582.itch.io/tiny-pixel-fx-vol1) · yema7582 · CC0 · [docs/vfx/samples/6.gif](https://img.itch.zone/aW1hZ2UvNTI5Nzk1NS8zMTgwNTIwMS5naWY=/original/3d4YI5.gif)
- 04 [Magic Shield Bubble](https://skulitom.itch.io/magic-shield-bubble-pixel-fx) · Skulitom · CC0 · [docs/vfx/samples/4.gif](https://img.itch.zone/aW1nLzMyMDI3Mzg4LmdpZg==/original/VKj9y5.gif)
- 12 [Pixel Art Explosion Sprite Sheet](https://skulitom.itch.io/pixel-art-explosion-sprite-sheet) · Skulitom · CC0 · [docs/vfx/samples/12.gif](https://img.itch.zone/aW1hZ2UvNTM0NzU5NC8zMjE1NDMxMi5naWY=/original/oY%2FtrR.gif)
- 02 [Sword Slash](https://skulitom.itch.io/sword-slash-pixel-fx) · Skulitom · CC0 · [docs/vfx/samples/2.gif](https://img.itch.zone/aW1nLzMyMDI3NTIyLmdpZg==/original/F8xBrs.gif)
- 03 [Dizzy Stars](https://skulitom.itch.io/dizzy-stars-pixel-fx) · Skulitom · CC0 · [docs/vfx/samples/3.gif](https://img.itch.zone/aW1nLzMyMzkwOTM1LmdpZg==/original/0m0RWa.gif)
- 09 [Free pixel effects and sounds for game jams](https://skulitom.itch.io/free-pixel-fx-and-sounds-for-jams) · Skulitom · CC0 · [docs/vfx/samples/9.gif](https://img.itch.zone/aW1nLzMxNzMwNTYxLmdpZg==/original/li2yDX.gif)
- 01 [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) · nerijs / Studio Deimos · CC0 · [docs/vfx/samples/1.gif](https://img.itch.zone/aW1hZ2UvNDg2MTYxMi8zMzkwOTM1OS5naWY=/original/CuCnxv.gif)
- 05 [Magic Spell Particles](https://bobkingg.itch.io/magic-spell-particles) · bobkingg · CC0 · [docs/vfx/samples/5.gif](https://img.itch.zone/aW1hZ2UvNTIwMjc3My8zMTE2NzY2NS5naWY=/original/nYjhM6.gif)
- 11 [Free Pixel Gun Effects](https://cs5475.itch.io/free-pixel-gun-effects) · cs5475 · CC0 · [docs/vfx/samples/11.gif](https://img.itch.zone/aW1nLzMyNTk1Mjc5LmdpZg==/original/8vFAhE.gif)
- 07 [Spellspark Free](https://khurdbeen.itch.io/spellspark-free) · khurdbeen · CC0 · [docs/vfx/samples/7.gif](https://img.itch.zone/aW1nLzMyOTc4ODg2LmdpZg==/original/rH50M8.gif)
- 13 [Xianxia Pixel Pack](https://willyee.itch.io/xianxia-pixel-pack) · willYEE · CC0 · [docs/vfx/samples/13.gif](https://img.itch.zone/aW1hZ2UvNTA0MDM5MS8zMDQ1NDI0OS5naWY=/original/%2B3H8Lk.gif)
- 08 [Spellspark Fire Free](https://khurdbeen.itch.io/spellspark-fire-free) · khurdbeen · CC0 · [docs/vfx/samples/8.gif](https://img.itch.zone/aW1nLzMzMTk0NTI3LmdpZg==/original/LkMz8Z.gif)
- 10 [Pixel Burst FX Lite](https://scrappystudio.itch.io/pixel-burst-fx-lite) · scrappystudio · CC0 · [docs/vfx/samples/10.gif](https://img.itch.zone/aW1hZ2UvNTM4NTQ5OS8zMjQxNDk4MS5naWY=/original/mAR8cz.gif)
