# Simulación de la Línea B del subte de Buenos Aires

Modelo basado en agentes, hecho en NetLogo, que simula la Línea B minuto a minuto: 17 estaciones, hasta 25 trenes y unos 180.000 pasajeros por día. Permite ver cómo cambian la espera y la ocupación cuando sube la demanda, faltan trenes o se cierran estaciones.

Trabajo final de Sistemas de Tiempo Real, Ingeniería en Computación, Facultad de Informática, Universidad Nacional de La Plata (2025).

![Interfaz del modelo: controles y métricas a la izquierda, gráfico de ocupación a la derecha y mapa de la línea abajo](docs/img/interfaz.png)

## Resultados

Comparamos un día normal con tres escenarios:

| Escenario | Qué cambia | Espera promedio |
| --- | --- | ---: |
| Día normal | 17 trenes y el resto de los valores por defecto | 6,40 min |
| Evento masivo | La tasa de llegada sube de 50 a 82 durante unas tres horas de la tarde | 6,37 min |
| Menos trenes | 10 trenes en lugar de 17 | 10,82 min |
| Estaciones cerradas | Uruguay y Callao fuera de servicio | 5,82 min |

La espera es el promedio acumulado desde el inicio de la simulación. En «Menos trenes» se leyó a las 19:21; en los demás, después del cierre del servicio.

<table>
  <tr>
    <td align="center"><img src="docs/img/dia-normal.png" width="400" alt="Día normal: dos picos de casi 11.000 pasajeros, a la mañana y a la tarde"><br>Día normal</td>
    <td align="center"><img src="docs/img/evento-masivo.png" width="400" alt="Evento masivo: entre los dos picos aparece una meseta de unos 7.000 pasajeros"><br>Evento masivo</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/img/menos-trenes.png" width="400" alt="Menos trenes: los picos llegan a casi 12.000 pasajeros y el de la mañana tarda más en bajar"><br>Menos trenes</td>
    <td align="center"><img src="docs/img/estaciones-cerradas.png" width="310" alt="Estaciones cerradas: el pico de la tarde no llega a 9.000 pasajeros"><br>Estaciones cerradas</td>
  </tr>
</table>

Los gráficos muestran los pasajeros en el sistema, entre andenes y trenes, a lo largo del día. El eje vertical llega a 12.000 en los cuatro; el horizontal está en minutos y su escala cambia de uno a otro.

- **Día normal.** Hay dos picos de casi 11.000 pasajeros en el sistema, a las 8 y a las 19. Entre uno y otro la ocupación ronda los 4.200.
- **Evento masivo.** La ocupación llega a unos 7.000 pasajeros, pero la espera casi no cambia: los trenes van al 42 % de su capacidad y todavía tienen lugar.
- **Menos trenes.** Es el escenario que más empeora la espera. Al terminar el pico de la tarde, los trenes van al 72 % de su capacidad y hay 4.652 personas esperando.
- **Estaciones cerradas.** La espera baja, porque los trenes no paran ahí y completan antes el recorrido. El costo no se ve en esta métrica: quienes iban a salir de esas estaciones dejan de contarse.

## Cómo correrlo

