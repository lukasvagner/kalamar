# Zásady ochrany soukromí aplikace Kalamar

*Poslední změna: 22. prosince 2026* · [English](privacy.md)

Kalamar je aplikace na poznámky pro iPad a iPhone, kterou vytvořil Lukas Vagner (dále „my“). **Nesbírá o vás
nic.** Nejsou v ní účty, analytika, reklamy, sledování ani žádné naše servery: aplikace neposílá nic
nám ani nikomu jinému.

## Kde jsou vaše poznámky
- **Ve vašem iPadu.** Sešity, nahrávky a jejich přepisy, nálepky, balíčky kartiček, vzorky vašeho
  písma, počet soustředění v časovači Pomodoro (rajčata) a jeho shrnutí posledního soustředění, co
  jste vybrali pro přísný režim, a nastavení jsou uložené v úložišti aplikace v iPadu (sešity uvidíte v aplikaci Soubory, Na mém iPadu ›
  Kalamar). Smazáním aplikace se smažou, ale vaše zálohy ne.
- **Ve složce pro zálohy, kterou si vyberete.** Když zapnete automatické zálohování (Nastavení →
  Záloha), Kalamar kopíruje vaše sešity do složky, kterou jste vybrali v aplikaci Soubory. Pokud je
  ta složka v cloudovém úložišti (iCloud Drive, Google Disk, OneDrive…), kopie ukládá tato služba
  podle svých vlastních zásad ochrany soukromí. Kalamar nikdy sám žádnou složku nevybírá.
- **Ve vašem vlastním počítači, pokud používáte Kalamar for PC.** Kalamar for PC je volitelný.
  Ukazuje vaše poznámky ve vašem vlastním počítači a dají se v něm i upravovat. iPad a počítač
  spolu mluví přímo přes vaši místní síť Wi-Fi, a to až poté, co je spárujete (naskenováním QR
  kódu, který počítač ukáže, nebo zadáním jeho adresy a párovacího kódu). Spojení je šifrované
  (HTTPS) a iPad přijme jen certifikát počítače, se kterým byl spárován. Změny, které uděláte
  v počítači, se stejnou cestou posílají zpět do iPadu. Nic nejde přes internet ani přes nás.
  Počítač se ve vaší místní síti ohlašuje (Bonjour), aby ho iPad našel, i když se změní jeho
  adresa. Kopie v počítači v něm zůstávají, dokud je nesmažete.
- **Ve vašem vlastním iPhonu, pokud ho propojíte.** Kalamar v iPhonu má kopii sešitů z iPadu ke čtení
  i psaní, umí posílat do iPadu fotky a sdílet s ním časovač Pomodoro. Oba spolu mluví přímo na blízko (spojení
  mezi zařízeními od Applu přes Wi-Fi a Bluetooth), a to až poté, co je propojíte kódem, a každá
  zpráva se ověřuje klíčem z tohoto propojení. Nic nejde přes internet ani přes nás.

## Co aplikace používá a kdy
- **Čtení rukopisu** (hledání, Na text, Spočítat, Graf, obvody) běží v iPadu pomocí frameworků
  Applu přímo v zařízení. Vaše písmo se nikam neposílá. Vzorky, které napíšete v Nastavení →
  Rukopis, zůstávají v iPadu.
- **Mikrofon** se používá jen během nahrávání (tlačítko mikrofonu). Nahrávky zůstávají v sešitu.
- **Rozpoznávání řeči** se používá jen když necháte nahrávku přepsat na text (Přepsat). Běží přímo
  v zařízení pomocí frameworků Applu; iOS si předtím může od Applu jednou stáhnout jazykový model,
  stejně jako pro své vlastní funkce. Nahrávka se nikam neposílá: když zařízení neumí jazyk přepsat
  bez internetu, Kalamar to řekne a nic dalšího neudělá. Nahrávka i její text zůstávají v sešitu.
- **Face ID, Touch ID nebo kód zařízení** se používá jen k otevření sešitů, které jste zamkli.
  Ověření dělá iOS a Kalamaru řekne jen to, jestli se povedlo; Kalamar váš obličej, otisk prstu ani
  kód nikdy nevidí. Zámek brání ostatním otevřít sešit v Kalamaru a v zamčeném sešitu se nehledá ani
  se neposílá do Kalamar for PC. Soubory sešitu nešifruje: v aplikaci Soubory a ve vašich zálohách
  jsou tak, jak jsou.
