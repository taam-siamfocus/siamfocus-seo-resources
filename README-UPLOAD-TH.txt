วิธีอัปโหลดไฟล์ชุดอัปเดต

1) แตกไฟล์ ZIP
2) เข้า Repository https://github.com/taam-siamfocus/siamfocus-seo-resources
3) Upload ไฟล์และโฟลเดอร์ทั้งหมดจากภายในโฟลเดอร์นี้ไปที่ Root ของ branch main
4) ยืนยันการ Replace ไฟล์ index.html เดิม หาก GitHub ถาม
5) Commit changes
6) รอ GitHub Actions: pages build and deployment ให้สำเร็จ

ไฟล์หลัก:
- index.html: หน้าแรกใหม่ มีลิงก์ไปบทความ HTML
- articles/: บทความ HTML แยก 4 หน้า พร้อม Title, Description, Canonical และ Article JSON-LD
- sitemap.xml: Sitemap หน้าแรกและบทความ 4 หน้า
- robots.txt: อนุญาตให้ crawler เข้าถึงและชี้ไป Sitemap

หลังเผยแพร่:
- เปิด https://taam-siamfocus.github.io/siamfocus-seo-resources/sitemap.xml เพื่อตรวจว่า XML แสดงได้
- เพิ่ม URL Prefix property ใน Google Search Console: https://taam-siamfocus.github.io/siamfocus-seo-resources/
- ยืนยัน ownership ด้วย HTML file หรือ HTML tag ตามวิธีที่ Search Console แสดง
- ส่ง sitemap.xml ในเมนู Sitemaps

หมายเหตุ: การยืนยัน Google Search Console ต้องทำโดยเจ้าของบัญชี Google และไม่มีการรับประกันว่า Google จะจัดทำดัชนีทุก URL
