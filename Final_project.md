
ตัวแอพนี้สามารถ
- เพิ่มรายรับรายจ่ายแบบทั่วไป 
- เพิ่มเป้าหมายกับสิ่งที่เราอยากได้หรือต้องการซื้อ 
- พร้อมฟังก์ชั่นเสริมการแปลงค่าเงินจาก USD เป็นค่าเงินอื่นๆ


หน้า splash screen ซึ่งเป็นหน้าแรกของแอพ (โชว์ Logo แอพ)

![](https://www.img.in.th/images/fd850f7ce8c228b1eacd04deeed3d266.md.png)


หน้า Intro screen ของแอพ เป็นการกล่าวการต้อนรับ User และเกริ่นนำว่าแอพทำอะไรได้บ้าง

![](https://www.img.in.th/images/9dbb2bbd3c6129dc1f6c0f5dce231239.md.png)

เมื่อเข้าถึงหน้าแรกของแอพ จะเป็นหน้าเพิ่มรายรับ-รายจ่าย

![](https://www.img.in.th/images/f8834e10d3f4b859f6c33a807c6aaca2.md.jpg)

เมื่อกดเพิ่มรายรับก็จะมีปุ่มเพิ่มรายรับด้านล่าง พร้อมกับ function เครื่องคิดเลขแบบมินิให้

![](https://www.img.in.th/images/8589fa25d056ee9408d2c32a4d1a3ffc.md.jpg)

หน้านี้จะให้ user เลือกประเภทรายรับตามที่ list ไว้ให้ (สามารถเปลี่ยน listview เป็น gridview ได้ แล้วแต่ user ต้องการ)

![](https://www.img.in.th/images/5c6cdaf81da780f2f5913b2fef15a9a4.md.jpg)

ตัวอย่างภาพเมื่อกดเพิ่มรายรับรายจ่ายแล้ว

![](https://www.img.in.th/images/bd2e1633e9e21ff2f6153df0544c1087.md.png)

สามารถกดไปดูยอดรวมของรายรับ-รายจ่ายได้ พร้อมกับแยกประเภทรายรับ-รายจ่ายไว้ให้ (สามารถแก้ไขหรือลบ task ได้)

![](https://www.img.in.th/images/da6eca9f41dba0b0310785e682ab7479.md.jpg)

หน้าตั้งเป้าหมาย เมื่อ user กดปุ่มเขียนก็จะมีฟอร์มรายละเอียดให้กรอก และเลือกรูป user สามารถเพิ่มเงินต่อจากเดิมหรือลบ task ได้

![](https://www.img.in.th/images/d6a8515033715f104037289b69456e51.md.png)

หน้าการแปลงค่าเงิน ซึ่งเป็นฟังก์ชั่นเสริมของแอพนี้ (ใช้ API ร่วมด้วย ต้องต่อ Internet)

![](https://www.img.in.th/images/766861989651717c5601f4c3cabc4de5.md.png)

สรุป APIs ที่ใช้งาน ประกอบไปด้วย
- [http://fixer.io/](http://fixer.io/) หรือ ลิ้งที่เอาไปใช้งาน [https://api.fixer.io/latest?base=USD](https://api.fixer.io/latest?base=USD)
- ตัวอย่าง parameter ต่าง ๆ ที่ส่งไปยัง API

![](https://www.img.in.th/images/39b17848f420f0366429eb460edfdedf.md.png)

![](https://www.img.in.th/images/86616fb336ed6dca6333466361b3cd92.md.png)

- ตัวอย่างของ response ของ API

ค่าที่ได้จะเป็นค่าที่เป็นค่าที่เปลี่ยนแปลง real time ซึ่งต้องใช้ internet ในการติดต่อข้อมูล ผลลัพธ์ที่ได้ก็จะเป็นดังนี้

![](https://www.img.in.th/images/766861989651717c5601f4c3cabc4de5.md.png)

เมื่อกดไปที่ตัว list ถ้าเราอยากแปลงจากค่า USD เป็นค่าอื่นๆ ก็สามารถพิมพ์ค่าเงินของ USD ลงไปได้เลย

![](https://www.img.in.th/images/3dec4fc5b1745e32011fe4ad5f91a63c.md.jpg)

ลิ้งค์ที่อยู่ไฟล์ apk ใน github

[https://github.com/bdloner/final_project_android/tree/master/MoneyGrow/app/release](https://github.com/bdloner/final_project_android/tree/master/MoneyGrow/app/release)

ลิ้งค์ที่อยู่ตัวแอพใน google play store

[https://play.google.com/store/apps/details?id=kmitl.moneygrow.bdloner.moneygrow&hl=th](https://play.google.com/store/apps/details?id=kmitl.moneygrow.bdloner.moneygrow&hl=th)

VDO สำหรับการนำเสนอ feature ต่าง ๆ ของ app + Review บุคคลอื่นๆที่ไม่เคยใช้แอพ

- [https://youtu.be/Bnf0yZIhGWU](https://youtu.be/Bnf0yZIhGWU)