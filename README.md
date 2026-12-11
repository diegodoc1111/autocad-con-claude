# Claude hace tus planos de AutoCAD: 5 skills

Guía gratis en español de [@soydiegoosorio](https://instagram.com/soydiegoosorio). Le describes el plano a Claude en español y te entrega un archivo `.dxf` listo para abrir y editar en AutoCAD.

**Página con el paso a paso:** https://diegodoc1111.github.io/autocad-con-claude/

## Las 5 skills

| Skill | Qué hace |
|---|---|
| [`planta-arquitectonica`](skills/planta-arquitectonica) | Planta de una casa o un local: muros, puertas, ventanas, muebles, cotas, cuadro de áreas y membrete |
| [`cuadro-de-construccion`](skills/cuadro-de-construccion) | Polígono de un terreno con rumbos, distancias, superficie, perímetro y cuadro de construcción |
| [`perfil-de-terreno`](skills/perfil-de-terreno) | Perfil de un camino con rasante, pendientes, corte, terraplén y tabla de elevaciones |
| [`brida-mecanica`](skills/brida-mecanica) | Plano de taller de una brida: vista frontal, corte A-A, cotas y cuadro de datos |
| [`diagrama-unifilar`](skills/diagrama-unifilar) | Cuadro de cargas y diagrama unifilar de una casa: interruptores, calibres y balanceo de fases (pensado para México, 220/127 V) |

## Instálalas con un mensaje

En Claude Code:

```text
Instala las skills de AutoCAD de este repositorio siguiendo su archivo INSTALAR.md: https://github.com/diegodoc1111/autocad-con-claude
```

Claude copia las 5 skills, instala las librerías de Python que usan (`ezdxf`, `matplotlib`, `shapely`) y prueba un ejemplo. Después reinicia Claude Code para que las cargue.

## Requisitos

- Claude Code (plan Pro de Claude).
- AutoCAD o cualquier programa que abra archivos `.dxf`.
- Python 3: si no lo tienes, Claude te dice cómo instalarlo.

## Importante

Los planos y los cálculos son un punto de partida. Las medidas de norma (ASME, NOM-001-SEDE) y los cálculos estructurales o eléctricos los revisa y firma el profesional responsable.

## Licencia

Código abierto con licencia MIT (ver [LICENSE](LICENSE)).

## Fuentes verificadas (11-dic-2026)

- Qué hace cada skill y cómo se instala: los `SKILL.md` de `skills/` y `INSTALAR.md`. Las 5 se probaron con sus ejemplos el 11-dic-2026 (el cuadro de construcción da 1,680.014 m²).
- Comandos de instalación de Claude Code: https://code.claude.com/docs/en/setup
- Las imágenes de la página son planos reales que hizo Claude Code con estas skills para el video.
