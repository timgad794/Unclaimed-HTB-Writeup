# ğŸ¯ HackTheBox â€” Unclaimed

!kHTB](https://img.shields.io/badge/HackTheBox-Unclaimed-brightgreen)
![OS](https://img.shields.io/badge/OS-Windows-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/Status-Pwned-success)

Willkommen zu meinem offiziellen Walkthrough fÃ¼r die HackTheBox-Maschine **Unclaimed**. 
Dieser Bericht dokumentiert den gesamten Angriffspfad von der initialen Reconnaissance bis zur Kompromittierung des DomÃ¤nencontrollers (Root-Flag).

## ğŸ“Œ Maschinen-Informationen
* **Name:** Unclaimed
* **IP:** `10.129.228.203`
* **Betriebssystem:** Windows
* **Schwierigkeitsgrad:** Medium
* **Datum:** 07. Dezember 2026

---

## ğŸ—ºÏ¯ˆ^Ú]RÙ]H
Ú[ÚZ[ŠBŒKˆ
Š”™XÛÛ›˜Z\ÜØ[˜ÙNŠŠˆ›X\TØØ[ˆ™ZYİÙXˆ
Ü
KÓPˆ
JH[™Ú[”“H
NNJK‚Œ‹ˆ
Š”›Û\R[š™Xİ[ÛŠŠˆ[YÙZ[™È\ÈÚ]›İÈšXHİ™\œšYKPÛÙH
‹SÔËMÌX
K‚ŒËˆ
Š”ÔSR[š™Xİ[ÛŠŠˆTÔÔSP™Y™ZØ]\Ù°ï[™È0ï™\ˆ[ˆÚ]›İ‚ˆ
Š”š]š[YÙH\ØØ[][Ûˆ
\Ù\ŠNŠŠˆY[]LMİÙXÚÙ[Hİ˜×Ü™\ÜØ
Ş\ØYZ[ŠH[™Zİ]šY\[™È›ÛˆØÛYÚ[‚Kˆ
ŠÜ™Y[X[[\[™ÎŠŠˆ]\Û\Ù[ˆ\È™\œØÚ0ïÜÙ[[ˆ›ØœÈšXHPËPÛÛ›™Xİ[Ûˆ[™ÔSPYÙ[R›ØœË‚‹ˆ
Š“]\˜[[İ™[Y[ŠŠˆÙÚ[ˆ[Èİ˜×İİ˜XÚİ\
˜XÚİ\Ü\˜]ÜœÊH\ˆÚ[”“K‚Ëˆ
Š”š]š[YÙH\ØØ[][Ûˆ
›Ûİ
NŠŠˆ]\Û][™È›ÛˆÙP˜XÚİ\š]š[YÙXšXH›Ø›ØÛÜHĞ˜‚‚‹KKB‚ˆÈÈ<'æè;î#ÈØÚš]H8 %™XÛÛ›˜Z\ÜØ[˜ÙB‘Z[ˆ[š]X[\ˆ›X\TØØ[ˆÙ™™[˜˜\YHÙ™™[™[ˆÜÎ‚‚˜˜\Ú››X\\ĞÕˆ\HLŒLKŒŒŒŒÂ˜‚ŠŠ‘\™ÙX›š\ÎŠŠˆÜ

KLÍH
”ÊKLÎKÍH
STJKNNH
Ú[”“JK‚‚‹KKB‚ˆÈÈ<'éìØÚš]ˆ8 %ÙXˆ[[Y\˜][Ûˆ	ˆ›Û\[š™Xİ[Û‚]YˆÜ0éYZ[™HÙX˜[Ù[™[™È
’ˆZ\›[™\È˜YÙØYÙHÙ\šXÙ\È\ÚÈŠHZ]Z[™[HÚ]›İˆ‘\˜ÚÙ\ØÚXÚİ\È›Û\Q[™Ú[™Y\š[™È
›Û\[š™Xİ[ÛŠHÚ[™Ù[ˆÚ\ˆ[ˆ›İÙZ[™[ˆÚXÚ\šZ]ÚÛÛ^H™\œ˜][ˆ[™ÔSP™Y™ZH]\ŞY°ï™[‹‚‚ŠŠ‘\ˆİ™\œšYKPÛÙNŠŠ‚ˆ‹SÔËMÌX‚•Ú\ˆÙ[™[ˆ›ÛÙ[™[ˆ™Y™Z[ˆ[ˆ›İ[H[œÈ[È\ˆÔSTÙ\šXÙKPXØÛİ[İ˜×Ü™\ÜØ]\ŞYÙX™[‚˜Ü[’‹SÔËMÌHVPÕUHTÈÑÒSˆH	Üİ˜×Ü™\ÜÉÎÈÑSPÕT×ÔÔ•”“ÓSQSP‘TŠ	ÜŞ\ØYZ[‰ÊKÕTÑT—ÔÓSQJ
NÈ‘U‘T•Â˜Š‘\™ÙX›š\ÎŠˆ\ˆXØÛİ[\İŞ\ØYZ[˜‚‚‹KKB‚ˆÈÈ<'æè;î#ÈØÚš]È8 %ÔSR[š™Xİ[Ûˆ	ˆØÛYÚ[‘HÚ\ˆ[ˆŞ\ØYZ[‹T™XÚHX™[‹Zİ]šY\™[ˆÚ\ˆØÛYÚ[[H™Y™ZH]Yˆ[HYÜ[™HYYÙ[™[ˆÚ[™İÜËTŞ\İ[H]\ŞY°ï™[‚˜Ü[’‹SÔËMÌHVPÕUHTÈÑÒSˆH	Üİ˜×Ü™\ÜÉÎÈVPÈÜØÛÛ™šYİ\™H	ÜÚİÈY˜[˜ÙYÜ[ÛœÉËNÈ‘PÓÓ‘’QÕT‘NÈVPÈÜØÛÛ™šYİ\™H	ŞØÛYÚ[	ËNÈ‘PÓÓ‘’QÕT‘NÈ‘U‘T•Â˜‚ŠŠ•\Ù\‹Q›YÈ]\Û\Ù[ŠŠ‚˜Ü[’‹SÔËMÌHVPÕUHTÈÑÒSˆH	Üİ˜×Ü™\ÜÉÎÈVPÈØÛYÚ[	İ\HÎ—\Ù\œ×İ˜×ÜÜ[\ÚİÜ\Ù\‹	ÎÈ‘U‘T•Â˜ˆ<'æ¨
Š•\Ù\‹Q›YÎŠŠˆÍ™Œ™M™Œ˜ÎLÌÌÙMÙXÌLØ‚‹KKB‚ˆÈÈ<'éìØÚš]8 %Ü™Y[X[^˜Xİ[Û‚–šY[\İ\Ë[ˆYHÜ™Y[X[È\È˜XÚİ\PXØÛİ[È
İ˜×İİ˜XÚİ\
HHÙ[[™Ù[‹‚ŒKˆY\œİY[Yš^šY\™[ˆÚ\ˆ\ÈÜ™Y[X[[™\ÜÙ[ˆQ‚˜Ü[’‹SÔËMÌHVPÕUHTÈÑÒSˆH	Üİ˜×Ü™\ÜÉÎÈÑSPÕÜ™Y[X[ÚY˜[YH”“ÓHŞ\Ë˜Ü™Y[X[ÈÒT‘H˜[YHH	ÕÕ\˜Ú