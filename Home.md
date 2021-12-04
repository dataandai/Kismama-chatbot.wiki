# Welcome to the Kismama-chatbot wiki!


A Kismama chatbot, ami nem is chatbot, hanem inkább kereső. Ez a megoldás egy szemantikai hasonlóságon alapuló kereső, ami egy előre rögzített, szöveges korpusz sorait rendeli természetes nyelvi kifejezéshez. Ilyenre példa egy FAQ gyűjtemény, amely adott, de a kérdések többféle módon is megfogalmazhatók természetes nyelven. Ez egy egy a többhöz típusú hozzárendelés és gyakorlatilag az összes olyan esetben felhasználható, ahol az előre rögzített szöveg egyes mondatai, bekezdései válaszként jelennek meg.
 

## Felépítés
A kódkönyvtárban a közel harminc soros kódon kívül található az API kialakítása, a szükséges Docker képfájl, illetve a Kubernetes klaszter konfigurációja is.
Az effektív kódot a qa.py fájl tartalmazza. (ld. kód kommentek)
Ha nem vagy kíváncsi a kódra, csak elvinnéd és építenél belőle valamit, akkor a corpus könyvtár, az index.html a templates könyvtárban, illetve a
.DS_Store fog érdekelni.
 
## Alkalmas szöveg előkészítés
A szöveg a corpus könyvtárban lévő egyszerű txt file. 
A válaszok soronként helyezkednek el, ékezetesek és nincsen közöttük üres sor. Nem muszály a végére írásjelet tenni, a lényeg, hogy soronként vannak a válaszok. A szövegeket egy folyószöveges környezetből nem érdemes egy az egyben átemelni, hanem válaszokká kell alakítani azokat. 

## Deployment

A példa során egyszerű lépések mentén végighaladva a saját megoldandó feladathoz igazítjuk az eszközt és egy Kubernetes klaszter segítségével tesszük elérhetővé a konténerizáció után.

### 1. Feladat: Válasszövegek megadása 
Készítsük FAQ megoldást saját weboldalhoz, ami válaszol a leggyakoribb kérdésekre.
* Húzzuk le a repo-t saját környezetbe.
* Vegyük elő a megírt FAQ szöveget és az egyes válaszokat mentsük el soronként. Én a Notepad++ editort szoktam erre használni a praktikussága miatt. Ezután mentsük el a sorokba rendezett szöveget txt formátumban és tegyük bele a corpus alkönyvtárba. Ezzel az első lépést megtettük.
Nem gond, ha több szöveg is van a corpus alkönyvtárban, mert fájlnév alapján hivatkozzuk a szükséges szöveget.
* Ezután menjünk át a templates alkönyvtárba az index.html filehoz. Erről rögtön készítsünk egy biztonsági mentést.
* HTML editorral, vagy valamilyen más szerkesztővel nyissuk meg az index.html- fájlt.
* <title>Kismama chatbot</title>     , ide írjuk be az általunk kívánt címet
* Ezután van benne egy textarea, ahol a szöveg az "Itt kérdezhet", ez is átírható.
* <button id="send" class="button is-primary">Küldés</button>  A gomb feliratát is átírhatjuk, ez indítja meg az eseményeket. 

### 2. Feladat: Docker képfájl létrehozása és feltöltése Microsoft Azure container registry-be. 
*A Dockerfile-hoz nem kell nyúlni, de ebből fogunk képfájlt építeni a következő módon: (A Docker legyen fent a gépen.)


### 3. Feladat: Deployment  Azure Kubernetes Szolgáltatás segítségével.