- **Čas u obrazovky** používá jen přísný režim časovače Pomodoro, který je vypnutý, dokud ho
  nezapnete a nepovolíte. Aplikace, kategorie a weby, které se mají při soustředění blokovat,
  vyberete ve výběru od Applu; Kalamar z něj dostane jen anonymní značky, ne názvy, a ty zůstávají
  v zařízení (sdílí je jen s vlastními rozšířeními Kalamaru pro Čas u obrazovky, která je na začátku
  a na konci soustředění zablokují a odblokují, i když je Kalamar zavřený, a ukazují blokovací
  obrazovku Kalamaru). Kalamar nevidí, které aplikace používáte ani jak dlouho, a nic o nich nikam
  neposílá. Když máte propojený iPhone a zapnuté Blokovat i na iPhonu, iPad mu řekne jen to, do kdy
  jeho soustředění trvá; iPhone pak zablokuje to, co jste vybrali v iPhonu. Přísný režim můžete
  kdykoli vypnout a přístup Kalamaru k Času u obrazovky odebrat v Nastavení zařízení.
- **Fotoaparát** se používá jen když fotíte nebo skenujete dokument do sešitu, nebo když skenujete
  QR kód pro spárování s Kalamar for PC. Čtečka QR kódů hledá jen párovací kód Kalamaru; nic z toho,
  co vidí, se neukládá.
- **Fotky:** obrázky a animované GIFy přidáváte systémovým výběrem (který aplikaci dá jen ty
  obrázky, které vyberete), přetažením nebo vložením. Do vaší knihovny fotek Kalamar přidává jen
  když zvolíte Uložit obrázek.
- **Místní síť** se používá jen pro Kalamar for PC (když zapnete Živé zobrazení na PC) a k
  propojení vašeho iPhonu s iPadem.
- **Oznámení** používá jen časovač Pomodoro, aby vám řekl, kdy končí soustředění nebo přestávka,
  a zbývající čas se může ukazovat na zamčené obrazovce. Naplánují se přímo v iPadu; nic se
  neposílá nám ani přes žádný server. Vypnout je můžete v Nastavení iPadu.
- **Zeptat se AI a Export pro AI** zkopírují obrázek obrazovky nebo poznámky, které zvolíte, do
  schránky a otevřou aplikaci nebo web AI, který jste vybrali (Claude, ChatGPT, Gemini nebo vlastní
  aplikaci či odkaz), nebo nabídku sdílení. Co tam pak vložíte nebo pošlete, je věc mezi vámi a
  touto službou, podle jejích podmínek a zásad ochrany soukromí. Kalamar sám nic neposílá a nic
  nejde k nám.
- **Odkazy** ve vašich poznámkách se otevřou v Safari nebo jiné aplikaci jen když je otevřete.
- **Importy** (PDF, sešity z Notefulu a GoodNotes, obrázky, GIFy) se čtou ze souborů, které
  vyberete, a zůstávají v iPadu.

## Vaše práva
Nemáme o vás žádné osobní údaje, takže vám nemáme co ukázat, opravit, předat ani smazat. Vaše
poznámky jsou ve vašich zařízeních a ve složce záloh, kterou jste vybrali: kdykoli je můžete
otevřít, exportovat nebo smazat v aplikaci nebo v aplikaci Soubory. Máte práva podle GDPR; protože
žádné osobní údaje nezpracováváme, nevyžadují od nás žádný úkon, ale vždy nás můžete kontaktovat
(níže) nebo se obrátit na Úřad pro ochranu osobních údajů (www.uoou.cz).

## Děti
Kalamar je vhodný pro všechny věkové kategorie a nesbírá údaje od nikoho, ani od dětí.

## Změny
Pokud se tyto zásady změní, nová verze bude zveřejněna zde s novým datem. Kdyby aplikace někdy
začala sbírat jakékoli údaje, tyto zásady to uvedou dřív, než vyjde verze aplikace, která to dělá.

## Kontakt
Lukas Vagner, Česká republika · kalamar.dev@gmail.com
