# El Quiltro · v1 — Contexto para Claude

> Resumen escrito por Claude el 2026-12-12 tras revisar todo lo hecho en la etapa de pruebas.
> **Esta carpeta (`C:\Dev\v1-elquiltro`) es donde empieza el desarrollo real**, entre Javi y su amigo Joaquín ("Joako").
> Todo lo anterior fue exploración desechable. Si algo de aquí choca con lo que digan Javi o Joaquín, manda lo que digan ellos.

---

## 1. El juego en una frase

Un **quiltro (perro callejero) con consciencia** despierta en un **callejón del centro de Santiago** sin recordar nada. El jugador descubre el mundo a la par que el perro, que va recuperando **fragmentos de memoria** (ligados a logros) para entender por qué es el único perro consciente. Aventura en **tercera persona**, mundo **semiabierto** por barrios.

Ideas del brainstorming (sin cerrar): sobrevivir (energía, salud, poderes desbloqueables), misiones, exploración, easter eggs, bandas de perros rivales, formar jauría y ser alfa, romance, NPC humanos, personajes "inspirados" en famosos chilenos, viajes o portales a otras regiones de Chile, música acorde a cada momento, publicidad de marcas pequeñas (con acuerdo), online "quizás después".

**"Chile implícito":** el juego no nombra Chile, pero un chileno lo reconoce (letreros pintados a mano, kioscos, carros de sopaipillas, cables enredados, botillerías, smog).

### Las 3 preguntas fundamentales — SIN RESPONDER todavía
1. ¿Cuál es el objetivo del juego?
2. ¿En qué se diferencia de otros juegos?
3. ¿Qué valor queremos darle a la experiencia?
Los docs insisten en responderlas antes de producir en serio. Si empiezan a programar sin ellas, recordarlo con suavidad, sin bloquear.

---

## 2. Dónde está cada cosa (fuera de esta carpeta)

