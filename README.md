# MouseLink

**Un singur mouse și o singură tastatură pentru 2 PC-uri Windows.**

Treci cu mouse-ul de pe un calculator pe altul doar împingându-l peste marginea ecranului — ca și cum ai avea un singur PC cu două monitoare. Tastatura merge automat pe PC-ul pe care se află cursorul.

E o alternativă mult mai simplă la [Barrier](https://github.com/debauchee/barrier): nu configurezi IP-uri, nu configurezi porturi — cele două PC-uri se găsesc singure în rețea.

## Descarcă

➡️ **[Descarcă ultima versiune (MouseLink.exe)](../../releases/latest)**

Copiază `MouseLink.exe` pe **ambele** PC-uri și dă dublu-click. La prima pornire alegi pe unul „PC principal” (cel cu mouse-ul și tastatura) și pe celălalt „PC secundar”.

## Ce știe să facă

- 🖱️ Treci cu mouse-ul și tastatura între 2 PC-uri, împingând peste marginea ecranului
- ⌨️ **Scroll Lock** = blochează/deblochează trecerea (rămâi „lipit” pe PC-ul curent)
- 🔎 Găsire automată în rețea (fără IP-uri)
- 🟢 Status conexiune colorat în tray (lângă ceas)
- 🎮 Mod „joc” (scancode) pentru jocuri ca Metin2, unde tastatura e citită la nivel jos
- 🔄 **Auto-update**: se actualizează singur la pornire, cu revenire automată dacă ceva nu merge (nu rămâi niciodată blocat)
- 🔐 Opțiune pentru controlul ferestrelor UAC (necesită administrator)

## Cum funcționează trecerea

Pe PC-ul principal, MouseLink „prinde” mouse-ul și tastatura și, când ajungi la margine, trimite mișcarea către PC-ul secundar prin rețeaua locală. Cursorul fizic e „parcat” ca să nu deranjeze ferestrele/jocurile de pe primul PC.

## Licență / cod

Codul sursă este privat. Aici se publică doar aplicația compilată (release-uri), pentru descărcare și auto-update.
