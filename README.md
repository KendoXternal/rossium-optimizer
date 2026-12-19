<p align="center">
  <img src="assets/brand/banner.svg" alt="ROSSIUM Optimizer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/KendoXternal/rossium-optimizer/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/KendoXternal/rossium-optimizer?style=for-the-badge&label=versi%C3%B3n&color=7c3aed"></a>
  <a href="https://github.com/KendoXternal/rossium-optimizer/releases"><img alt="Descargas" src="https://img.shields.io/github/downloads/KendoXternal/rossium-optimizer/total?style=for-the-badge&label=descargas&color=18181b"></a>
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-18181b?style=for-the-badge&logo=windows">
  <img alt=".NET 9 Native AOT" src="https://img.shields.io/badge/.NET%209-Native%20AOT-18181b?style=for-the-badge&logo=dotnet">
</p>

<p align="center">
  <b>Conoce tu PC, decide qué mejorar y comprueba el resultado.</b><br>
  Un programa de escritorio para Windows que reúne diagnóstico, ajustes reversibles y mediciones reales en un solo lugar.
</p>

<p align="center">
  <a href="https://github.com/KendoXternal/rossium-optimizer/releases/latest/download/rossium-optimizer.exe"><b>⬇ Descargar la última versión</b></a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Novedades</a>
  &nbsp;·&nbsp;
  <a href="SECURITY.md">Seguridad</a>
</p>

---

<p align="center">
  <img src="docs/images/optimizer-v1832-inicio.webp" alt="Pantalla de inicio de ROSSIUM Optimizer" width="88%">
</p>

## Qué hace

| | |
|---|---|
| **Asistente y Autotune** | Analiza tu hardware y tu uso (juego competitivo, streaming, trabajo, portátil) y propone solo los ajustes que tienen sentido para tu equipo. |
| **Ajustes reversibles** | Más de 220 ajustes de rendimiento, energía, latencia, red, privacidad y servicios, cada uno con explicación y nivel de riesgo. Todo queda en el Historial y se puede deshacer. |
| **Mediciones reales** | FPS medios, 1 % y 0,1 % bajos, tiempo de fotograma (PresentMon), latencia de controladores (DPC), ping, jitter y bufferbloat. Antes y después, sin cifras inventadas. |
| **Chequeo 360** | Estabilidad, salud de discos y batería, enlaces PCIe, temperatura, integridad de Windows y BIOS, con arreglos de un clic cuando se puede. |
| **Escudo ROSSIUM** | Detecta Discord modificado, mineros ocultos, activadores piratas, tareas sospechosas y puertos peligrosos abiertos. |
| **Centro de juegos y streaming** | Perfiles automáticos por juego, overlay en partida, Modo Turbo y configuración recomendada para OBS según tu subida real. |
| **Ficha de tu PC** | Todo el hardware en una página, lista para copiar al soporte, sin números de serie ni direcciones MAC. |

<p align="center">
  <img src="docs/images/optimizer-v1832-modos.webp" alt="Modos de rendimiento" width="44%">
  &nbsp;
  <img src="docs/images/optimizer-v1832-latencia.webp" alt="Medición de latencia" width="44%">
</p>

## Descargar e instalar

1. Entra en **[Releases](https://github.com/KendoXternal/rossium-optimizer/releases/latest)** y descarga `rossium-optimizer.exe`.
2. Ábrelo. Gratis funciona sin cuenta, Discord ni key y no caduca.
3. Las acciones que cambian el sistema piden permisos de administrador y explican por qué.

**Requisitos:** Windows 10 (1809 o posterior) u 11 de 64 bits.

### Gratis y Premium

- **Gratis** incluye análisis del PC, ajustes reversibles, overlay, Escudo ROSSIUM, Benchmark básico y una prueba de Autotune.
- **Premium** añade Autotune ilimitado, recomendaciones avanzadas, OBS en un clic, historial de benchmarks y personalización avanzada.
- Si ya tienes una key Premium, abre **Licencia y actualizaciones → Activar Premium** y pégala. Si ya la activaste en el equipo y sigue vigente, se recupera al abrir.

### Verificar la descarga

Cada release publica la huella SHA-256 del ejecutable. Compruébala en PowerShell:

```powershell
Get-FileHash .\rossium-optimizer.exe -Algorithm SHA256
```

El resultado debe coincidir con el archivo `rossium-optimizer.exe.sha256` de la misma release. Windows SmartScreen puede mostrar una advertencia porque el ejecutable no tiene firma Authenticode. Descárgalo de GitHub y comprueba el SHA-256 antes de abrirlo.

## Versiones y actualizaciones

Cada versión nueva aparece en [Releases](https://github.com/KendoXternal/rossium-optimizer/releases) con su ejecutable, su huella SHA-256 y la lista de cambios, que también está en el [CHANGELOG](CHANGELOG.md). Las versiones siguen [SemVer](https://semver.org/lang/es/). Pulsa **Watch → Custom → Releases** arriba en esta página para recibir un aviso de cada versión.

## Sobre este repositorio

Este es el repositorio público de **descargas, novedades y soporte**. El código fuente es privado.

## Tecnología

C# · .NET 9 con Native AOT · Avalonia UI 12 · BouncyCastle (Ed25519) · DPAPI · PresentMon (MIT) · ETW.

## Aviso

ROSSIUM Optimizer es una herramienta de configuración y diagnóstico. Los resultados dependen de cada equipo, juego, controlador y conexión: **no prometemos un aumento fijo de FPS**. Algunos ajustes requieren reiniciar Windows y todos indican su riesgo antes de aplicarse. Úsalo bajo tu responsabilidad.

## Soporte

- Errores y sugerencias: [abre un issue](https://github.com/KendoXternal/rossium-optimizer/issues/new/choose).
- Comunidad: [Discord de ROSSIUM](https://discord.gg/rossium) · [Instagram @rossium.xyz](https://www.instagram.com/rossium.xyz/).
- Vulnerabilidades: lee [SECURITY.md](SECURITY.md) y no las publiques en un issue.

## Licencia

Software propietario. © 2026 ROSSIUM. Todos los derechos reservados. Consulta [LICENSE](LICENSE). Los componentes de terceros conservan sus propias licencias (Inter, PresentMon, Avalonia, SkiaSharp).

<p align="center"><sub>Hecho en Colombia por <a href="https://rossium.xyz">ROSSIUM</a>.</sub></p>