| Ruta | Qué es |
|---|---|
| `C:\Dev\ElQuiltro\` | Carpeta de la etapa de pruebas. `README.md` + 5 `.bat` para abrir el editor, jugar y correr benchmarks |
| `C:\Dev\ElQuiltro\test_graficos\` | Proyecto Godot **desechable** de los tests gráficos 01 y 01b (~2.200 líneas de GDScript, ~312 MB de assets CC0) |
| `C:\Dev\ElQuiltro\elquiltro\docs\` | **Los documentos de diseño** (01–06), capturas y `mapa_santiago_comprimido.html`. Es un repo git con remoto `github.com/javifigueroa-mylake/elquiltro`, **sin ningún commit aún** |
| `C:\Dev\Tools\Godot\` | Godot **4.7.2 stable** portable (`Godot_v4.7.2-stable_win64.exe` y `_console.exe`) |
| `OneDrive\Documentos\Desarrollos Javi\IDEA_EL_QUILTRO\` | Ubicación original de los docs de idea (los de `elquiltro\docs` son la copia vigente) |

Documentos clave, por si hay que releer:
- `01_BRAINSTORMING.md`: la pizarra de ideas (Canva) ordenada.
- `02_PLAN_PRUEBAS_GRAFICAS.md`: hardware, escena "El Callejón", los 3 looks y las fases (0–3 hechas; 4 y 5 pendientes).
- `03_DECISIONES_Y_COSTOS.md`: tabla D1–D17, cómo conseguir el perro, qué es gratis o pagado y **riesgos legales**.
- `04_BUENAS_PRACTICAS.md`: **la "constitución" del proyecto** (proceso, git, estructura, código y optimización). Seguirla.
- `05_RESULTADOS_TEST_01.md` y `06_RESULTADOS_TEST_01b_REALISTA.md`: benchmarks y conclusiones.

---

## 3. Stack y hardware

- **Motor:** Godot 4.7.2, **GDScript** con tipado estático, renderer **Forward+** (Vulkan). Física Jolt (la que trae por defecto).
- **PC de referencia = "mínimo recomendado"** (laptop ASUS Vivobook de Javi): **RTX 3050 Laptop 4 GB VRAM**, Ryzen 9 5900HX, 16 GB RAM, 1080p. Tiene GPU integrada AMD: **hay que forzar la NVIDIA** para Godot (ya está hecho en Windows).
- **Presupuesto de rendimiento:** 60 FPS a 1080p (mínimo 45 con FSR2), ≤16,6 ms/frame, **VRAM ≤ 2,5 GB**, ≤2.000 draw calls, ≤2 M triángulos, sin tirones de shaders. Regla: **si no corre bien en este PC, no va.**
- Shell del entorno: Windows 11, PowerShell y Git Bash.

---

## 4. Lo que se aprendió en las pruebas (2026-12-09 y 2026-12-10)

Escena "El Callejón" (~40×54 m, construida **por código**) con un perro de primitivas controlable y 3 looks intercambiables, más una versión "máximo realismo".

| Look | Callejón (FPS / GPU ms) | Estrés ×9 manzanas + 30 NPC + 10 perros | VRAM |
|---|---|---|---|
| A semirrealista PBR, SDFGI | 66–71 / 13–14 | 54–59 ⚠️ | ~780 MB |
| A semirrealista PBR, SSIL | 77–79 / 12 | 69–77 ✅ | ~450 MB |
| B toon estilizado | 164–175 / 5 | 140–159 ✅ | ~390 MB |
| C retro low-poly con fotos | ~500 / 1 | ~280 ✅ | ~240 MB |
| **01b realista**, VoxelGI | 60–65 / 15–16 | 57–64 ⚠️ | ~880 MB |
| **01b realista**, VoxelGI + **FSR2** | **81–90** / 11 | **73–83** ✅ | ~890 MB |

Conclusiones:
1. Los 3 estilos corren. **La VRAM no es problema** (<1 GB de 4).
2. Realista es viable **solo con FSR2 activado por defecto** y luz horneada (LightmapGI) o SSIL. Contar con que el contenido final cuesta 2–3 veces más que el greybox.
3. **El realismo no lo limita la GPU, sino el tiempo de producción de assets.** Y con escenario realista, el perro y las personas tienen que ser modelos animados buenos (valle inquietante).
4. Los assets de Poly Haven se ven europeos: para que se sienta Santiago faltan props locales propios.
5. **Recomendación vigente:** decidir entre "A liviano" (SSIL o lightmaps) y B, o un **híbrido** (iluminación y atmósfera realistas con perro y props algo estilizados). C, si se prioriza un mapa gigante y producir rápido.

**Estilo gráfico (D7): NO decidido.** Faltaba que Javi y Joaquín votaran viendo capturas o jugando los tests.

---

## 5. Mapa: "Santiago comprimido" (propuesta, ver `docs/mapa_santiago_comprimido.html`)

- Origen en la **Plaza de Armas**. Hasta **600 m** todo queda a escala real; más allá, cada km real se vuelve **~420 m** de juego (K = 0,42), manteniendo las direcciones.
- **Celdas de carga de 250 m**; en memoria solo entre 9 y 25 a la vez (Godot no trae streaming: se hace con `ResourceLoader.load_threaded_request()`).
- Perro corriendo a ~8 m/s.
- **Hechos a mano:** Plaza de Armas, La Moneda, Mercado Central, La Vega, Cerro Santa Lucía, Bellavista/Pío Nono, cumbre del San Cristóbal y funicular, Estación Central.
- **Generados + detalles:** Estación Mapocho, Bellas Artes/Parque Forestal, Lastarria, Plaza Baquedano, Yungay/Brasil, Parque O'Higgins.
- **Telón de fondo:** Costanera Center, Providencia, la cordillera.
- Bordes naturales: el río Mapocho (los puentes como pasos obligados), la Alameda (la avenida peligrosa) y la Autopista Central (zanja con pocos cruces).
- Recomendación de alcance: **v1 = un barrio del centro como vertical slice**, no todo el mapa.

---

## 6. Decisiones (estado al 2026-12-12: todas ⏳, solo recomendaciones)

Motor Godot 4.7.2 + GDScript (prácticamente confirmado por los tests) · tercera persona · zonas conectadas por barrios · v1 = un barrio · PC Windows primero (Steam + itch.io) · español chileno + subtítulos en inglés · perro sin nombre · sin online en v1 (sin cerrar la puerta en el código) · famosos solo "inspirados o parodias" · pago único barato · Chile implícito.

**El perro (lo más crítico y caro):** prototipar con CC0 (Quaternius, Kenney), y decidir el diseño final **después** de elegir el estilo. Opciones: Blender propio, comprado (USD 20–150, revisar la licencia) o encargado a un freelance (USD 300–2.000+, con cesión de derechos). Mixamo **no** sirve para cuadrúpedos (solo para NPC humanos).

### Riesgos legales (no olvidar)
- **Google Maps:** prohibido construir el mundo con sus datos o modelos 3D. Solo como referencia visual. Para calles reales: **OpenStreetMap** (ODbL, con atribución).
- Derecho a la propia imagen (famosos), marcas reales (parodias tipo "Ripli") y música con licencia.
- **Acuerdo escrito Javi–Joaquín** sobre propiedad intelectual, ganancias y salida: pendiente y muy recomendado.
- Mantener un `ASSET_LICENSES.md` con cada asset externo.

---

## 7. Cómo trabajar en v1 (resumen de `04_BUENAS_PRACTICAS.md`)

**Proceso:** GDD corto y vivo · 3 pilares de diseño · prototipo → vertical slice (10–15 min con calidad final) → producción · lista "v1 / después / nunca" · hitos de 2–4 semanas · `DECISIONES.md` con fecha y motivo.

**Git:** desde el día 1, **fuera de OneDrive**. Git LFS para binarios (png, blend, glb, wav, ogg, fbx, exr). Ignorar `.godot/` y los builds. Ramas `main` (siempre jugable) y `feature/x`, con PR revisado por el otro. Commits pequeños (`feat:`, `fix:`). Escenas pequeñas para evitar conflictos en `.tscn`.

**Estructura `res://` por feature:** `addons/ autoload/ entities/{dog,npc_human,npc_dog}/ world/{districts,props,environment}/ systems/ ui/ audio/{music,sfx}/ data/ shaders/ tests/`.

