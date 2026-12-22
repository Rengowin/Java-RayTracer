# Java Ray Tracer

> This README is provided in English first, followed by a German version below.

## English

A Java-based ray tracer developed during the Summer Semester 2026 for the Ray Tracing course at HTW Berlin.  
The project evolved from a simple recursive ray tracer into a renderer featuring Path Tracing, Ray Marching, Constructive Solid Geometry (CSG), physically based shading, and performance optimizations.

## Preview

<img width="1917" height="1107" alt="FinalImageOfTheRayTracerProjekt" src="https://github.com/user-attachments/assets/33bee32f-150b-475c-97b3-ed99f63374b0" />

### Rendering Comparison

| Unlit Rendering (Primary Rays Only) | Full Path-Traced Rendering |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/e54fd59a-b184-4b4f-b06d-b6469ea12bcc" alt="Unlit rendering" width="480" /> | <img src="https://github.com/user-attachments/assets/33bee32f-150b-475c-97b3-ed99f63374b0" alt="Full path-traced rendering" width="480" /> |

Both images show the same scene with the same geometry and materials. The unlit mode evaluates only the base material colors at primary ray intersections. Lighting, shadows, reflections, refractions, indirect lighting, ambient occlusion and fog are omitted; the procedural sky remains visible.


## Features

### Rendering
- Path tracing
- Cook-Torrance BRDF
- Reflections and refractions
- Soft shadows
- Ambient occlusion
- Anti-aliasing via jittered sampling

### Geometry
- Sphere
- Quadric
- Constructive solid geometry (CSG)
- Signed distance field (SDF) objects
- Smooth CSG via ray marching

### Environment
- Procedural sky
- Fog

### Performance
- Multithreading
- Bounding sphere optimization
- Distance-only intersection tests
- Cached transform calculations
- Deterministic sampling

## Technical Highlights

- Implemented both analytic and ray-marched intersection systems
- Designed a physically based shading model using a Cook-Torrance BRDF
- Added acceleration strategies to significantly reduce render time
- Balanced image quality and performance through sampling and multithreading

## Performance

Approximate render times observed during development:

| Version | Time |
|---------|------:|
| Initial implementation | ~6 min |
| Final implementation | ~1 min 25 s |

Multithreading was already present in the earlier implementation. Later optimizations included bounding spheres, distance-only intersection tests and cached transform calculations.

These timings are approximate historical observations. Resolution, sampling settings and lighting complexity may differ between versions, so they illustrate development progress rather than a controlled benchmark.

## Development Progress

- Early skybox-only stage
- Fog integration
- Ambient occlusion
- Material and lighting fixes
- Final path-traced render

<img width="2000" height="1600" alt="BildFurReadMeVlt" src="https://github.com/user-attachments/assets/27ee4802-4989-461c-a6d0-c2e912ac716c" />


## What I Learned

- Fundamentals of ray tracing, ray-object intersections, and recursive ray evaluation
- Working with coordinate transformations and different geometric representations
- Differences between analytic ray tracing and SDF-based ray marching
- How sampling is used for anti-aliasing, soft shadows, ambient occlusion, and path tracing
- Fundamentals of physically based lighting and material evaluation

## Running the Project

### Requirements
- Java 21 or later

