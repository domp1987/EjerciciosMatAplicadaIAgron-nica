# Hidropónico NFT de 4 niveles en PVC — Modelo 3D

Modelo 3D de un sistema hidropónico tipo **NFT** (película de nutrientes) armado con tubería de PVC: 4 tubos de cultivo de 3" sobre una estructura en "A" de PVC de ½", con electrobomba sumergible y balde como depósito.

![Vista 3D del hidropónico](vista-3d.png)

## Archivos

| Archivo | Contenido |
|---|---|
| [`index.html`](index.html) | Visor 3D interactivo (Three.js): girar, acercar, vistas Frente / Lado / 3/4, cambiar medidas y descargar el modelo |
| [`hidroponico.stl`](hidroponico.stl) | Modelo en STL, **en milímetros**, sin plantas (Blender, Fusion 360, SketchUp, impresión 3D) |
| [`hidroponico.obj`](hidroponico.obj) | Modelo en OBJ, **en milímetros**, sin plantas |
| [`vista-3d.png`](vista-3d.png) | Imagen de referencia del modelo |

Para abrir el visor localmente basta con abrir `index.html` en el navegador (necesita internet para cargar Three.js desde CDN).

## Resumen

| Dato | Valor |
|---|---|
| Niveles (tubos de cultivo) | 4 |
| Sitios de cultivo | 20 (5 por tubo) |
| Altura total | 1,56 m |
| Largo del tubo de cultivo | 1,00 m (con tapas) |
| Ancho entre ejes de los marcos | 1,16 m |
| Profundidad de la base | 0,34 m |
| Volumen de los tubos llenos | ≈ 21 L |
| Tubería de ½" de la estructura | ≈ 11,4 m |

## Medidas

| Elemento | Valor | Fuente |
|---|---|---|
| Tubo de cultivo | PVC 3" (89 mm), 1,00 m con tapas | medido |
| Huecos para canastillas | 5 por tubo, de 2" (51 mm) | medido |
| Estructura | PVC ½" (21 mm) | medido |
| Altura total (tubo vertical derecho) | 1,56 m | medido |
| Profundidad de la base (hacia atrás) | 0,34 m | medido |
| Diagonal de la cruz en "X" de la base | 1,21 m | medido |
| Diagonal trasera | 1,35 m | medido |
| Altura de los tubos (eje), de abajo arriba | 0,36 · 0,73 · 1,10 · 1,48 m | estimada de las fotos |
| Ancho entre ejes de los marcos | 1,16 m | calculado (cuadra con la X de 1,21 m y la base de 0,34 m) |
| Caneca (depósito) | 29 cm de alta | medido |
| Unión de la pata trasera con la delantera | ≈ 1,27 m | estimada de las fotos |

## Estructura

### Marco lateral (cada lado)

Visto de lado, cada marco es un **triángulo**: pata delantera inclinada, travesaño lateral en la base y riostra diagonal que baja hasta la esquina trasera. La pata trasera es vertical y se apoya sobre la riostra.

```
            ┌─ codo (izq.) / sale la manguera (der.)
            │
     tubo 4 ●
            ●── tee ─ codo ─┐        ← la pata trasera cuelga de aquí
     tubo 3 ●               │
            │               │  pata trasera (vertical)
     tubo 2 ●               │
            │               │
     tubo 1 ●               │
            ●─ tee          │
            │╲   riostra    │
            │  ╲            │
     tee+semi ●  → X  ╲─────● tee (sobre la riostra)
            │      tee+semi → X ╲
   tee+semi ●──── travesaño lateral ────● esquina trasera (tee + semicodo)
   terminal ▀                           ▀ terminal
   (frente)                              (pared)
```

- **Pata delantera inclinada**: sube desde el piso inclinándose hacia atrás. Lleva las tees donde se conectan los 4 tubos de cultivo y los registros. En el lado derecho es el tubo de subida del agua.
- **Riostra diagonal**: sale de la pata delantera con una tee a la altura del tubo de abajo (≈ 0,30 m) y baja **en diagonal** hasta la esquina trasera, junto a la pared. No hay poste vertical atrás: la riostra llega directo a la esquina.
- **Esquina trasera**: une la riostra con el travesaño lateral (tee + semicodo) y lleva debajo un **adaptador terminal de ½"** como pie.
- **Pata trasera**: cuelga de un codo bajo el tubo superior, unida a la pata delantera con una tee, y baja **vertical** hasta apoyarse con una tee sobre la riostra, cerca de la esquina trasera.
- **Pie delantero**: de abajo hacia arriba, **adaptador terminal de ½"** → **tee** de donde sale el travesaño lateral con su **semicodo de 45°** → **tee** de donde sale el travesaño en X con su **semicodo**.

### Entre los dos marcos

