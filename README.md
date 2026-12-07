<div align="center">

<img src="docs/img/hero.jpg" alt="Hain aus Laubbäumen mit Herbstlaub" width="100%">

# 🌿 Nature

**Bäume, Gras und Böden aus Unreal- und Megascans-Assets – für Java, mit Wind, Jahreszeiten und vier Detailstufen.**

![Java 21](https://img.shields.io/badge/Java-21-b07219?style=flat-square&logo=openjdk&logoColor=white)
![JOGL](https://img.shields.io/badge/JOGL-OpenGL%204.3-5586a4?style=flat-square&logo=opengl&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-Ant--Projekt-1b6ac6?style=flat-square&logo=apachenetbeanside&logoColor=white)
![Arten](https://img.shields.io/badge/Arten-18-4c8c2b?style=flat-square)

[Überblick](#-überblick) · [Galerie](#-galerie) · [Wind & Jahreszeit](#-wind-und-jahreszeit) · [Detailstufen](#-detailstufen) · [Schnellstart](#-schnellstart) · [Assets umwandeln](#-assets-umwandeln) · [Aufbau](#-aufbau)

</div>

---

## 🌳 Überblick

Nature macht aus fertigen 3D-Assets (Unreal Procedural Vegetation Editor, FBX-Packs, Megascans, glTF) schlanke Java-Pakete. Jede Art liegt in einem eigenen Paket mit Daten, Texturen und drei Demos. Alle Arten werden von denselben zwei Renderern gezeichnet:

- **auf dem Prozessor** (`SoftRenderer`) – für Vorschauen, Bilder und Selbsttests, ohne Grafikkarte;
- **mit JOGL** (`gl/TreeGl`, OpenGL 4.3, instanziert) – für ganze Bestände, Wiesen und Szenen in Echtzeit.

<table>
<tr>
<td width="33%" valign="top">

### 🌲 `com.dan.tree`
Der Kern: Format `.dtree`, Backen der Netze, Wind, Jahreszeit, Detailstufen, beide Renderer.
**6 Arten** – Schwarzerle, Greasewood und vier Laubbäume aus FBX-Packs.

[→ README](src/com/dan/tree/README.md)

</td>
<td width="33%" valign="top">

### 🌾 `com.dan.grass`
Gras auf dem Kern: Büschel streuen (`GrassField`), Halme im Wind, Laub das ganze Jahr.
**6 Arten** – Wildgras, Kikuyu, Trockengras, Weizengras, Vegetationsmix, Fußweg-Gelände.

[→ README](src/com/dan/grass/README.md)

</td>
<td width="33%" valign="top">

### 🪨 `com.dan.ground`
Böden und Gegenstände, im Code geformt, mit Oberflächen aus Megascans (Farbe, Normal-Map, Höhe).
**6 Arten** – zwei Erdböden, Sandsäcke, Wellblech, Felsen, Schützengraben.

[→ README](src/com/dan/ground/README.md)

</td>
</tr>
</table>

> Alle Bilder in diesem README hat der Prozessor-Renderer der Demos ohne Fenster erzeugt (`…Demo --bild`).

---

## 🖼 Galerie

### Bäume – `com.dan.tree`

<table>
<tr>
<td align="center" width="33%"><img src="docs/img/t_blackalder.jpg" alt="Schwarzerle"><br><b>Schwarzerle</b><br><sub><i>Alnus glutinosa</i> · PVE-USD · 4 Varianten · 11–18 m</sub><br><code>blackalder</code></td>
<td align="center" width="33%"><img src="docs/img/t_greasewood.jpg" alt="Greasewood"><br><b>Greasewood</b><br><sub><i>Sarcobatus vermiculatus</i> · PVE-USD · Strauch 0,6–1,7 m</sub><br><code>greasewood</code></td>
<td align="center" width="33%"><img src="docs/img/t_trees60.jpg" alt="Trees60"><br><b>Laubbaum mit Herbstlaub</b><br><sub>FBX + Texturen · 10 Varianten · 14–27 m</sub><br><code>trees60</code></td>
</tr>
<tr>
<td align="center"><img src="docs/img/t_hptree.jpg" alt="HighPoly-Baum"><br><b>HighPoly-Baum</b><br><sub>FBX · Einzelblätter · 27,5 m · 28 000 Dreiecke</sub><br><code>hptree</code></td>
<td align="center"><img src="docs/img/t_mobiletree.jpg" alt="Mobile-Baum"><br><b>Mobile-Baum</b><br><sub>FBX · für schwache Hardware · 1 900 Dreiecke</sub><br><code>mobiletree</code></td>
<td align="center"><img src="docs/img/t_supertree.jpg" alt="Super-Baum"><br><b>Super-Baum</b><br><sub>FBX · 25 m · nur 410 Dreiecke</sub><br><code>supertree</code></td>
</tr>
</table>

### Gras – `com.dan.grass`

<img src="docs/img/meadow.jpg" alt="Wiese aus Wildgras" width="100%">
<p align="center"><sub>Wiese aus Wildgras: 2 651 Büschel, 1,3 Mio. Dreiecke, Stufen nach Entfernung</sub></p>

<table>
<tr>
<td align="center" width="33%"><img src="docs/img/t_wildgrass.jpg" alt="Wildgras"><br><b>Wildgras</b><br><sub>Megascans · A–H · 0,1–0,4 m · 14 / m²</sub><br><code>wildgrass</code></td>
<td align="center" width="33%"><img src="docs/img/t_kikuyu.jpg" alt="Kikuyugras"><br><b>Kikuyugras</b><br><sub><i>Cenchrus clandestinus</i> · A–H · 8 / m²</sub><br><code>kikuyu</code></td>
<td align="center" width="33%"><img src="docs/img/t_drygrass.jpg" alt="Trockenes Gras"><br><b>Trockenes Gras</b><br><sub>mit Samenständen · A–E · bis 0,7 m</sub><br><code>drygrass</code></td>
</tr>
<tr>
<td align="center"><img src="docs/img/t_wheatgrass.jpg" alt="Weizengras"><br><b>Weizengras</b><br><sub><i>Triticum</i> mit Ähren · A–F · bis 1,3 m</sub><br><code>wheatgrass</code></td>
<td align="center"><img src="docs/img/t_vegmix.jpg" alt="Vegetationsmix"><br><b>Vegetationsmix</b><br><sub>Rasenstück 2,7 m · Gräser, Löwenzahn, Laub</sub><br><code>vegmix</code></td>
<td align="center"><img src="docs/img/t_footpath.jpg" alt="Fußweg im Gras"><br><b>Fußweg im Gras</b><br><sub>Fotogrammetrie (glTF) · 33 × 42 m</sub><br><code>footpath</code></td>
</tr>
</table>

### Böden und Gegenstände – `com.dan.ground`

<table>
<tr>
<td align="center" width="33%"><img src="docs/img/t_dirtrough.jpg" alt="Erde rau"><br><b>Erde rau</b><br><sub>Kalk, Kies, kantige Steine · Relief 8 cm</sub><br><code>dirtrough</code></td>
<td align="center" width="33%"><img src="docs/img/t_dirtcoarse.jpg" alt="Erde grob"><br><b>Erde grob</b><br><sub>Moos, Steinchen · Übergang zum Rasen</sub><br><code>dirtcoarse</code></td>
<td align="center" width="33%"><img src="docs/img/t_sandbag.jpg" alt="Sandsäcke"><br><b>Sandsäcke</b><br><sub>Leinen · Sack, Reihe, Mauer, Stellung</sub><br><code>sandbag</code></td>
</tr>
<tr>
<td align="center"><img src="docs/img/t_corrugated.jpg" alt="Wellblech"><br><b>Wellblech</b><br><sub>rostig · Platte, Wandstück, Bogen</sub><br><code>corrugated</code></td>
<td align="center"><img src="docs/img/t_rock.jpg" alt="Felsen"><br><b>Felsen</b><br><sub>Brocken, Platte, Spitze, Stein</sub><br><code>rock</code></td>
<td align="center"><img src="docs/img/t_trench.jpg" alt="Schützengraben"><br><b>Schützengraben</b><br><sub>Szene aus allen Arten + Wildgras</sub><br><code>trench</code></td>
</tr>
</table>

<img src="docs/img/trench.jpg" alt="Schützengraben im Zickzack mit Wellblech, Sandsäcken, Felsen und Gras" width="100%">
<p align="center"><sub>Schützengraben: 26 m im Zickzack auf 34 × 20 m Gelände – Wellblech, Sandsäcke, Stellung, Felsen und Wildgras</sub></p>

---

## 🍂 Wind und Jahreszeit

<img src="docs/img/seasons.jpg" alt="Derselbe Baum in Frühling, Sommer, Herbst und Winter" width="100%">

Für einen anderen Tag oder anderen Wind wird **nichts neu gebacken**: Jedes Netz trägt 15 Werte je Punkt (Lage, Normale, Ausschlag von Hauptast und Zweig, Zittern, Phasen, Art, Zufall, UV). Prozessor (`TreeWind.apply`) und Grafikkarte (`gl/tree.vert`) rechnen daraus mit derselben Formel.

| | |
|---|---|
| 🌬 **Wind** | Stamm neigt sich mit h², Hauptäste schwingen mit eigener Phase, Zweige wippen, Blätter zittern. Böen laufen als Welle über das Land. Bei FBX-Bäumen ohne Skelett wird der Ausschlag aus der Geometrie geschätzt – ohne Risse. Wind von außen über die Schnittstelle `Wind`. |
| 🌱 **Jahreszeit** | `TreeSeason` steuert Austrieb, Verfärbung und Laubfall je Blatt über einen Zufallswert: Was zuerst austreibt, färbt sich auch zuerst und fällt zuerst. Gras bleibt grün und wird im Winter dürr. Schnee legt sich auf nach oben weisende Flächen. |

---

## 🔭 Detailstufen

<img src="docs/img/lods.jpg" alt="Schwarzerle in den Stufen 0 bis 3" width="100%">

| Stufe | Stamm und Äste | Laub | Schwarzerle A |
|:---:|---|---|---:|
| **0** | Originalnetz | jedes Blatt einzeln | 2,8 Mio. Dreiecke |
| **1** | Röhren mit 5 Seiten | 35 % der Blätter, größer | 177 000 |
| **2** | Röhren mit 4 Seiten | 10 % der Blätter | 50 000 |
| **3** | Stamm und Hauptäste | Hülle der Krone | 344 |

Wenn Blätter wegfallen, werden die übrigen größer, damit die Laubfläche gleich bleibt. `TreeGl` wählt die Stufe nach der Entfernung, backt im Hintergrund und zeigt bis dahin die nächstgröbere fertige Stufe.

---

## 🚀 Schnellstart

### Voraussetzungen

| Was | Wofür |
|---|---|
| **Java 21** | Kern und Demos |
| `lib/FStyle.jar` | Oberfläche der Demos (Fenster, Regler) |
| `lib/jogl-all.jar`, `lib/gluegen-rt.jar` + Natives | nur für `gl/` und die `…GlDemo`s (im Repo liegen die Natives für Windows x64) |

Das Projekt ist ein **NetBeans-Ant-Projekt** – in NetBeans öffnen und starten (Hauptklasse ist `BlackAlderGlDemo`), oder auf der Kommandozeile:

```bash
javac -encoding UTF-8 -d build/classes -cp "lib/*" $(find src -name '*.java')
```

### Drei Demos je Art

Jede Art hat in `<art>.demo` drei Einzeiler:

| Klasse | Was sie tut |
|---|---|
| `…Demo` | Vorschau auf dem Prozessor: Einzelbaum, Hain/Wiese, Stufen nebeneinander |
| `…GlDemo` | Bestand, Wiese oder Szene mit JOGL (mit Normal-Maps) |
| `…Check` | Selbsttest der Art – endet mit „Alles in Ordnung.“ |

Bilder ohne Fenster, so wie die in diesem README:

```bash
java -Djava.awt.headless=true -cp "build/classes:src:lib/*" \
     com.dan.tree.trees60.demo.Trees60Demo --bild hain.png hain 0 auto 290 4 1600 700
#                                          Datei      Ansicht │  Stufe Tag Wind Breite Höhe
#                                                          Variante
```

### Im eigenen Code

```java
TreeSpecies erle = BlackAlder.species();

TreeGl gl = new TreeGl(erle);
gl.add(variante, x, y, z, drehung, maßstab);
gl.init(gl4);

// je Bild:
gl.setSeason(tag, schnee);
gl.setWind(wind);
gl.update(gl4, auge);          // Stufen wählen, fertige Netze hochladen
gl.draw(gl4, view, light, t);
```

Eine Wiese streuen:

```java
GrassField wiese = WildGrass.field();                     // 14 Büschel je m²
wiese.ground = FootPath.ground();                         // auf dem Fußweg-Gelände
wiese.mask = (x, z) -> Math.abs(z) < 1.2f ? 0 : 1;        // Weg frei lassen
for (GrassField.Clump c : wiese.place(gras.variantCount(), -30, -30, 30, 30))
    gl.add(c.variant(), c.x(), c.y(), c.z(), c.yaw(), c.scale());
```

---

## 🔄 Assets umwandeln

Die Original-Assets liegen als Zip in `Assets/`. Python-Skripte in `tools/` machen daraus einmalig kompakte `.dtree`-Dateien und Texturen – gleiche Eingabe ergibt die gleiche Datei.

```mermaid
flowchart LR
    subgraph Quellen
        A1[Unreal PVE<br/>USD + DynamicWind.json]
        A2[FBX + Texturen]
        A3[Megascans-Gras<br/>FBX + Opacity]
        A4[glTF-Gelände / Fels]
        A5[Megascans-Oberfläche<br/>4K-JPEGs + JSON]
    end
    A1 --> U[usd2dtree.py]
    A2 --> F[fbx2dtree.py]
    A3 --> F
    A4 --> G[gltf2dtree.py]
    A5 --> M[megascans_surface.py]
    U --> D[(.dtree + Texturen)]
    F --> D
    G --> D
    M --> S[(Albedo · Normal · Höhe · .material)]
    D --> B[TreeAsset → TreeBaker → TreeMesh]
    S --> B
    B --> R1[SoftRenderer]
    B --> R2[gl/TreeGl]
```

```bash
pip install usd-core scipy numpy pillow
tools/tree/convert_all.sh        # Bäume, Gras und am Ende auch die Böden
```

Eine Schwarzerle-Variante schrumpft dabei von 4–14 MB USD plus 144 MB Ast-Bibliothek auf 0,4–1,6 MB.

---

## 🧩 Aufbau

```
Nature/
├── src/com/dan/
│   ├── tree/            Kern: TreeAsset, TreeBaker, TreeMesh, TreeLod, TreeWind, TreeSeason, TreeSpecies
│   │   ├── gl/          JOGL-Renderer und Shader (tree.vert, tree.frag)
│   │   ├── demo/        SoftRenderer, TreeDemo, TreeGlDemo, TreeCheck
│   │   └── <art>/       blackalder, greasewood, trees60, hptree, mobiletree, supertree
│   ├── grass/           GrassField, GrassSpecies, ground/ (Rasentextur), demo/
│   │   └── <art>/       wildgrass, kikuyu, drygrass, wheatgrass, vegmix, footpath
│   └── ground/          GroundMaterial, GroundPatch, GroundBlend, MeshBuilder, GroundSpecies, demo/
│       └── <art>/       dirtrough, dirtcoarse, sandbag, corrugated, rock, trench
├── tools/               Umwandlung der Assets (Python)
├── Assets/              Original-Assets als Zip (Trees, Grass, Ground)
├── lib/                 FStyle, JOGL, …
└── docs/img/            Bilder für dieses README
```

**Herauskopieren:** Für eine einzelne Art reichen `src/com/dan/tree/` (ohne die Art-Ordner) und der Ordner der Art – bei Gras zusätzlich `src/com/dan/grass/`, bei Böden zusätzlich `src/com/dan/ground/` (jeweils ohne die Art-Ordner). Details stehen in den READMEs der Pakete.

### Neue Art hinzufügen

1. Asset nach `Assets/…` legen und mit `usd2dtree.py`, `fbx2dtree.py` oder `gltf2dtree.py` umwandeln (Zeile in `convert_all.sh` ergänzen).
2. `<Art>.java` mit `species()` anlegen – Vorlagen: `BlackAlder` (USD), `Trees60` (FBX), `WildGrass` (Gras), `Sandbag` (im Code geformt).
3. In `<art>/demo/` die drei Einzeiler `…Demo`, `…GlDemo` und `…Check` anlegen.

---

## ⚠️ Grenzen

- Der Wind ist ein Modell für kleine Winkel; bei Sturm dehnen sich einzelne Kanten leicht (unter 0,2 %).
- Die PVE-Assets (Schwarzerle, Greasewood) bringen keine Texturen mit – Rinde und Laub sind einfarbig mit Zufall je Blatt.
- In `gl/` gibt es noch keine Schattenkarte; Normal-Maps wirken nur dort, nicht im Prozessor-Renderer.
- Große Wiesen muss die App selbst in Kacheln nachladen (`GrassField.place` mit Ausschnitt, reproduzierbar).

Die vollständigen Listen stehen in den READMEs von [`tree`](src/com/dan/tree/README.md#grenzen), [`grass`](src/com/dan/grass/README.md#grenzen) und [`ground`](src/com/dan/ground/README.md#grenzen).

<div align="center">
<sub>🌿 Bäume · Gras · Böden — gebacken einmal, im Wind jeden Tag.</sub>
</div>
