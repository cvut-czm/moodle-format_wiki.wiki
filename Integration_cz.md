# Propojení Wiki s Moodle

## Mapovení aktivit a sekcí oproti wiki stránkám
Hlavní problém wiki formátu v moodle je napojení aktivit do čehokoliv co není původní jednostránkový kurz.
Tento problém řešíme tím způsobem, že každá wiki stránka má counter-part jako moodle sekce. Tím máme umožněno na každou wiki stránku vložit právě jeden blok aktivit.

### Nevýhody
 * Aktivity na stránce mohou být jen na jednom místě.
   * Místo lze měnit pomocí ```~~activity~~```

## Parsování wiki do Moodle
 * Využíváme knihovnu WikiRenderer 4.x
   * Máme vlastní html output upravený potřebám Moodle
   * Máme vlastní markup Edux, upravený potřebám ČVUT systému Edux
## Revize
 * Pro každou stránku při ukládání tvoříme diff, který se ukládá do databáze