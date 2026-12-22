<img width="1280" height="961" alt="UnlitRendering" src="https://github.com/user-attachments/assets/4b2c172b-2566-4338-bc67-8aadbcc836fe" />
# Java Ray Tracer

> This README is provided in English first, followed by a German version below.

## English

A Java-based ray tracer developed during the Summer Semester 2026 for the Ray Tracing course at HTW Berlin.  
The project evolved from a simple recursive ray tracer into a renderer featuring Path Tracing, Ray Marching, Constructive Solid Geometry (CSG), physically based shading, and performance optimizations.

## Preview

<img width="1917" height="1107" alt="FinalImageOfTheRayTracerProjekt" src="https://github.com/user-attachments/assets/33bee32f-150b-475c-97b3-ed99f63374b0" />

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

Rendering a 1024×768 image:

| Version | Time |
|---------|------:|
| Initial implementation | ~6 min |
| Final implementation | ~1 min 25 s |

The final version renders the scene significantly faster while also using improved lighting and a higher number of shadow rays.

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
If you downloaded the release ZIP, extract it and run:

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

Rendering eines Bildes mit 1024×768 Pixeln:

| Version | Zeit |
|---------|------:|
| Erste Implementierung | ~6 Min |
| Finale Implementierung | ~1 Min 25 s |

Die finale Version rendert die Szene deutlich schneller und verwendet gleichzeitig eine verbesserte Beleuchtung sowie eine höhere Anzahl an Schattenstrahlen.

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
Wenn du die Release-ZIP heruntergeladen hast, entpacke sie zuerst.

- **Windows:** Die enthaltene `.bat`-Datei starten
- **Andere Systeme:** Die `.jar`-Datei mit Java 21 ausführen

Beispiel:

```bash
java -jar Java-RayTracer.jar

```
Das bild mit Unlit Rendering

<img width="1280" height="961" alt="UnlitRendering" src="https://github.com/user-attachments/assets/e54fd59a-b184-4b4f-b06d-b6469ea12bcc" />

