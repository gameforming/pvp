# Voxel World 0.2

Een browser-voxelprototype met Three.js en Vite.

## Publiceren via GitHub (zonder lokaal npm install)
1. Maak een lege GitHub-repository.
2. Upload de **inhoud** van deze projectmap naar de root van de repository (niet de bovenliggende zip-map).
3. Commit naar `main`.
4. Open **Settings → Pages** en kies **GitHub Actions** als source.
5. Open **Actions** en wacht tot de workflow groen is. De website-URL verschijnt bij de deployment.

GitHub Actions installeert Three.js en Vite op de GitHub-runner. Lokaal `npm install` is niet nodig. Je moet wel bestanden naar GitHub kunnen uploaden.

## Besturing
- WASD: lopen; Spatie: springen; Shift: sprinten; muis: kijken
- Linkermuisknop: blok breken
- Rechtermuisknop: blok plaatsen
- 1–9: hotbar selecteren
- Pickaxe: steen breken
- Axe: hout en bladeren breken

## Inhoud
- 1000 × 1000 wereldgrenzen, chunks van 16 × 16
- Chunks rondom de speler laden en buiten bereik verwijderen
- Procedureel terrein, gras/aarde/steen/zand en bomen
- Pixeltextures worden lokaal gegenereerd; geen externe texture-downloads
- Blokken breken, verzamelen en plaatsen

## Prototypebeperkingen
Nog geen crafting, mobs, water, grotten of multiplayer. Gewijzigde blokken worden nog niet opgeslagen na herladen. Collision is nog een eenvoudige terreinhoogtebenadering en houdt nog geen rekening met alle geplaatste blokken/gaten. Eigen Minecraft-achtige assets en code; geen officiële Minecraft-assets.
