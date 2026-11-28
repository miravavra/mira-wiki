# Přidání spouštěče aplikace na panel v Cinnamonu (.desktop)

> Sources: Míra (vlastní poznámka), 2026-11-19
> Raw: [Přidání ikony aplikace na panel rychlého spuštění (Cinnamon / .desktop)](../../raw/homelab/2026-11-19-poznamka-spoustec-ikona-cinnamon-desktop.md)
> Updated: 2026-11-19

## Přehled

Dva způsoby, jak v prostředí Cinnamon přidat ručně rozbalenou aplikaci (např. z `/opt/Antigravity-x64/`) do nabídky aplikací a připnout ji na panel rychlého spuštění: buď klikáním přes Editor nabídek bez terminálu, nebo vytvořením `.desktop` souboru v `~/.local/share/applications/`.

## Ručně bez terminálu (Editor nabídek)

1. Uložit ikonu aplikace (`.png` nebo `.svg`) na disk, např. do `/opt/Antigravity-x64/icon.png` nebo `~/Obrázky/`.
2. Kliknout pravým tlačítkem na **Menu** → **Nastavit…** → záložka **Nabídka** → **Otevřít editor nabídek**.
3. Vybrat kategorii (např. *Programování*) → **Nová položka**.
4. Vyplnit:
   - **Název:** `Antigravity`
   - **Příkaz:** `/opt/Antigravity-x64/antigravity`
5. Kliknout na čtvereček s ikonou vlevo a vybrat uložený obrázek.
6. V Menu položku vyhledat a pravým tlačítkem zvolit **Přidat na panel**.

## Vytvoření spouštěče `.desktop`

Soubor uložený v `~/.local/share/applications/` platí pro přihlášeného uživatele a nevyžaduje `sudo`:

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

## Přidání na panel

Po vytvoření spouštěče otevřít **Menu**, najít položku a přes pravé tlačítko zvolit **Přidat na panel** (*Add to panel*). Alternativně aplikaci spustit a na běžící ikoně na panelu zvolit **Připnout na panel** (*Pin to panel*).
