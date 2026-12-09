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
| **Pos 1** | **Hard Carry** | Safe Lane | Prioritas resource tertinggi. Jaga equilibrium di early game (50+ LH menit 10), terapkan pola *Hit-and-Run Wave Shoving* bersama *Home Jungle* dan *Twin Gate* tepi luar peta (*Wave-to-Camp*), lalu eksekusi perang setelah item *spike* (seperti BKB) siap. |
| **Pos 2** | **Mid Laner** | Mid Lane | Mengendalikan tempo permainan (*tempo setter*). Kontrol *Water Rune* (02:00, 04:00) dan *Power Rune* (06:00+). **Jangan menunggu Tower Mid hancur** untuk rotasi; bergeraklah saat mencapai Level 6, mendapatkan Power Rune kuat, atau memakai TP untuk membalas *dive* musuh di side lane. |
| **Pos 3** | **Offlaner** | Offlane | Mengganggu farm Carry musuh, menghancurkan Tower Tier-1 Safe lane lawan seawal mungkin untuk mengambil kendali *Home Jungle* mereka, serta membeli item inisiasi/aura (Blink Dagger, Vanguard, Pipe, Crimson) bukan bermain seperti Hard Carry kedua. |
| **Pos 4** | **Soft Support** | Offlane | Memblokir *small camp* musuh, menjaga *hard camp* sendiri terbuka untuk *pull*, mengawal *Power Rune* 06:00 untuk Mid, mencuri *Shrine of Wisdom* musuh di 07:00, dan menginisiasi rotasi *Smoke of Deceit*. |
| **Pos 5** | **Hard Support** | Safe Lane | Jauh melampaui sekadar *babysitting* Carry: mengatur *half-pull* di detik `:15`/`:45`, mengkontes *Healing Lotus* (03:00, 06:00), melakukan rotasi lintas peta lewat *Twin Gate*, menjaga *vision* area aman Carry, dan mengamankan *Shrine of Wisdom* tim di 07:00. |

### Aturan Pengecualian Position
Jika kamu bermain Offlaner (Pos 3) dan ada *jungle camp* di dekat Mid Laner (Pos 2), prioritaskan camp tersebut untuk Mid Laner. Pengecualiannya adalah ketika timer hampir menyentuh menit bulat (sekitar detik `:50` ke atas) sehingga camp akan segera *respawn*, atau ketika core dengan prioritas lebih tinggi **tidak** berada di dekatmu. Di pertengahan hingga akhir game, prioritas ini juga fleksibel (misalnya Pos 1/Pos 2 mengalah jika Pos 3 hanya kurang sedikit gold menuju *Blink Dagger*).

---

## Game Mechanics

### Objektif & Timer Peta (Patch 7.42 / 7.42a)