**Código:**
- Código e identificadores **en inglés**; textos del juego en archivos de traducción (nunca hardcodeados). Los docs y la comunicación con Javi, en español.
- Tipado estático siempre (warning *untyped declaration* activado). `snake_case` para archivos, variables y funciones; `PascalCase` para clases y nodos; `UPPER_SNAKE` para constantes; señales en pasado (`memory_unlocked`).
- Composición (`HealthComponent`, `StaminaComponent`, `SmellComponent`) · "llamar hacia abajo, señalar hacia arriba" · pocos autoloads (`GameState`, `AudioManager`, `SaveSystem`, bus `Events`) · datos en `Resource .tres` · máquinas de estado + `AnimationTree` · `@export` en vez de números mágicos · Input Map con acciones con nombre.

**Assets:** 1 unidad = 1 m · glTF `.glb` · texturas en potencia de 2, máximo 2K, compresión VRAM y ORM empaquetado · trim sheets para arquitectura · OGG para música y WAV para SFX. Presupuesto de tris: perro 15–30k, NPC 5–15k, props 100–3k, fachadas 500–5k.

**Optimización:** medir antes de optimizar · MultiMesh para lo repetido · LOD + visibility ranges · occlusion culling horneado (clave en ciudad) · LightmapGI para lo estático · pocas luces con sombra · FSR2 como opción · IA de NPC lejanos pausada o a menor frecuencia · colisiones simples.

**Calidad:** escenas de prueba aisladas en `tests/` · GUT o GdUnit4 para lógica pura · benchmark fijo antes de cada hito · exportar builds seguido · opciones gráficas desde temprano.

### Checklist de arranque (todo pendiente)
- [ ] Repo GitHub + LFS + `.gitignore` (¿reutilizar el remoto `javifigueroa-mylake/elquiltro` o crear uno nuevo para v1? **Preguntar.**)
- [ ] Estructura de carpetas y `project.godot` (renderer, tipado estricto, Input Map, 1920×1080)
- [ ] `README.md`, `DECISIONES.md`, `ASSET_LICENSES.md`, `GDD.md`
- [ ] Acuerdo escrito Javi–Joaquín
- [ ] Tablero de tareas y primer hito

---

## 8. Qué se puede reutilizar del prototipo (`test_graficos/scripts/`)

Sirve como **referencia**, no para copiarlo tal cual: el prototipo construye todo por código y el proyecto real debería usar escenas `.tscn` y `Resource`.
- `entities/dog.gd`: `CharacterBody3D` con movimiento relativo a la cámara, sprint, salto, olfatear y trote procedural (pares diagonales). Además, IA simple de deambular.
- `camera/camera_rig.gd`: cámara en 3.ª persona con `SpringArm3D` (no atraviesa muros), con captura del mouse.
- `core/game_input.gd`: acciones `move_*`, `sprint`, `jump` y `sniff` (en v1 van al Input Map del proyecto).
- `debug/debug_hud.gd` y `debug/benchmark.gd`: HUD de métricas (`Performance.get_monitor`) y benchmark automático (`-- --benchmark`) que escribe CSV, MD y capturas. **Muy útil para llevarlo a `tests/`.**
- `realismo/facade_kit.gd`, `model_lib.gd`, `decal_factory.gd` y `realism_materials.gd`: kit modular de fachadas, carga de glTF CC0, decals y materiales 2K con parallax.
- `looks/look_manager.gd` + `shaders/` (toon, outline, retro, pixelado y post cinematográfico): para cuando se elija el look.
- Assets CC0 ya descargados en `test_graficos/assets/` (Poly Haven y ambientCG): texturas, HDRIs, 26 modelos de props y decals.

---

## 9. Próximos pasos que estaban sobre la mesa

1. **Votar el look** (Javi + Joaquín) con las capturas y los tests (`2_Jugar_Test_Callejon.bat`, `4_Jugar_Test_Realista.bat`; Tab cambia de escena).
2. **Responder las 3 preguntas fundamentales** y escribir los pilares.
3. **Test 02, el perro:** modelo animado real (CC0 y uno comprado) en el look elegido, con `AnimationTree` (caminar, trotar, correr, sentarse y olfatear).
4. Probar LightmapGI, props chilenos propios (fotos del centro → texturas) y que Joaquín corra los benchmarks en su PC.
5. Montar el esqueleto de v1 aquí, siguiendo la sección 7.

---

## 10. Estado de esta carpeta

Al 2026-12-12 solo contiene `hola.txt` (vacío) y este archivo. No es repo git todavía. Actualizar este `CONTEXTO_INICIAL.md` cuando se tomen decisiones o cambie la estructura.