### Run from the release
Download the ZIP from [GitHub Releases](https://github.com/Rengowin/Java-RayTracer/releases), extract it and run:

- **Windows:** double-click the included `.bat` file, or run the `.jar` manually
- **Other systems:** run the `.jar` with Java 21

Example:

```bash
java -jar Java-RayTracer.jar
```

## Future Improvements

- Russian roulette path termination for deeper recursion
- Texture mapping
- Animation
- Color variation effects

---

## Deutsch

Ein Java-basierter Raytracer, entwickelt im Rahmen des Ray-Tracing-Kurses an der HTW Berlin im Sommersemester 2026.  
Das Projekt hat sich von einem einfachen rekursiven Raytracer zu einem Renderer mit Path Tracing, Ray Marching, Constructive Solid Geometry (CSG), physikalisch basierter Beleuchtung und Performance-Optimierungen weiterentwickelt.

## Vorschau

<img width="1917" height="1107" alt="FinalImageOfTheRayTracerProjekt" src="https://github.com/user-attachments/assets/33bee32f-150b-475c-97b3-ed99f63374b0" />

### Rendering-Vergleich

| Unlit Rendering (Primary Rays Only) | Vollständig beleuchtetes Path-Tracing-Rendering |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/e54fd59a-b184-4b4f-b06d-b6469ea12bcc" alt="Unlit rendering" width="480" /> | <img src="https://github.com/user-attachments/assets/33bee32f-150b-475c-97b3-ed99f63374b0" alt="Full path-traced rendering" width="480" /> |

Beide Bilder zeigen dieselbe Szene mit derselben Geometrie und denselben Materialien. Im Unlit-Modus werden nur die Materialgrundfarben an den primären Strahltreffern ausgewertet. Beleuchtung, Schatten, Reflexionen, Lichtbrechung, indirekte Beleuchtung, Ambient Occlusion und Nebel entfallen; der prozedurale Himmel bleibt erhalten.


## Features

### Rendering
- Path Tracing
- Cook-Torrance BRDF
- Spiegelungen und Brechungen
- Weiche Schatten
- Ambient Occlusion
- Anti-Aliasing mit Jittered Sampling

### Geometrie
- Sphere
- Quadric
- Constructive Solid Geometry (CSG)
- Signed Distance Field (SDF) Objekte
- Smooth CSG mit Ray Marching

### Umgebung
- Prozeduraler Himmel
- Nebel

### Performance
- Multithreading
- Bounding-Sphere-Optimierung
- Distance-only Intersection Tests
- Zwischenspeichern von Transformationsberechnungen
- Deterministisches Sampling

## Technische Highlights

- Implementierung von analytischen und Ray-Marching-basierten Schnittsystemen
- Entwicklung eines physikalisch basierten Shading-Modells mit Cook-Torrance BRDF
- Optimierungen zur deutlichen Reduzierung der Renderzeit
- Ausbalancierung von Bildqualität und Performance durch Sampling und Multithreading

## Performance

Ungefähre Renderzeiten während der Entwicklung:

| Version | Zeit |
|---------|------:|
| Erste Implementierung | ~6 Min |
| Finale Implementierung | ~1 Min 25 s |

Multithreading war bereits in der früheren Implementierung vorhanden. Spätere Optimierungen umfassten Bounding Spheres, Distance-only Intersection Tests und das Zwischenspeichern von Transformationsberechnungen.

Die Zeiten sind ungefähre historische Beobachtungen. Auflösung, Sampling-Einstellungen und Beleuchtungskomplexität können sich zwischen den Versionen unterscheiden. Die Angaben veranschaulichen daher den Entwicklungsfortschritt und sind kein kontrollierter Benchmark.

## Entwicklungsverlauf

- Erste Phase mit reinem Skybox-Rendering
- Nebel-Integration
- Ambient Occlusion
- Material- und Lichtverbesserungen
- Finale Path-Traced Version

<img width="2000" height="1600" alt="BildFurReadMeVlt" src="https://github.com/user-attachments/assets/27ee4802-4989-461c-a6d0-c2e912ac716c" />


## Was ich gelernt habe

- Grundlagen von Ray Tracing, Strahl-Objekt-Schnittberechnungen und rekursiver Strahlverfolgung
- Umgang mit Koordinatentransformationen und unterschiedlichen Geometrierepräsentationen
- Unterschiede zwischen analytischem Ray Tracing und SDF-basiertem Ray Marching
- Einsatz von Sampling für Anti-Aliasing, weiche Schatten, Ambient Occlusion und Path Tracing
- Grundlagen physikalisch basierter Beleuchtungs- und Materialmodelle

## Zukünftige Verbesserungen

- Russisches Roulette zur Terminierung tiefer Rekursionen
- Texture Mapping
- Animation
- Farbvariationen

## Ausführen des Projekts

### Voraussetzungen
- Java 21 oder höher

### Starten über die Release-Version
Lade die ZIP-Datei unter [GitHub Releases](https://github.com/Rengowin/Java-RayTracer/releases) herunter und entpacke sie.

- **Windows:** Die enthaltene `.bat`-Datei starten
- **Andere Systeme:** Die `.jar`-Datei mit Java 21 ausführen

Beispiel:

```bash
java -jar Java-RayTracer.jar
```