- **Cruz en "X" en la base**: dos travesaños que van de la pata delantera de un lado a la riostra del otro lado, cerca de su esquina trasera, cada extremo con tee + semicodo. Están a alturas algo distintas (≈ 10 a 16 cm) para cruzarse sin chocar.
- **Travesaños laterales**: uno por lado, de la pata delantera a la esquina trasera, a ≈ 7 cm del piso, con tee + semicodo en la pata delantera; forman la base del triángulo.
- **Diagonal trasera** (1,35 m): une las dos patas traseras, de abajo a la izquierda (≈ 0,42 m) a arriba a la derecha.

### Tubos de cultivo

- 4 tubos PVC de 3" × 1,00 m, con tapón en cada extremo.
- Cada tapón se une a la estructura con un **adaptador terminal de ½"** y un tramo corto de tubo de ½" hasta la tee de la pata.
- Los tubos de abajo quedan más adelante que los de arriba, porque siguen la inclinación de la pata delantera.

## Sistema hidráulico

- **Electrobomba sumergible PUMPOWER HJ-941**: 110–120 V / 60 Hz, 16 W, caudal máximo 800 L/h, altura máxima 1,3 m, IPX8.
- **Módulo de control IoT (en integración)**: un **interruptor inteligente Wi-Fi Mini Smart Switch RMW002** (802.11 b/g/n, 100–240 V CA, 16 A máx.) encenderá y apagará la electrobomba desde el celular y con horarios programados. Conexión: red a **L-In / N-In**, bomba a **L-Out / N-Out**; **S1 / S2** para un interruptor de pared opcional. Aún no está dibujado en el modelo 3D.
- La bomba va en el **balde (caneca)** de 29 cm de alto, que está en el piso junto a la pata derecha. La **manguera** sube hasta la parte alta del tubo vertical derecho.
- **Registros (llaves de paso de bola) de ½"**: 3 en el lado derecho (bajo el tubo superior, entre los tubos 1 y 2 y abajo del todo) y 2 en el izquierdo (bajo el tubo 3 y abajo del todo). Regulan el paso de agua a cada nivel y el vaciado.
- **Drenaje a la caneca**: en la pata derecha, justo encima del registro de abajo, hay una **tee**; de ella sale un **tramo corto de tubo de ½"** y luego un **codo** que apunta hacia abajo y desemboca en la caneca.
- El agua entra a cada tubo desde la pata derecha. El recorrido completo dentro de los tubos se dedujo de las fotos; conviene confirmarlo.
- La altura de bombeo es ≈ 1,50 m, por encima de los 1,3 m de la etiqueta, pero en el montaje real la bomba sí sube el agua hasta el tubo de arriba.

## Lista de materiales

| Material | Cantidad | Nota |
|---|---|---|
| Tubo PVC 3" (cultivo) | 4 × 1,00 m | con 5 huecos de 2" cada uno |
| Tapón PVC 3" | 8 | 2 por tubo |
| Adaptador terminal ½" | 12 | 8 en los tapones + 4 como pies |
| Tee PVC ½" | 24 | tubos, patas, riostras, travesaños y drenaje |
| Codo PVC ½" (90°) | 5 | parte alta de los marcos y salida del drenaje a la caneca |
| Semicodo PVC ½" (45°) | 14 | travesaños (en X y laterales), diagonales y riostras |
| Registro (llave de paso de bola) ½" | 5 | 3 derecha · 2 izquierda |
| Tubo PVC ½" | ≈ 11,4 m | 2 tubos de 6 m |
| Canastilla de 2" | 20 | una por hueco |
| Electrobomba HJ-941 | 1 | 16 W · 800 L/h |
| Interruptor inteligente Wi-Fi RMW002 | 1 | control IoT de la bomba, 16 A (en integración) |
| Manguera | ≈ 2 m | de la bomba a la parte alta |
| Balde (caneca) | 1 | 29 cm de alta; depósito de solución nutritiva |

Las cantidades de accesorios se contaron sobre el modelo; conviene comprobarlas contra el montaje real.

## Sistema de coordenadas del modelo

- Unidades: metros en el visor, **milímetros** en los archivos STL y OBJ.
- **X**: a lo ancho (izquierda −, derecha +; la bomba está a la derecha).
- **Y**: altura (piso = 0).
- **Z**: profundidad (pared ≈ 0, frente +).

## Parámetros del visor

En `index.html`, el objeto `P` contiene las medidas base:

| Parámetro | Valor | Significado |
|---|---|---|
| `L` | 1.00 | largo del tubo de cultivo (m) |
| `H` | 1.56 | altura total (m) |
| `D` | 0.34 | profundidad de la base (m) |
| `N` | 5 | huecos por tubo |
| `T` | 0.0889 | diámetro del tubo de cultivo (m) |
| `pvc` | 0.0213 | diámetro del PVC de ½" (m) |
| `levels` | 0.36, 0.73, 1.10, 1.48 | altura de cada tubo (m, para H = 1,56) |
| `stub` | 0.08 | tramo entre la tapa y la pata (m) |

Desde el panel del visor se pueden cambiar largo, altura, profundidad, número de huecos y diámetro; el modelo y la lista de materiales se recalculan.
