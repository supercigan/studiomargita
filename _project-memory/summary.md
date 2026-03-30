# Studio Margita — Project Summary

**Datum zahájení:** 2026-03-30
**Typ:** Jednostránkový web — kadeřnický salon, Uherské Hradiště
**GitHub:** supercigan/studiomargita (vytvořit)
**Vercel:** automatický deploy z master

---

## Co je hotovo

- [x] Scraping původního webu (studiomargita.cz) — veškerý obsah zachycen
- [x] Přečteny všechny DNA soubory (12 projektů) — zajištěna vizuální unikátnost
- [x] Navržena paleta a fonty (odlišné od všech DNA projektů)
- [x] Vytvořen index.html — plný jednostránkový web
  - NAV: fixed, hamburger menu, průhledný → slate při scrollu
  - HERO: split layout, light bg, velké "M" monogram, hero card s týmem
  - KDO JSME: 4 stylistky s bio a přímými tel. čísly
  - SLUŽBY: 4 karty
  - CENÍK: plný ceník 2026 s tab widgetem (4 kategorie)
  - PROČ MY: 4 benefity s číslováním 01–04
  - GALERIE: placeholder grid (čeká na reálné fotky z Instagramu)
  - KONTAKT: info + hodiny + navigace k salonu + tel. karty + Instagram
  - FOOTER: 3 sloupce
- [x] Plná responzivita: 320px–1440px+, hamburger menu, touch targets 44px+
- [x] summary.md vytvořen

---

## Co se řeší

- [ ] GitHub push — vytvořit repo a pushnut
- [ ] Galerie — placeholder tiles, čeká na reálné fotografie z @studiomargita Instagramu
- [ ] Žádný email na původním webu — pouze telefonické objednávky (zachováno)

---

## Důležitá rozhodnutí

### Fonty
- **Fraunces** (serif) — nadpisy. Editorial, moderní, osobitý. Nový v DNA portfoliu.
- **Plus Jakarta Sans** — tělo. Geometrický, čistý, přátelský. Nový v DNA portfoliu.

### Paleta
- **Slate** `#2B2D3A` — tmavá základna (nav, footer, ceník sekce)
- **Clay/terakota** `#C4785A` — primární akcent
- **Warm White** `#F9F5F0` + **Stone** `#EDE7DF` — světlé sekce
- Zcela odlišná od všech DNA projektů: ne oranžová (AUROPS), ne bronz (Sova), ne zelená (Cairo/Centrum Zdraví), ne růžová (Kosmetický)

### Layout
- Hero: split (light left / dark slate right) — první takový v DNA portfoliu
- Tmavá sekce pro ceník (--slate bg) — silný kontrast
- ŽÁDNÉ wave dividers (přeskočeno — použito v Centrum Zdraví a Kosmetický)
- ŽÁDNÉ animated diagonal lines (AUROPS)

### Stats
- Stats (10+ klientů, 1 kadeřník) NEBYLY přidány do hero — v souladu s pravidlem CLAUDE.md

---

## Příští kroky

1. GitHub push → Vercel deploy
2. Dodat reálné fotografie do galerie (stáhnout z @studiomargita Instagramu)
3. Případné úpravy dle klientovy zpětné vazby

---

## Kontaktní informace (ze scrapingu)

- **Hlavní tel:** +420 604 518 316 (každý den od 8:00)
- **Alt tel:** +420 773 171 080
- **Adresa:** Protzkarova 686, 686 01 Uherské Hradiště, 4. patro
- **Instagram:** @studiomargita
- **Email:** nenalezen
- **Objednávky:** pouze telefonicky

## Tým

| Jméno | Tel | Specializace |
|-------|-----|-------------|
| Gabriela Hradská | +420 733 171 070 | módní barvení, melírování, dámské/pánské střihy |
| Mariana Burešová | +420 733 191 170 | balayage, melírování, odbarvování, dětské střihy |
| Kateřina Klepáčová | +420 733 933 529 | barvení, střihy, melírování, preparace |
| Laura Gavanda | +420 776 587 525 | střihy, barvení, melírování, preparace |
