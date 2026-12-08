# Panduan Dasar, Mekanik, & Playbook Dota 2

## Game General

Dota 2 adalah game MOBA 3 lane tanpa sistem cermin (*non-mirror*) pada tiap timnya. Tidak seperti MOBA lain yang selalu menempatkan pemain di pojok kiri bawah, sudut pandang kamera di Dota 2 tetap sama dari tim mana pun kamu bermain.

> **Catatan Sudut Pandang:** Karena perspektif kamera tidak dibalik (*non-mirror*), sudut pandang (*camera angle*) saat bermain di tim atas (Dire) akan terasa sedikit lebih sempit ke arah bawah layar karena posisi HUD berada di bagian bawah.

---

## Team

Pembagian tim di Dota 2 terdiri dari:
* **Radiant** yang berada di pojok kiri bawah (hijau)
* **Dire** yang berada di pojok kanan atas (merah)

Cara mengetahui posisi timmu saat fase *drafting* (setelah *accept* dan masuk lobi) adalah melihat deretan slot hero di HUD bagian atas: jika berada di sebelah kiri maka kamu tim **Radiant**, dan jika di sebelah kanan maka kamu tim **Dire**.

---

## Lane

Dota 2 memiliki 3 lane: **Safe lane**, **Mid lane**, dan **Offlane**. Letaknya berbeda pada tiap tim:
* **Radiant:** Safe lane di bawah, Mid di tengah, dan Offlane di atas.
* **Dire:** Safe lane di atas, Mid di tengah, dan Offlane di bawah.

Akibat tata letak asimetris ini, lawanmu di *Side lane* bukanlah role yang sama. Jika kamu bermain Safe lane di Radiant (bawah), lawanmu adalah Offlaner dan Soft Support dari tim Dire. Satu-satunya lane yang mempertemukan role identik (1v1) adalah **Mid lane**.

> **Mengapa disebut Safe Lane vs Hard Lane (Offlane)?** Di *Safe lane*, jarak dari *Tower Tier-1* ke titik pertemuan *creep* (*equilibrium*) lebih dekat dan akses ke hutan (seperti *small camp* untuk *pulling*) lebih terlindungi. Sebaliknya, *Offlane* disebut *Hard lane* karena jarak ke tower sendiri jauh lebih panjang sehingga lebih rawan terkena *gank*.

---

## Role & Position Priority (Pos 1–5)

Setiap tim terdiri dari 5 pemain dengan pembagian **3 Core** (prioritas *farming* dan *last hit*) dan **2 Support** (*warding*, *harassing*, *stacking/pulling*, dan rotasi).

| Position | Role | Lane Utama | Tugas Inti & Kebiasaan High-MMR |
| --- | --- | --- | --- |
| **Pos 1** | **Hard Carry** | Safe Lane | Prioritas resource tertinggi. Jaga equilibrium di early game (50+ LH menit 10), tinggalkan *Dead Lane* setelah menit 10–15 untuk farm di Triangle/Offlane (*Wave-to-Camp*), lalu eksekusi perang setelah item *spike* (seperti BKB) siap. |
| **Pos 2** | **Mid Laner** | Mid Lane | Mengendalikan tempo permainan (*tempo setter*). Kontrol *Water Rune* (02:00, 04:00) dan *Power Rune* (06:00+). **Jangan menunggu Tower Mid hancur** untuk rotasi; bergeraklah saat mencapai Level 6, mendapatkan Power Rune kuat, atau memakai TP untuk membalas *dive* musuh di side lane. |
| **Pos 3** | **Offlaner** | Offlane | Mengganggu farm Carry musuh, menghancurkan Tower Tier-1 Safe lane lawan seawal mungkin untuk menciptakan *Dead Lane* bagi mereka, serta membeli item inisiasi/aura (Blink Dagger, Vanguard, Pipe, Crimson) bukan bermain seperti Hard Carry kedua. |
| **Pos 4** | **Soft Support** | Offlane | Memblokir *small camp* musuh, menjaga *hard camp* sendiri terbuka untuk *pull*, mengawal *Power Rune* 06:00 untuk Mid, mencuri *Shrine of Wisdom* musuh di 07:00, dan menginisiasi rotasi *Smoke of Deceit*. |
| **Pos 5** | **Hard Support** | Safe Lane | Jauh melampaui sekadar *babysitting* Carry: mengatur *half-pull* di detik `:15`/`:45`, mengkontes *Healing Lotus* (03:00, 06:00), melakukan rotasi lintas peta lewat *Twin Gate*, menjaga *vision* area aman Carry, dan mengamankan *Shrine of Wisdom* tim di 07:00. |

