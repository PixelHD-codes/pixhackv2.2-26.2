# PIX HACK v2.2 (Minecraft 26.2 Fabric)

Offizielle **v2.2.0** fuer **Minecraft 26.2** (Java 25, Fabric Loader 0.19.3, Fabric API 0.161.1+26.2, Loom 1.17-SNAPSHOT).

## Neu in v2.2
- **Namensvorschläge gefixt:** `/hunt on <Spieler>`, `/hunt <Spieler>` und `/team hunt <Spieler|off>` liefern sofort Tab-Vorschläge aus Tab-Liste + geladener Welt (inkl. Solo-Test-Fallback).
- **Multi-Person Squad-Hunt (2, 3, 4, 5+ Spieler):**
  - 360°-Einkreisung (Zange / Dreieck / Quadrat / Ring) + Fluchtweg-Abschneiden (Interceptor)
  - Live-Target-Spotter (`TSPOT`): teilt exakte Ziel-XYZ mit entfernten Teammitgliedern
  - Getrennte Rollen: **BREAKER** (Schildbruch → 2,2s Team-Burst), **LAVA-TRAPPER**, **WEB-TRAPPER** (bei 3+ getrennt von Lava!), **INTERCEPTOR / STRIKER**
  - Exakte Fallen-Koordinaten (`TACT:LAVA` / `TACT:WEB`), Turn-basiertes Hit-Staggering & Deckung beim Heilen
- **Full Self Fighting — Weg-Freiräumen (Soft-Block-Abbau):** Baut automatisch weiche Hindernisse auf dem Weg zum Ziel ab (Baumstämme, Blätter, Holz, Zäune, Erde, Sand, Wolle, Spinnweben) mit passendem Werkzeug (Axt / Schaufel / Schere) — **niemals** Stein, Bruchstein, Tiefenschiefer, Erze oder Obsidian!
- **Verbessertes PvP:** Velocity-Lead-Aiming, Anti-Combo S-Tap + Strafe-Wechsel bei Treffern, Lava-Ausweichen.
- **PixVault-2.2:** Eigene Verschlüsselung für v2.2 Premium & Ultra Pass (Owner-Zugänge `/code PX7812` & `/code CRG8923` für `CrgNiklas` aktiv).