* **Bounty Rune:** Muncul di menit **00:00** (4 rune: 2 di sungai + 2 di jungle) lalu setiap **4 menit** (`04:00`, `08:00`, dst.) di area jungle masing-masing tim dan tidak hilang bila belum diambil.
* **[Mid] Water Rune:** Muncul di kedua sisi sungai Mid pada menit **02:00** dan **04:00** (efektif untuk mengisi Bottle).
* **[Mid] Power Rune:** Mulai menit **06:00**, muncul 1 rune acak di salah satu sisi sungai setiap **2 menit** (*Amplify Damage, Arcane, Haste, Illusion, Invisibility, Regeneration, Shield*).
* **[Side Lane] Healing Lotus Pool:** Muncul setiap **3 menit** (maksimal 6 stack per kolam). Berdiri dalam radius 350 unit untuk memetik; pengambilan terhenti jika ada hero musuh di dalam radius kolam. Berkembang menjadi *Great* dan *Greater Lotus* di *late game*.
* **Flagbearer & Catapult (Siege) Wave:** *Flagbearer Creep* mulai muncul di menit **02:00** setiap 60 detik (memberi bonus aura regen dan gold area). Di Patch 7.42, *Flagbearer* muncul setiap *wave* sejak menit **30:00** dan Ranged creep tambahan muncul sejak menit **35:00**; jumlah melee tidak bertambah lagi di 30:00.
* **[Side Lane / Offlane Jungle] Shrine of Wisdom:** Aktif tiap **7 menit** (`07:00`, `14:00`, dst.) dengan skaling XP `200 + 200` per klaim berikutnya (Patch 7.42). Hero harus berdiri di radius 300 unit hingga selesai terisi (jeda jika ada musuh), lalu memberikan XP besar kepada pengambil dan rekan satu tim dengan XP terendah.
* **Roshan Pit:** Ada sejak 00:00 di **Bottom River Pit**, lalu mulai menit **15:00** berpindah antara Top dan Bottom pit sungai setiap 5 menit mengikuti siklus Siang/Malam. Di Patch 7.42, timer *respawn* berkurang 1 menit setiap kali Roshan mati hingga minimal **5 menit** (*Aegis of the Immortal*, *Cheese*, *Refresher Shard*, atau *Aghanim's Blessing*).
* **Tormentor & Neutral Items:** Terdapat 1 Tormentor aktif di sudut berlawanan dengan lokasi Roshan aktif, muncul mulai menit **15:00** (*barrier* 4.000, *respawn* 10 menit). Selalu menjatuhkan ***Greater Horn of Battle*** (memanggil *Super/Mega Creep*) dan mulai kill ke-2 menjatuhkan *Aghanim's Shard* bagi tim. *Neutral Items* menggunakan sistem *Madstone* & Tier bertahap.

### Efisiensi Peta, Creep Equilibrium & Timing

* **Creepwave Spawn & Pertemuan Lane:** Creep muncul tiap **30 detik** (`:00` dan `:30`). Di **Mid lane**, wave bertemu di sungai sekitar **19–20 detik** setelah *spawn*. Di **Side lane** (Safe lane dan Offlane), wave bertemu sekitar **28–30 detik** setelah *spawn* (tepat saat gelombang baru muncul di base). Hingga menit **07:30**, creep Safe lane sedikit dipercepat dan creep Offlane sedikit diperlambat agar pertemuan awal lebih dekat ke tower Safe lane.
* **Jungle Camp & Stacking:** *Jungle camp* muncul tiap **1 menit** (`01:00`, `02:00`, dst.) apabila kotak *spawn* kosong dari unit. Untuk melakukan *stack*, serang creep pada detik **:53 sampai :55** lalu tarik keluar kotak *spawn*.
* **Pulling Side Lane:** Tarik *Small Camp* Safe lane di detik **:15 atau :45**. Gunakan *half-pull* (hanya menarik 2 creep terakhir) bila ingin membersihkan sebagian creep sendiri tanpa mendorong wave kembali ke arah tower musuh.
* **Twin Gates, Water Streams & Outpost:** *Twin Gates* di pojok kiri atas dan kanan bawah peta menghubungkan Safe lane dan Offlane sejak menit 00:00. *Water Streams* di side lane memberi bonus kecepatan gerak saat berjalan searah arus. *Outpost* di *main jungle* musuh dapat direbut setelah salah satu Tower Tier-2 mereka hancur untuk membuka *vision* dan titik *Teleport*.
* **Siklus Siang / Malam:** Berganti tiap **5 menit** (`00:00` Siang, `05:00` Malam, `10:00` Siang, dst.). Saat malam, jarak pandang (*vision*) hero menyempit sehingga ideal untuk rotasi *gank*.

---

## Playbook Taktis & Prioritas Permainan

### 1. Alur Keputusan 4 Fase Pertandingan
1. **Fase Laning (00:00–10:00):** Fokus memenangkan ekonomi *regen* (habiskan Tango/Salve musuh tanpa mati konyol) dan kendalikan *equilibrium* memakai *Creep Aggro* (klik kanan hero lawan dalam radius 500 unit).
2. **Fase Transisi & Hit-and-Run Wave (10:00–18:00):** Di Patch 7.42, *Twin Gate* dipindahkan ke tepi luar peta dan nilai gold *creep lane* jauh melebihi *neutral camp*. Carry tidak lagi terpaku menghindari satu lane selamanya, melainkan menggunakan pola *Hit-and-Run Wave*: bersihkan wave side lane saat info minimap jelas, putar ke *Home Jungle* & *Ancient Triangle*, serta manfaatkan *Twin Gate* untuk rotasi aman atau eksekusi **Tormentor** di menit **15:00** (*Greater Horn of Battle*).
3. **Fase Mid-Game & Area Control (18:00–30:00):** Hindari *gank* acak tanpa objektif. Selalu dorong creepwave terlebih dahulu (*Shove Wave First*) sebelum menggunakan *Smoke of Deceit*, memasang ward objektif (45–60 detik sebelum Roshan/T2), dan memaksa perang hanya saat item *power spike* (BKB/Blink/Manta) selesai.
4. **Fase Late Game & High Ground (30:00+):** Jangan naik ke *High Ground* musuh tanpa *Aegis* dan keunggulan angka (*pick-off*). Terapkan *Map Starvation* (kuasai 3 lane dan seluruh jungle lawan) dan selalu sisakan gold untuk **Buyback** sebelum teamfight penentuan.

### 2. Sistem Prioritas Laning & Farming Pattern
* **Urutan Prioritas di Lane:**
  1. Amankan **Ranged / Flagbearer Creep** (XP terbesar, gunakan skill bila perlu).
  2. Ambil **Last Hit Melee Creep** yang aman (target Carry: 50+ LH di 10:00, 180–250+ LH di 20:00).
  3. **Deny** creep sekutu untuk memotong XP lawan dan menahan posisi lane.
  4. **Harass / Trade Hit** hanya ketika tidak ada creep yang sekarat.
* **Pola Wave-to-Camp (Anti Dead Time):** Satu *creepwave* lane memberi gold dan XP jauh lebih besar daripada satu camp jungle biasa sekaligus mendorong peta. Bersihkan *wave* dengan cepat, putar ke *Triangle* atau 1–2 camp terdekat, lalu kembali menangkap *wave* berikutnya tanpa waktu jalan sia-sia.

---

## Mikro & Makro Berdasarkan Role (Pos 1–Pos 5)

* **Mikro** adalah kemampuan mekanis jari, refleks, trading di lane, dan penguasaan teknis hero dalam jarak dekat (*skirmish* maupun *teamfight*).
* **Makro** adalah pemahaman permainan (*game sense*), pembacaan peta (*map awareness*), tempo, rotasi, dan strategi jangka panjang untuk menghancurkan Ancient musuh.

Menguasai **Makro** adalah kunci konsistensi kemenangan karena Mikro terlatih alami seiring jam terbang memainkan suatu hero, sedangkan Makro menuntut kesadaran aktif serta evaluasi lewat **review replay kekalahan** untuk memutus kebiasaan *autopilot*. Karena setiap posisi memiliki tanggung jawab berbeda, berikut urutan 8 layer Mikro dan 8 layer Makro (dari termudah ke tersulit) untuk masing-masing role:

### Pos 1 — Hard Carry (Safe Lane)
**Mikro:**
1. **Last Hitting & Prioritization System:** Utamakan Ranged dan Flagbearer creep, lalu Last Hit melee aman, Deny, baru harass.
2. **Creep Aggro & Defensive Equilibrium:** Tarik melee creep musuh ke arah kita (radius 500 unit) agar aman dari Offlaner.
3. **Efisiensi Spell & Cleave Farming:** Atur posisi agar Cleave/spell area mengenai seluruh neutral creep sekaligus.
4. **Item, Cooldown & Kill-Threat Checking:** Klik hero lawan di minimap untuk mengecek Blink, BKB, atau Spirit Vessel.
5. **Animation Canceling & Attack-Move:** Batalkan *backswing* serangan (*orb-walking*) saat mengejar atau mundur.
6. **Tread Switching & Resource Efficiency:** Ubah *Power Treads* ke Intelligence sebelum casting spell farming, lalu ke Agility/Strength.
7. **Defensive Spell Dodging (Manta, BKB, Satanic):** Gunakan Manta Style untuk menepis silence/root/proyektil dan tekan BKB sebelum chain-stun.
8. **Target Prioritization & Illusion Micro:** Kirim ilusi untuk mendorong *side lane* berisiko atau scouting sambil menjaga hero asli aman.

**Makro:**
1. **Map Awareness & Threat Counting:** Hitung hero lawan di minimap; mundur ke *fog* jika 3+ musuh hilang.
2. **Lane Sustainability & Timing Meninggalkan Lane:** Pindah ke jungle/Offlane jika lane tidak aman atau mati dua kali sebelum menit 10.
3. **Ritme Wave-to-Camp (Anti Dead Time):** Utamakan *creepwave* lane daripada camp kecil (target 50+ LH menit 10, 180–250+ LH menit 20).
4. **Hit-and-Run Wave & Rotasi Twin Gate (Patch 7.42):** Alih-alih meninggalkan satu lane secara permanen, bersihkan wave luar secara cepat di bawah informasi minimap lalu pindah ke Home Jungle, Triangle, atau Twin Gate tepi peta.
5. **Disiplin Fighting vs Farming:** Hindari TP ke perang meragukan saat item kunci (Battle Fury/Manta/BKB) kurang dari 600 gold.
6. **Reactive Carry Itemization:** Pilih item sesuai ancaman (BKB, Nullifier, Silver Edge, Linken's Sphere).
7. **Aegis Timing & Disiplin High Ground:** Amankan Roshan dan dorong minimal 2 lane sebelum menyentuh Tower Tier-3 musuh.
8. **Map Starvation & Late-Game Buyback:** Kunci musuh di base dan selalu sisakan gold *Buyback* mulai menit 35 ke atas.

### Pos 2 — Mid Laner (Mid Lane)
**Mikro:**
1. **Block Creep 00:00 & High-Ground Miss:** Tahan gelombang creep pertama di tepi tanjakan tower sendiri agar lawan mengalami peluang *miss* 25%.
2. **Double-Wave Securing & Creep Aggro 1v1:** Amankan Ranged creep dengan skill dan tarik creep musuh ke dekat tower.
3. **Bottle Micro, Water Rune & Fountain Refill:** Manfaatkan *charge* Bottle dan TP refill dari Support yang baru *respawn*.
4. **Trading Around Cooldowns & Wave Advantage:** Ajak duel tepat saat lawan baru menghabiskan skill nuking pada creep.
5. **Rune Timing Shove (:45):** Dorong wave Mid di detik `:45` sebelum menit genap agar musuh rugi XP saat kontes Rune.
6. **Fast Combo & Solo Kill Threshold:** Hitung *burst damage* plus isi Magic Stick musuh sebelum menyelam di bawah tower.
7. **Spell Dodging & Skirmish Positioning:** Masuk-keluar teamfight menunggu cooldown rotasi skill kedua.
8. **Multi-Unit & Illusion Rune Micro:** Kirim ilusi Rune untuk menumpuk camp (`:53`) atau melakukan *scouting*.

**Makro:**
1. **Kontrol Water Rune (02:00, 04:00) & Power Rune (06:00+):** Komunikasikan sisi Power Rune sejak `05:45` agar Support mengawal sungai.
2. **Mid-to-Camp Loop & Self-Stacking:** Bersihkan wave Mid cepat lalu pukul atau stack camp terdekat di jeda antar wave.
3. **Rotasi Proaktif Level 6 / Power Rune:** Jangan menunggu Tower Tier-1 Mid jatuh untuk rotasi; manfaatkan Haste/Amplify Damage/Arcane atau Level 6.
4. **Tekanan Tower dengan Catapult Wave (05:00 & 10:00):** Gempur Tower Tier-1 Mid saat lawan lengah atau melakukan gank ke side lane.
5. **Tempo Post-Laning Bersama Offlaner & Support:** Ambil alih jungle lawan dengan *Smoke* setelah item aktif pertama selesai.
6. **Shoving Side Lane & Kontes Shrine of Wisdom:** Dorong side lane kosong untuk membuka ruang objektif.
7. **Keseimbangan Tempo Agresif vs Scaling 20+:** Jaga ritme farm di sela rotasi agar tidak tertinggal level dan net worth.
8. **Itemisasi Tempo Reaktif & Pick-Off Late Game:** Pilih item penjawab ancaman (BKB, Scythe of Vyse, Shiva, Wind Waker) dan incar backline kunci.

### Pos 3 — Offlaner (Offlane)
**Mikro:**
1. **Aggro Pull & Denial Ranged/Flagbearer:** Tarik creep ke arahmu untuk memotong XP dan gold Carry lawan.
2. **Efficient Sustain Trading & Stat Abuse:** Gunakan base HP/armor dan ekstra regen untuk menguras *consumables* lawan.
3. **Creep Cutting & Wave Dragging:** Pada matchup sulit, potong wave di belakang Tower Tier-1 lawan dan tarik ke depan tower sendiri.
4. **Tower Aggro Reset:** Lakukan A-click ke creep sekutu saat menyelam di sekitar Tower Tier-1 lawan.
5. **Blink & Initiation dari Fog of War:** Mulai inisiasi dari balik pepohonan atau *high-ground* tanpa terlihat ward.
6. **Hard Commit vs Soft Commit:** Pancing BKB atau spell penyelamat lawan sebelum membuang ultimate besar.
7. **Timing Aura & Item Defensif:** Aktifkan Crimson Guard, Pipe, Lotus Orb, atau Blade Mail pada detik awal bentrokan.
8. **Target Locking & Peeling:** Tentukan secara sadar kapan melompat ke backline lawan versus melindungi Carry tim.

**Makro:**
1. **Membaca Matchup & Spike Level 2/3/6:** Ketahui jendela kekuatan duo Offlane untuk langsung menekan HP Carry musuh.
2. **Menghancurkan Tower Tier-1 Safe Lane Musuh:** Cabut pelindung awal Carry lawan seawal mungkin bersama Catapult Wave.
3. **Menduduki Jungle Musuh & Area Control:** Kuasai persimpangan jungle lawan bersama Support setelah Tier-1 mereka jatuh.
4. **Scaling Tanpa Menyedot Farm Aman Pos 1:** Ambil lane berbahaya atau jungle musuh, bukan berdiam di Ancient Triangle milik Carry.
5. **Konversi Item Timing Pertama ke Smoke Play:** Panggil Pos 2 dan Support memakai Smoke begitu Blink/Vanguard selesai.
6. **Group vs Farm Berdasarkan Cooldown Ultimate:** Farm agresif saat ultimate cooldown; berkumpul untuk objektif saat ultimate siap.
7. **Itemisasi Anti-Carry & Utility Tim:** Bangun aura/utility (Crimson, Pipe, Halberd, Lotus) alih-alih bermain seperti Hard Carry kedua.
8. **Frontlining Roshan, High Ground & Buyback:** Serap inisiasi pertama saat siege Tower Tier-3 dan sisakan Buyback di late game.

### Pos 4 — Soft Support (Offlane & Roaming)
**Mikro:**
1. **Starting Items, Blood Grenade & Regen:** Hindari membeli Boots terlalu dini; bawa stat, Blood Grenade, Tango, dan Sentry untuk menang di 3 menit awal.
2. **1v1 Trading dari Fog Tanpa Memicu Aggro:** Pukul Pos 5/Carry musuh dari celah pohon di luar radius aggro 500 unit.
3. **Body-Blocking & Sentry Camp Control (`:59`):** Blokir Small Camp musuh menggunakan badan (`:56–:00`) atau Sentry tersembunyi di balik pohon.
4. **Side-Pulling Hard Camp (`:17/:47`) & Ranged Creep:** Tarik Hard Camp saat wave terdorong jauh dan bantu amankan Ranged creep bila perlu.
5. **Courier Sniping & Disable Timing Rune/Lotus:** Cegat kurir regen musuh dan siapkan stun di `02:58` / `05:58`.
6. **Twin Gate Gank & Chain-Stun Layering:** Susun stun berurutan (tidak bertumpuk) saat menyergap lewat Twin Gate.
7. **Positioning Teamfight dari Fog:** Keluar-masuk jarak skill untuk melepas rotasi spell kedua dan ketiga tanpa langsung mati.
8. **Mikro Item Utilitas:** Eksekusi akurat Spirit Vessel, Eul's, Force Staff, Glimmer Cape, atau Lotus Orb.

**Makro:**
1. **Blokir Small Camp Musuh vs Buka Hard Camp Sendiri:** Putus akses pull Pos 5 lawan di 3 menit pertama.
2. **Rotasi Terjadwal Lotus (`03:00`) & Power Rune (`05:50`):** Kawal Power Rune pertama di sungai Mid untuk Pos 2 setelah memberi pesan ke Offlaner.
3. **Mencuri Shrine of Wisdom Musuh (`06:50` & `13:50`):** Masuki radius 300 unit Shrine lawan untuk menunda klaim XP mereka atau mencurinya.
4. **Menghindari Gank Acak Tanpa Tujuan:** Setiap rotasi wajib terikat objektif (Rune, Lotus, Shrine, atau menyelamatkan tower).
5. **Menempel pada Core Terkuat di Mid-Game:** Dampingi Pos 2 atau Pos 3 yang paling siap bertarung di menit 12–18.
6. **Deep Aggressive Warding & Dewarding:** Taruh Observer jauh dari bukit standar (*cliff*) agar tidak mudah di-deward.
7. **Orkestrasi Smoke Setelah Wave Didorong:** Dorong 2 lane dulu sebelum mengaktifkan Smoke of Deceit.
8. **Membersihkan Wave Berisiko Aman, Vision Invisible & Buyback:** Dorong balik wave jauh dari fog memakai spell, bawa Dust/Sentry, dan simpan Buyback.

### Pos 5 — Hard Support (Safe Lane)
**Mikro:**
1. **Starting Items & Regen Sharing (2K vs 5K Support):** Jadikan HP dan Mana sebagai alat tukar di lane dengan ekstra Tango, Salve, Blood Grenade, dan Sentry.
2. **Aggro-Free Trading & Posisi Sejajar Carry:** Berdiri aktif sejajar dengan Carry (bukan bersembunyi pasif di belakang pohon) untuk menekan Pos 4 lawan.
3. **Presisi Half-Pull (`:15/:45`) Tanpa Griefing Lane:** Tarik hanya 2 creep terakhir agar equilibrium kembali aman ke depan tower sendiri.
4. **Unblock Small Camp & Blokir Hard Camp Musuh:** Pastikan Small Camp sendiri terbuka sebelum `01:00` dan blokir Hard Camp musuh.
5. **Eksploitasi Spike Level 2 & Blood Grenade:** Langsung all-in atau paksa musuh mundur begitu mencapai Level 2 lebih dulu.
6. **Reaksi TP Defensif & Clutch Save:** Selalu siapkan TP Scroll untuk menolong Mid atau Offlane yang di-*dive* musuh.
7. **Positioning Backline & Timing Item Save:** Gunakan Glimmer Cape, Force Staff, Solar Crest, atau Pavise tepat saat Core terkena inisiasi.
8. **Safe Dewarding Tanpa Pick-Off:** Buka vision bukit memakai skill atau kurir sebelum naik menanam Sentry.

**Makro:**
1. **Warding Pre-Game & Rencana Matchup Lane:** Pasang vision pelindung Mid/jalur Pos 4 dan sesuaikan gaya main agresif atau bertahan.
2. **Kontes Healing Lotus Pool (`03:00/06:00`) & Equilibrium:** Siapkan wave menjelang menit kelipatan 3 agar aman memetik Lotus (radius 350 unit).
3. **Timing Memberi Solo XP Carry & Rotasi Twin Gate:** Mundur dari jarak XP saat Carry sudah aman untuk *stack*, mengawal Rune `05:50`, atau gank lewat Twin Gate.
4. **Mengamankan Shrine of Wisdom Tim (`07:00` & `14:00`):** Jaga radius 300 unit Shrine agar XP terbagi ke rekan ber-XP terendah tanpa dicuri Pos 4 lawan.
5. **Warding Zona Aman Carry Saat Tower Tier-1 Runtuh:** Pindahkan Observer ke pintu masuk Triangle, Home Jungle, dan sungai saat Carry menjalankan pola Hit-and-Run di menit 10–15.
6. **Vision 45–60 Detik Sebelum Roshan/Tormentor:** Siapkan Observer, Sentry, dan Smoke sebelum tim menginisiasi objektif besar.
7. **Itemisasi Save Reaktif & Memecahkan Smoke Musuh:** Pilih Force/Glimmer/Lotus sesuai ancaman lawan dan jaga garis depan vision dengan aman.
8. **Pertahanan High Ground, Sentry Roshan & Buyback:** Tutup pintu pit Roshan dengan Sentry, pertahankan base dengan Buyback siap pakai untuk cast spell kedua.

---

## Ringkasan Aksi Fase Permainan & Tips Praktis

### Panduan Kondisi Tiap Fase (Semua Role Pos 1–Pos 5)
* **Laning Phase (Unggul vs Tertekan):** Saat unggul *hero power* (Level 2/3/6), kuasai *equilibrium* dekat tower atau tekan *Carry* musuh bersama *Catapult Wave* (`05:00`/`10:00`) dan amankan *Lotus* (`03:00`) + *Power Rune* (`06:00`). Saat kalah matchup, prioritaskan *Creep Aggro*, beli ekstra regen/stat murah, tarik *Hard Camp* (`:17/:47`) / *Creep Cutting* (Offlane), dan segera pindah *Triangle*/*Jungle* apabila terlalu berisiko mati sebelum menit 10.
* **Mid Game (Menang vs Kalah Lane):** Saat menang lane, konversi item timing pertama (*Blink*, *BKB*, *Orchid*, *Battle Fury*) menjadi kendali *jungle* lawan lewat *Smoke terencana setelah 2 lane didorong*. Saat kalah lane, dorong *side lane* terjauh dari pergerakan musuh secara aman, hindari war meragukan saat item kunci belum jadi, dan tempatkan *vision* defensif di pintu masuk *Ancient Triangle*.
* **Late Game (Menutup Game vs Bertahan):** Saat unggul, terapkan *Map Starvation* di 3 lane, ambil *Roshan* (*Aegis*) dan *Tormentor* sebelum mengetuk *Tower Tier-3*, dan sisakan *Buyback*. Saat bertahan, simpan *Buyback* wajib, fokus memutus inisiasi di dekat *High Ground* setelah *BKB* lawan habis, dan gunakan item penyelamat (*Force*, *Glimmer*, *Lotus*, *Nullifier*).

### 6 Tips & Trik Praktis di Dalam Match
1. **Jarak Maksimum Blink Dagger:** Klik kursor tepat di dalam jarak 1200 unit agar jarak lompatan penuh tidak menyusut ke 960 unit.
2. **Efisiensi Backpack & Tread Switching:** Pindahkan/simpan sementara item penambah *max HP/Mana* di tempat aman sebelum memakai *Wand/Lotus*, dan ubah *Power Treads* ke Intelligence saat casting *spell farming*.
3. **Global Creep Aggro & Tower Aggro Reset:** Klik A-attack ke hero musuh di lane lain (Global Aggro) dalam radius 500 unit creep bila lawan di lane hilang, dan A-click creep sekutu ber-HP penuh untuk melepas tembakan Tower.
4. **Cek Bukti High Ground dengan Kurir/Spell:** Selalu buka *vision* bukit memakai *spell* atau kurir sejenak sebelum menanam *Sentry* agar Support tidak mati terculik.
5. **Hemat TP Scroll Memakai Twin Gate:** Berjalan kembali ke lane aman bila tidak ada ancaman *dive*, dan pakai *Twin Gate* untuk gank *side lane*.
6. **Komunikasi Objektif Anti-Tilt:** Gunakan *Alt-click* pada cooldown item, status *Buyback*, dan jam *Rune* agar koordinasi tim tetap fokus pada objektif.

