# SPS · Sistema Personal de Salud

App web para seguir un plan de alimentación y entrenamiento: calcula tu objetivo diario de calorías y proteína, registra comidas y rutinas de gimnasio, y proyecta cuándo vas a llegar a tu meta de peso según tu ritmo real.

**Probarla:** https://ricardokieffer.github.io/sps-personal/

![Pantalla Hoy de SPS](docs/capturas/hoy.png)

## Qué problema resuelve

Las apps de calorías más conocidas están pensadas para otros países: sus bases de datos no tienen milanesa al horno, mate cocido ni yogur Ramolac, y separan la comida del entrenamiento. SPS reúne todo en un solo lugar, con alimentos y porciones de Argentina, y responde la pregunta que importa: **a este ritmo, ¿cuándo llego a mi meta?**

## Funcionalidades

| Pestaña | Qué hace |
|---|---|
| **Hoy** | Calorías restantes, macros del día, registro rápido de peso, pasos, sueño y agua, el entrenamiento que toca y un menú sugerido |
| **Comidas** | Registro por desayuno, almuerzo, merienda y cena con más de 120 alimentos argentinos, alimentos propios y 8 menús armados que cumplen el objetivo |
| **Rutina** | Tres programas de entrenamiento, casi 100 ejercicios por grupo muscular, registro de peso y repeticiones por serie, temporizador de descanso e historial |
| **Progreso** | Gráfico de peso con el plan, tu tendencia real y las metas; ritmo semanal, constancia, patrones por día y medidas corporales |
| **Plan** | Perfil, metas con fechas y un aviso que evalúa si cada meta es realista |

<p>
  <img src="docs/capturas/progreso.png" alt="Pestaña Progreso con el gráfico de peso" width="49%">
  <img src="docs/capturas/comidas.png" alt="Pestaña Comidas con el registro del día" width="49%">
</p>

## Cómo calcula

- **Gasto diario:** fórmula de Mifflin-St Jeor según sexo, edad, altura, peso y nivel de actividad.
- **Objetivo:** gasto menos el déficit elegido, con 150 kcal más los días de gimnasio y 150 menos los de descanso. Nunca baja de un mínimo seguro (1.600 kcal en hombres y 1.300 en mujeres).
- **Proteína:** 1,5 g por kilo de peso.
- **Proyección:** 7.700 kcal por kilo de grasa para el plan teórico, y una regresión lineal sobre tus pesajes de las últimas tres semanas para el ritmo real. Con eso estima la fecha en que llegás a cada meta.
- **Realismo de las metas:** si una meta exige un déficit demasiado grande para la fecha elegida, la app lo advierte y sugiere ajustarla.

Los objetivos se recalculan solos con cada pesaje nuevo. Son estimaciones generales y no reemplazan la consulta con un profesional de la salud.

## Detalles técnicos

- **Un solo archivo** de HTML, CSS y JavaScript, sin frameworks ni dependencias.
- **Guarda los datos en tu navegador** (`localStorage`), así que no hace falta crear una cuenta.
- **Pensada para el celular:** pestañas abajo en el teléfono y arriba en la computadora, y tema claro u oscuro según el sistema.
- **Gráficos propios en SVG**, sin bibliotecas externas.

<p align="center"><img src="docs/capturas/celular.png" alt="SPS en el celular con tema oscuro" width="260"></p>

### Versión dentro de Claude

La app nació como un artefacto de Claude. En esa versión, además, sincroniza los datos con la cuenta del usuario entre dispositivos y suma una pestaña **Asesor**: un chat con IA que registra comidas y ejercicios a partir de lo que le contás («comí milanesa con puré en el almuerzo») y sugiere qué comer con las calorías que quedan. En GitHub Pages esas dos funciones no están disponibles y la app se adapta sola: guarda en el navegador y oculta el Asesor.

## Cómo usarla en tu computadora

Descargá el repositorio (**Code → Download ZIP**) y abrí `index.html` con el navegador.

## Autor

**Ricardo Kieffer** · [LinkedIn](https://www.linkedin.com/in/ricardo-kieffer) · [GitHub](https://github.com/ricardokieffer)