### Aturan Pengecualian Position
Jika kamu bermain Offlaner (Pos 3) dan ada *jungle camp* di dekat Mid Laner (Pos 2), prioritaskan camp tersebut untuk Mid Laner. Pengecualiannya adalah ketika timer hampir menyentuh menit bulat (sekitar detik `:50` ke atas) sehingga camp akan segera *respawn*, atau ketika core dengan prioritas lebih tinggi **tidak** berada di dekatmu. Di pertengahan hingga akhir game, prioritas ini juga fleksibel (misalnya Pos 1/Pos 2 mengalah jika Pos 3 hanya kurang sedikit gold menuju *Blink Dagger*).

---

## Game Mechanics

### Objektif & Timer Peta (Patch 7.38–7.42)

* **Bounty Rune:** Muncul di menit **00:00** (4 rune: 2 di sungai + 2 di jungle) lalu setiap **4 menit** (`04:00`, `08:00`, dst.) di area jungle masing-masing tim dan tidak hilang bila belum diambil.
* **[Mid] Water Rune:** Muncul di kedua sisi sungai Mid pada menit **02:00** dan **04:00** (efektif untuk mengisi Bottle).
* **[Mid] Power Rune:** Mulai menit **06:00**, muncul 1 rune acak di salah satu sisi sungai setiap **2 menit** (*Amplify Damage, Arcane, Haste, Illusion, Invisibility, Regeneration, Shield*).
* **[Side Lane] Healing Lotus Pool:** Muncul setiap **3 menit** (maksimal 6 stack per kolam). Berdiri dalam radius 350 unit untuk memetik; pengambilan terhenti jika ada hero musuh di dalam radius kolam. Berkembang menjadi *Great* dan *Greater Lotus* di *late game*.
* **Flagbearer & Catapult (Siege) Wave:** *Flagbearer Creep* mulai muncul di menit **02:00** setiap 60 detik (memberi bonus aura regen dan gold area). *Catapult Wave* muncul tiap **5 menit** (`05:00`, `10:00`, dst.) untuk timing *push* tower.
* **[Side Lane / Offlane Jungle] Shrine of Wisdom:** Menggantikan Wisdom Rune sejak Patch 7.38. Aktif tiap **7 menit** (`07:00`, `14:00`, dst.). Hero harus berdiri di radius 300 unit hingga selesai terisi (jeda jika ada musuh), lalu memberikan XP besar kepada pengambil dan rekan satu tim dengan XP terendah.
* **Roshan Pit:** Ada sejak 00:00 di **Bottom River Pit**, lalu mulai menit **15:00** berpindah antara Top dan Bottom pit sungai setiap 5 menit mengikuti siklus Siang/Malam. *Respawn* antara **8 sampai 11 menit** setelah mati (menjatuhkan *Aegis of the Immortal*, lalu *Cheese*, *Refresher Shard*, atau *Aghanim's Blessing* pada kill berikutnya).
* **Tormentor & Neutral Items:** Terdapat 1 Tormentor aktif di sudut peta yang berlawanan dengan lokasi Roshan aktif, muncul mulai menit **15:00** (Patch 7.42) atau **20:00** (Patch 7.39–7.41) dengan *respawn* 10 menit dan menjatuhkan *Aghanim's Shard* bagi hero ber-net worth terendah. *Neutral Items* menggunakan sistem *Madstone* & Tier bertahap.

### Efisiensi Peta, Creep Equilibrium & Timing

* **Creepwave Spawn & Pertemuan Lane:** Creep muncul tiap **30 detik** (`:00` dan `:30`). Di **Mid lane**, wave bertemu di sungai sekitar **19–20 detik** setelah *spawn*. Di **Side lane** (Safe lane dan Offlane), wave bertemu sekitar **28–30 detik** setelah *spawn* (tepat saat gelombang baru muncul di base). Hingga menit **07:30**, creep Safe lane sedikit dipercepat dan creep Offlane sedikit diperlambat agar pertemuan awal lebih dekat ke tower Safe lane.
* **Jungle Camp & Stacking:** *Jungle camp* muncul tiap **1 menit** (`01:00`, `02:00`, dst.) apabila kotak *spawn* kosong dari unit. Untuk melakukan *stack*, serang creep pada detik **:53 sampai :55** lalu tarik keluar kotak *spawn*.
* **Pulling Side Lane:** Tarik *Small Camp* Safe lane di detik **:15 atau :45**. Gunakan *half-pull* (hanya menarik 2 creep terakhir) bila ingin membersihkan sebagian creep sendiri tanpa mendorong wave kembali ke arah tower musuh.
* **Twin Gates, Water Streams & Outpost:** *Twin Gates* di pojok kiri atas dan kanan bawah peta menghubungkan Safe lane dan Offlane sejak menit 00:00. *Water Streams* di side lane memberi bonus kecepatan gerak saat berjalan searah arus. *Outpost* di *main jungle* musuh dapat direbut setelah salah satu Tower Tier-2 mereka hancur untuk membuka *vision* dan titik *Teleport*.
* **Siklus Siang / Malam:** Berganti tiap **5 menit** (`00:00` Siang, `05:00` Malam, `10:00` Siang, dst.). Saat malam, jarak pandang (*vision*) hero menyempit sehingga ideal untuk rotasi *gank*.

---

## Playbook Coach (Referensi BalloonDota & PainDota)

### 1. Kerangka DPSP (*DotA Phases Step-by-Step Process*, BalloonDota)
1. **Fase Laning (00:00–10:00):** Fokus memenangkan ekonomi *regen* (habiskan Tango/Salve musuh tanpa mati konyol) dan kendalikan *equilibrium* memakai *Creep Aggro* (klik kanan hero lawan dalam radius 500 unit).
2. **Fase Transisi & Dead Lane (10:00–18:00):** Ketika Tower Tier-1 Safe lane terancam atau jatuh, lane tersebut menjadi **Dead Lane**. Carry wajib pindah ke *Ancient Triangle* dan sisi Offlane tim sendiri (atau lewat *Twin Gate*), sementara hero yang sulit dibunuh hanya mendorong *Dead Lane* sebentar lalu mundur.
3. **Fase Mid-Game & Area Control (18:00–30:00):** Hindari *gank* acak tanpa objektif. Selalu dorong creepwave terlebih dahulu (*Shove Wave First*) sebelum menggunakan *Smoke of Deceit*, memasang ward objektif (45–60 detik sebelum Roshan/T2), dan memaksa perang hanya saat item *power spike* (BKB/Blink/Manta) selesai.
4. **Fase Late Game & High Ground (30:00+):** Jangan naik ke *High Ground* musuh tanpa *Aegis* dan keunggulan angka (*pick-off*). Terapkan *Map Starvation* (kuasai 3 lane dan seluruh jungle lawan) dan selalu sisakan gold untuk **Buyback** sebelum teamfight penentuan.

### 2. Sistem Prioritas Laning & Farming Pattern (PainDota)
* **Urutan Prioritas di Lane:**
  1. Amankan **Ranged / Flagbearer Creep** (XP terbesar, gunakan skill bila perlu).
  2. Ambil **Last Hit Melee Creep** yang aman (target Carry: 50+ LH di 10:00, 180–250+ LH di 20:00).
  3. **Deny** creep sekutu untuk memotong XP lawan dan menahan posisi lane.
  4. **Harass / Trade Hit** hanya ketika tidak ada creep yang sekarat.
* **Pola Wave-to-Camp (Anti Dead Time):** Satu *creepwave* lane memberi gold dan XP jauh lebih besar daripada satu camp jungle biasa sekaligus mendorong peta. Bersihkan *wave* dengan cepat, putar ke *Triangle* atau 1–2 camp terdekat, lalu kembali menangkap *wave* berikutnya tanpa waktu jalan sia-sia.

---

## Mikro & Makro

* **Mikro** adalah kemampuan mekanis jari, refleks, dan penguasaan teknis hero dalam jarak dekat (*skirmish* maupun *teamfight*).
* **Makro** adalah pemahaman permainan (*game sense*), pembacaan peta (*map awareness*), tempo, dan strategi jangka panjang untuk menghancurkan Ancient musuh.

Menguasai **Makro** adalah kunci konsistensi kemenangan karena Mikro akan terlatih secara alami seiring jam terbang bermain satu hero/role, sedangkan Makro menuntut kesadaran aktif serta evaluasi lewat **review replay kekalahan** untuk memutus kebiasaan *autopilot*.

### Layer Mikro (Urutan Termudah ke Tersulit)
1. **Last Hitting & Denying:** Ketepatan timing memukul creep dengan prioritas Ranged dan Flagbearer.
2. **Creep Aggro & Tower Aggro Reset:** Menarik creep mendekat dan melepas target tower dengan A-click ke creep sekutu.
3. **Skill Execution & Item Combo:** Kecepatan dan akurasi menekan urutan skill serta item aktif (contoh: Blink → Hex → stun berantai).
4. **Item & Cooldown Checking:** Mengklik hero musuh setiap terlihat di peta untuk mengecek isi tas mereka (*Blink, BKB, Ward*) sebelum menginisiasi perang.
5. **Animation Canceling & Turn Rate:** Membatalkan *backswing* setelah serangan/skill agar lebih cepat bergerak (*orb-walking*) dan memperhitungkan waktu putar badan hero.
6. **Dodging & Positioning (Teamfight):** Menghindari proyektil dengan *Manta Style*, *Eul's Scepter*, atau *Blink*, serta menjaga jarak aman.
7. **Tread Switching & Resource Efficiency:** Mengubah *Power Treads* ke Intelligence sebelum mengeluarkan skill, lalu mengembalikannya ke Strength/Agility.
8. **Multi-Unit Micro-management:** Mengendalikan unit ganda atau ilusi secara paralel menggunakan *control groups* (Naga Siren, Chen, Enchantress, Meepo).

### Layer Makro (Urutan Termudah ke Tersulit)
1. **Map Awareness & Kebiasaan Minimap:** Memantau minimap setiap 3–5 detik dan sadar saat musuh menghilang dari lane.
2. **Lane Equilibrium & Wave Control:** Menjaga posisi pertemuan creep di dekat tower sendiri melalui *deny* dan *half-pull*.
3. **Objective Gaming & Disiplin Timer:** Mengatur rotasi ke Rune, Healing Lotus, Catapult, Shrine of Wisdom, Tormentor, dan Roshan.
4. **Farming Patterns & Eliminasi Dead Time:** Menjalankan ritme *Wave-to-Camp* dan menghindari berjalan kosong di hutan tanpa tujuan.
5. **Power Spikes, Tempo & Fight vs Farm:** Memahami momen tim terkuat (misal BKB atau Blink selesai) untuk memaksa perang, serta kapan harus menghindar sambil farming.
6. **Dead Lane & Split Pushing (Area Control):** Meninggalkan *Dead Lane* setelah menit 10–15 dan mendorong wave di sisi berlawanan untuk memecah formasi lawan.
7. **Vision Control, Smoke of Deceit & Rotasi:** Memasang ward berbasis objektif dan bergerak bersama tim menggunakan *Smoke* untuk *pick-off* atau mengambil Roshan.
8. **Drafting, Reactive Itemization & Buyback Management:** Memilih hero sesuai sinergi/counter, membeli item reaktif (*BKB, Vessel, Force Staff*), serta disiplin menyimpan gold *Buyback* di menit 35+.