1. Instalar [NetLogo](https://netlogo.org) 7.0 o posterior.
2. Abrir `subte.nlogox`.
3. Tocar **Setup** y después **Go**. El día empieza a las 0 h y el servicio a las 5, así que durante los primeros 300 ticks el gráfico queda en cero.

También corre en el navegador, sin instalar nada: abrir [NetLogo Web](https://netlogoweb.org/launch), tocar **Upload a Model** y elegir `subte.nlogox`.

Para probar los escenarios:

- **Evento masivo:** con la simulación en marcha, subir `tasa-llegada-pasajeros` y volver a bajarla un rato después.
- **Menos trenes:** bajar `cantidad-trenes` y tocar **Setup** de nuevo.
- **Estaciones cerradas:** escribir el nombre en `estacion-seleccionada` y tocar **cerrar-estacion**. Con **abrir-estacion** vuelve a funcionar.

Los nombres de las estaciones van sin tilde y con mayúscula inicial: Alem, Florida, Pellegrini, Uruguay, Callao, Pasteur, Pueyrredon, Gardel, Medrano, Gallardo, Malabia, Dorrego, Lacroze, Tronador, Incas, Echeverria y Rosas.

## Cómo funciona

Cada tick es un minuto y un día dura 1.440 ticks. El servicio va de 5 a 23 h. Hay tres tipos de agentes:

- **Estaciones.** En cada minuto, cada estación abierta puede recibir un grupo de hasta 18 pasajeros, según una probabilidad configurable y el lugar que quede. En hora pico (de 6 a 8 y de 18 a 19) esa probabilidad se multiplica por 2,5, con tope en 100 %.
- **Pasajeros.** Eligen destino según la hora y el lugar. De 7 a 8, quienes salen de las estaciones residenciales (de Lacroze a Rosas) van al centro. De 18 a 19, quienes salen del centro (de Alem a Callao) van a las residenciales. El resto viaja a una estación al azar.
- **Trenes.** Salen de Rosas y van y vienen hasta Alem. Solo suben a quienes viajan en su mismo sentido y, si no entran todos, el modelo elige al azar quiénes suben.

```mermaid
flowchart TD
    A["El tren llega a una estación"] --> B{"¿Está abierta?"}
    B -- No --> C["Sigue sin parar. Quienes bajaban ahí pasan a la próxima estación abierta"]
    B -- Sí --> D["Bajan quienes llegaron a destino"]
    D --> E{"¿Queda lugar?"}
    E -- Sí --> F["Suben quienes van en el mismo sentido, hasta completar la capacidad"]
    E -- No --> G["Espera 2 minutos y sale"]
    F --> G
```

### Parámetros

| Control | Rango | Por defecto | Qué define |
| --- | --- | ---: | --- |
| `cantidad-trenes` | 5 a 25 | 17 | Trenes en circulación |
| `capacidad-tren` | 50 a 1.200 | 800 | Pasajeros por tren |
| `velocidad-tren` | 1 a 12 | 10 | Distancia que avanza un tren por minuto. Entre una estación y la siguiente hay 11,25 |
| `tasa-llegada-pasajeros` | 0 a 100 | 50 | Probabilidad, en %, de que llegue un grupo a cada estación en cada minuto |
| `capacidad-central` | 200 a 1.000 | 800 | Pasajeros que pueden esperar en cada estación de Alem a Callao |
| `capacidad-residencial` | 100 a 600 | 500 | Pasajeros que pueden esperar en cada una de las demás |

### Métricas

La interfaz muestra en vivo los pasajeros en el sistema, los que están esperando y el total acumulado; la hora del día; la espera promedio, en minutos, y la saturación de los trenes, que va de 0 (vacíos) a 1 (llenos).

### Datos

La demanda está ajustada al promedio de 183.561 pasajeros por día que surge de los datos abiertos de la Ciudad, como los [viajes por molinete](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes) de SBASE. Con los valores por defecto, el día normal del modelo generó 183.915.

## Problemas que resolvimos

- **Los trenes se salteaban estaciones.** En cada tick avanzaban una distancia fija y podían pasar de largo sin frenar, así que la ocupación crecía sin parar. Ahora, si la próxima estación está más cerca que ese avance, el tren se mueve justo hasta ahí.
- **La ocupación no bajaba después de la hora pico.** Los pasajeros subían al primer tren que llegaba, aunque fuera en sentido contrario, y hacían un viaje mucho más largo. Ahora cada tren solo sube a quienes van en su dirección.

## Limitaciones

- Cada escenario se midió con una sola corrida. Como el modelo usa azar, falta repetir cada uno y reportar cuánto varía.
- Los trenes salen de Rosas cada 30 minutos fijos. Con 17 trenes terminan circulando casi de a pares, con huecos de 12 a 16 minutos entre un par y el siguiente, y eso alarga la espera.
- Cuando se cierra una estación, los pasajeros que iban a salir de ahí no se trasladan a las vecinas.
- El tiempo avanza de a un minuto, así que cambios chicos de velocidad no siempre se notan: con `velocidad-tren` entre 6 y 10 el viaje dura lo mismo. Con 11, los trenes frenan dos veces por estación y la espera se duplica.

## Informe

El [informe final](docs/informe-final.pdf) tiene el contexto, los diagramas de flujo de cada agente y el análisis completo.

## Autoría

Lautaro Platz. Proyecto hecho en grupo, junto con otros dos estudiantes.
