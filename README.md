# Dune Weaver — consolă și generator de modele

Aplicație într-un singur fișier HTML pentru masa cinetică de nisip
[Dune Weaver](https://makerworld.com/en/models/841332-dune-weaver-a-3d-printed-kinetic-sand-table).
Desenează modele theta-rho în browser, le arată exact cum ar arăta în nisip și
le exportă ca fișiere `.thr` gata de trimis pe masa reală.

![Dune Weaver](https://img.shields.io/badge/theta--rho-.thr-c89f6a) ![fără dependințe](https://img.shields.io/badge/dependin%C8%9Be-zero-4a7c59)

## Ce face

- **Opt generatoare de modele** — spirală, rozetă, stea, undă, moiré, cardioidă, fir și netezire.
- **Previzualizare realistă** — bila sapă un șanț cu trei treceri de contur, nisipul se adună pe margini, urmele vechi rămân până la netezire.
- **Inel de 42 de LED-uri WS2812B** cu șapte moduri (fix, degrade, curcubeu, respirație, cometă, urmărește bila, adâncime) și șase palete.
- **Compensarea cuplajului mecanic** — `ρ′ = ρ + k · θ/2π`, aceeași corecție pe care o face backend-ul real, fiindcă brațul radial e tras de rotația axei theta.
- **Export** — `.thr` (până la 4000 de linii) și configurația LED-urilor ca JSON.
- **Lista de piese** cu prețuri verificate pentru România și schema completă a fluxului de comenzi, de la buton la bilă.

## Cum se folosește

Deschide `index.html` în orice browser modern. Nu are nevoie de server, de build și de nicio bibliotecă externă.

```
git clone git@github.com:fluxbitz/duneweaver.git
cd duneweaver
open index.html
```

Fișierele `.thr` exportate se încarcă direct în backend-ul
[Dune Weaver](https://github.com/tuanchris/dune-weaver), care le traduce în G-code
și le trimite plăcii MKS DLC32.

## Formatul theta-rho

Fiecare linie are două numere separate prin spațiu:

```
0.0000 0.0000
0.1571 0.0500
0.3142 0.1000
```

`θ` e unghiul în radiani, cumulativ — poate trece de 2π și crește la nesfârșit.
`ρ` e raza normalizată, între `0.0` (centru) și `1.0` (marginea utilă).

## Hardware

Masa în sine se printează. Din comerț se cumpără placa de comandă (MKS DLC32, ESP32 pe
32 de biți, cu FluidNC), două motoare Nema 17 de 42×42×**23** mm, un magnet de neodim,
o bilă de oțel, nisip fin și, opțional, o bandă LED și un blat de sticlă. Lista completă,
cu magazine și prețuri, e în pagină.

## Credite

Modelul fizic e [Dune Weaver](https://makerworld.com/en/models/841332-dune-weaver-a-3d-printed-kinetic-sand-table)
de Tuan Nguyen, publicat gratuit pe MakerWorld. Repozitoriul ăsta conține doar aplicația
web — consola și generatorul de modele — nu și fișierele STL sau firmware-ul mesei.
