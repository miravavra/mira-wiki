# Přidání ikony aplikace na panel rychlého spuštění (Cinnamon / .desktop)

> Source: Míra (vlastní poznámka)
> Collected: 2026-11-19
> Published: 2026-11-19

## Úplně ručně bez terminálu

Stáhnout libovolné logo aplikace (`.png` nebo `.svg`) z webu, uložit ho (např. do `/opt/Antigravity-x64/icon.png` nebo `~/Obrázky/`) a v Cinnamonu vytvořit spouštěč klikáním:

- Pravým tlačítkem na **Menu** → **Nastavit…** → záložka **Nabídka** → **Otevřít editor nabídek**.
- Vybrat kategorii (např. *Programování*) → **Nová položka**.
- **Název:** `Antigravity`
- **Příkaz:** `/opt/Antigravity-x64/antigravity`
- Kliknout na **čtvereček s ikonou** vlevo a vybrat uložený obrázek.
- Položku najít v Menu a přes pravé tlačítko zvolit **Přidat na panel**.

## Vytvoření spouštěče `.desktop`

Vytvořit soubor `~/.local/share/applications/antigravity.desktop` (bez nutnosti `sudo`, platí pro přihlášeného uživatele):

```bash
mkdir -p ~/.local/share/applications
cat << 'EOF' > ~/.local/share/applications/antigravity.desktop
[Desktop Entry]
Version=1.0
Type=Application
Name=Antigravity
Comment=Google Antigravity
Exec=/opt/Antigravity-x64/antigravity %U
Icon=/opt/Antigravity-x64/icon.png
Terminal=false
Categories=Development;
StartupNotify=true
StartupWMClass=Antigravity
EOF
update-desktop-database ~/.local/share/applications
```

Poté v Menu vyhledat položku a pravým tlačítkem zvolit **Přidat na panel** (*Add to panel*), případně aplikaci spustit a na běžící ikoně na panelu zvolit **Připnout na panel** (*Pin to panel*).
