# PETIZOVERB

Reverb estéreo algorítmica (JUCE 9.0.6, C++17): VST3 64-bit y Standalone. Funciona sin conexión.

## Estado de verificación
- Motor DSP (`Source/DSP`): compilado con g++ en Linux y probado con `Tests/dsp_test.cpp`: todo OK.
- Procesador, presets e interfaz (código JUCE): **todavía no compilados**. No había JUCE, CMake ni MSVC.

## Compilar en Windows 11 x64
1. Instala Visual Studio 2026 con la carga "Desarrollo para el escritorio con C++" (incluye Windows SDK).
2. Instala CMake 4.2 o posterior (primera versión con el generador de VS 2026).
3. Descarga JUCE 9.0.6 desde GitHub (juce-framework/JUCE, etiqueta 9.0.6) y descomprímelo en `C:\JUCE`.
4. En "x64 Native Tools Command Prompt", dentro de la carpeta del proyecto:

```bat
cmake -S . -B build -G "Visual Studio 18 2026" -A x64 -DJUCE_PATH=C:/JUCE
cmake --build build --config Release --parallel
build\Release\PetizoDspTest.exe
```

Resultados:
- `build\PetizoVerb_artefacts\Release\VST3\PETIZOVERB.vst3`
- `build\PetizoVerb_artefacts\Release\Standalone\PETIZOVERB.exe`

5. Instalar (consola como administrador):

```bat
xcopy /E /I /Y "build\PetizoVerb_artefacts\Release\VST3\PETIZOVERB.vst3" "%CommonProgramFiles%\VST3\PETIZOVERB.vst3"
```

FL Studio: Options > Manage plugins > Find installed plugins.

Si hay errores de compilación, copia las primeras líneas con `error C` y se corrigen.

## Uso
- Perillas: arrastrar; doble clic restaura el valor por defecto.
- Gráfico: arriba, horizontal = Decay y vertical = Damping (abajo aumenta). Abajo, mitad izquierda = Low Cut, derecha = High Cut.
- A/B: clic cambia de banco; clic derecho copia o intercambia.
- CREATE PRESET pide nombre; CUSTOM PRESET + crea "CUSTOM 01", etc.
- SAVE sobrescribe un preset de usuario; sobre uno de fábrica pide un nombre nuevo.
- DELETE pide un segundo clic; los 10 de fábrica están protegidos.
- Los presets guardan los 10 parámetros de sonido (no Input, Output ni Bypass).
- Archivos: `%APPDATA%\PetizoOrejudo\PetizoVerb\` (`Presets\*.xml` y `settings.xml`).

## Checklist en Cubase
- [ ] El plugin aparece en Reverb y carga sin errores, en pista mono y estéreo.
- [ ] Audio: medidores IN/OUT se mueven; con Mix 0 % suena la señal seca.
- [ ] Girar Size, Pre-Delay y Decay rápido: sin clicks (Size y Pre-Delay deslizan el tono, es normal).
- [ ] Bypass durante la reproducción: transición suave.
- [ ] Automatización: activar W, mover Decay y Mix, activar R y reproducir; las perillas siguen la curva.
- [ ] A/B: ajustar A, pasar a B, cambiar, volver a A; probar copiar e intercambiar.
- [ ] Resize: arrastrar la esquina y probar 100/125/150/200 %; cerrar y reabrir conserva la escala.
- [ ] Preset custom: crearlo, guardar el proyecto, cerrar Cubase y reabrir: nombre, valores y A/B intactos.
- [ ] Borrar el XML del preset y reabrir el proyecto: el sonido se mantiene.
- [ ] Escribir un nombre de preset: las letras no activan atajos de Cubase.
- [ ] Export offline y en tiempo real a 44.1, 48 y 96 kHz.

## Notas
- 100 % de escala = 1008 x 567. A 200 % (2016 x 1134) necesitas una pantalla mayor que 1080p.
- JUCE tiene licencia dual (AGPLv3 o comercial): revísala antes de distribuir el plugin.
