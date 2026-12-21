# Päkapiku Kuldvillak

Kuldvillaku-stiilis jõulumälumäng kogu perele. Mäng on üks HTML-fail, mis töötab brauseris ka ilma internetita.

## Kuidas mängida

1. Ava `index.html` brauseris (topeltklõps) ja pane see suurele ekraanile.
2. Sisesta 2–8 võistkonna nimed ja vajuta „Alusta mängu“.
3. Võistkonnad valivad kordamööda kategooria ja väärtuse ning vastavad küsimusega: „Mis on…?“ või „Kes on…?“.

Laual on peidus üks kuldne kaart, mis annab topeltpunktid. Mäng hoiab seisu brauseris alles, nii et lehe värskendamine punkte ei kaota.

## Mängujuhile

- ⚙️ nupp või aadressi lõpp `#juht` avab mängujuhi vaate (PIN-iga), kus on kõik õiged küsimused.
- Sealt saab avada ka küsimuste muutmise lehe. Muudatused salvestuvad selle brauseri mällu.

## Telefonid (mängija vaade)

Kui mäng on avatud veebiaadressilt (GitHub Pages), tekib pärast võistkondade sisestamist QR-kood. Mängijad skännivad selle, valivad oma võistkonna ja näevad telefonis ainult küsimust, vastuse lahtrit ja „Saada vastus“ nuppu. Ühendus käib otse brauserite vahel (PeerJS tasuta vahendusteenus), kontot ega serverit pole vaja, aga internet peab olema. Telefon ei ole kohustuslik – vastuseid saab ka suurel ekraanil sisestada.
