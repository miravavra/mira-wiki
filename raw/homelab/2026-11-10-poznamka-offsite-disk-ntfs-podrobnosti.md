# Offsite disk: šifrování, restic, popis disku

> Source: Míra (vlastní poznámka)
> Collected: 2026-11-10
> Published: 2026-11-10

1. disk je teď nešifrovaný, běžně používám VeraCrypt, ale na pracovním notebooku nemám admin práva a nejsem tak schopen připojit VeraCrypt image jako další disk
2. Restic zůstává, jen mě napadlo jestli je dobrý nápad mít restic-repo jako jediný společný bod, nebo by bylo lepší mít pro každou zálohovanou část vlastní Restic repo (např. Restic-dokumenty, Restic-fotky, apod.)
3. lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS vrací tento popis

```text
sdc                                       3,6T disk
└─sdc1                                    3,6T part  ntfs        offsite-4TB     61A52EF033E127FF                       /mnt/offsite-Seagate-4TB
```

