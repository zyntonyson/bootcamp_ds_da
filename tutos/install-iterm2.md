# **Cómo instalar iTerm2 en Mac paso a paso**

**iTerm2** es una alternativa a la terminal nativa de macOS. Es especialmente útil para desarrollo, Python, Git, conexiones SSH y administración de servidores.

Entre sus ventajas están la división de pantalla en múltiples terminales, autocompletado, perfiles personalizados, búsqueda de comandos y una mayor capacidad de personalización.

Existen dos formas de instalarlo: mediante Homebrew o descargando directamente la aplicación. Te recomiendo utilizar **Homebrew**, ya que facilita las actualizaciones posteriores.

## **1. Verificar si tienes Homebrew**

Abre la aplicación Terminal de macOS y ejecuta:

```
brew --version
```

Si aparece una versión de Homebrew, puedes saltar al paso 3.

## **2. Instalar Homebrew (si no lo tienes)**

Ejecuta el siguiente comando:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Durante la instalación puede solicitarte la contraseña de tu Mac.

Si utilizas un Mac con procesador Apple Silicon (M1, M2, M3, M4, etc.), configura Homebrew en tu PATH:

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verifica nuevamente:

```
brew --version
```

## **3. Instalar iTerm2**

Ejecuta:

```
brew install --cask iterm2
```

Este es el comando oficial de instalación mediante Homebrew.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://formulae.brew.sh\&sz=32)

Homebrew Formulae



Una vez instalado, abre la aplicación con:

```
open -a iTerm
```

También puedes buscarla mediante Spotlight (`⌘ + Espacio`).

[iTerm2 - Mac OS Terminal Replacement](https://images.openai.com/static-rsc-4/OOQpgcPHuC8rLzOPGcVZxjqx7PkGu-nQffkNFptDv100COuOYBACXRJVQGJf-5hHwKsib5QXhYbJTjyikZpkKzXAmsqxmYmad6jTtmjeB6jGg2JCBRx3Hgm71mwIbUXqFaQEQprCU9xHHOxRh4ZdtNb7oe3XDVOkXSD1opyJtT0?purpose=inline)

[iterm2.com](https://iterm2.com/help/?utm_source=chatgpt.com)

## **4. Instalar Shell Integration**

Esta integración permite mejorar el historial de comandos, la navegación y las sugerencias de directorios.

Dentro de iTerm2, selecciona en el menú superior:

**iTerm2 → Install Shell Integration**

Sigue las instrucciones y reinicia la aplicación.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://iterm2.com\&sz=32)

macOS Terminal Replacement



## **5. Instalar Oh My Zsh (opcional)**

Te recomiendo complementar iTerm2 con Oh My Zsh, un framework para personalizar la terminal.

Primero, verifica que utilizas Zsh:

```
echo $SHELL
```

Debería mostrar `/bin/zsh`.

Instala Oh My Zsh:

```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## **6. Instalar una fuente para programadores**

Recomiendo Meslo Nerd Font, que incluye iconos especiales para la terminal.

```
brew install --cask font-meslo-lg-nerd-font
```

Después, entra en:

**iTerm2 → Settings → Profiles → Text → Font**

Selecciona `MesloLGS Nerd Font Mono` o la variante Meslo Nerd Font disponible y establece un tamaño de 13 o 14 puntos.

## **7. Instalar el tema Powerlevel10k**

Este tema permite mostrar información sobre tus repositorios Git, ambientes de Python, tiempo de ejecución, directorios y otros indicadores.

[Oh my zsh保姆级安装教程及必备插件 - 漫栈随笔](https://images.openai.com/static-rsc-4/2WyoudR-zHJhxLXi2uUp7YOyVRPmy0nUThw7ulsnZvqekFT_-3ga2PIbqIxTWmE5xTj3IFvVQPnWpWEOto_nIufEhVv9e40f_hby0LWjtseEmvcxeV7vqPtACEBz3ci19uj3eFX56cwjWwxtLiXdA_IBCSnzkaPi837xEObmj8w?purpose=inline)

[blog.dugozhou.site](https://blog.dugozhou.site/2024/03/22/ohmyzsh_setup/?utm_source=chatgpt.com)

Ejecuta:

```
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

Edita tu archivo de configuración:

```
nano ~/.zshrc
```

Busca la línea `ZSH_THEME` y sustitúyela por:

```
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Guarda con `Ctrl + O`, presiona Enter y sal con `Ctrl + X`.

Recarga la configuración:

```
source ~/.zshrc
```

Inicia el asistente de personalización:

```
p10k configure
```

## **8. Instalar plugins útiles**

**Zsh Autosuggestions**

Sugiere comandos conforme escribes, basándose en tu historial.

```
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

**Zsh Syntax Highlighting**

Colorea los comandos para facilitar la identificación de errores de sintaxis.

```
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

**Activar los plugins**

Edita nuevamente:

```
nano ~/.zshrc
```

Busca `plugins=(git)` y reemplázalo por:

```
plugins=(
    git
    python
    pip
    docker
    kubectl
    gcloud
    zsh-autosuggestions
    zsh-syntax-highlighting
)
```

Recarga la configuración:

```
source ~/.zshrc
```

Seleccioné estos plugins pensando en tu trabajo con Python, Git, BigQuery y proyectos de datos. No necesitas instalar Docker o Kubernetes si no los utilizas.

## **9. Atajos de teclado importantes**

| Atajo                  | Función                          |
| ---------------------- | -------------------------------- |
| `⌘ + T`                | Nueva pestaña                    |
| `⌘ + N`                | Nueva ventana                    |
| `⌘ + D`                | Dividir terminal verticalmente   |
| `⌘ + Shift + D`        | Dividir terminal horizontalmente |
| `⌘ + Option + Flechas` | Cambiar entre paneles            |
| `⌘ + W`                | Cerrar panel o pestaña           |
| `⌘ + F`                | Buscar texto                     |
| `⌘ + K`                | Limpiar terminal                 |
| `⌘ + ,`                | Abrir configuración              |
| `⌘ + Shift + Enter`    | Maximizar panel actual           |
| `→`                    | Aceptar sugerencia de comando    |

## **10. Distribución de terminal recomendada**

Para trabajar en proyectos de Data Engineering, puedes organizar tus terminales de la siguiente manera:

iTerm2 — Data Engineering

01 — Desarrollo

❯ python pipeline.py

Extracting data...

Transforming records...

✓ Pipeline completed

❯ ▏

Python / ETL

02 — Git

❯ git status

On branch develop

Working tree clean

03 — Monitoreo

❯ tail -f pipeline.log

[INFO] Job started

[INFO] Job completed

Ejemplo de distribución de tres paneles simultáneos.

Puedes guardar esta distribución mediante **Window → Save Window Arrangement**, para recuperarla posteriormente sin tener que crear los paneles nuevamente.

## **11. Mantener iTerm2 actualizado**

Cuando quieras actualizar la aplicación:

```
brew upgrade --cask iterm2
```

Para actualizar Oh My Zsh:

```
omz update
```

## **12. Instalación sin Homebrew**

Si prefieres instalarlo manualmente:

1. Entra en [iterm2.com/downloads.html](https://iterm2.com/downloads.html?utm_source=chatgpt.com).
2. Descarga la versión estable.
3. Descomprime el archivo.
4. Arrastra iTerm a la carpeta Aplicaciones.
5. Abre la aplicación.

## **Configuración final recomendada**

| Componente  | Herramienta         | Propósito                   |
| ----------- | ------------------- | --------------------------- |
| Terminal    | iTerm2              | Interfaz de trabajo         |
| Shell       | Zsh                 | Intérprete de comandos      |
| Framework   | Oh My Zsh           | Gestión de configuración    |
| Tema        | Powerlevel10k       | Información visual          |
| Fuente      | Meslo Nerd Font     | Tipografía e iconos         |
| Plugin      | Autosuggestions     | Sugerencias de comandos     |
| Plugin      | Syntax Highlighting | Resaltado de sintaxis       |
| Integración | Shell Integration   | Funcionalidades adicionales |

**Importante:** instalar iTerm2 no elimina la terminal original de macOS ni modifica tus llaves SSH, repositorios Git o instalaciones de Python. Seguirás teniendo acceso a ellos. Sin embargo, Oh My Zsh sí modifica tu configuración de Zsh, por lo que, si ya tienes configuraciones personalizadas, conviene respaldarlas antes del paso 5:

```
cp ~/.zshrc ~/.zshrc.backup
```

Los pasos del 1 al 3 son suficientes para instalar iTerm2. El resto son personalizaciones opcionales que recomiendo para un entorno profesional de desarrollo.



# **Configurar Nerd Fonts en macOS para VS Code y Antigravity**

Este procedimiento permite instalar y registrar correctamente la fuente **MesloLGS Nerd Font Mono** para visualizar los iconos de Powerlevel10k en las terminales integradas de VS Code y Google Antigravity.

También soluciona el error:

> The terminal only supports monospace fonts. Be sure to restart the IDE if this is a newly installed font.

## **1. Instalar Nerd Fonts mediante Homebrew**

Si todavía no tienes la fuente instalada, ejecuta:

```
brew install --cask font-meslo-lg-nerd-font
```

Esto instala tres familias de fuentes:

| Fuente                      | Características                      |
| --------------------------- | ------------------------------------ |
| MesloLGS Nerd Font          | Variante estándar                    |
| **MesloLGS Nerd Font Mono** | Monoespaciada, ideal para terminales |
| MesloLGS Nerd Font Propo    | Ancho proporcional                   |

Utilizaremos la variante **Mono**.

## **2. Verificar que los archivos estén instalados**

```
ls -lah ~/Library/Fonts | grep Meslo
```

Deberás encontrar, entre otros, los siguientes archivos:

```
MesloLGSNerdFontMono-Regular.ttf
MesloLGSNerdFontMono-Bold.ttf
MesloLGSNerdFontMono-Italic.ttf
MesloLGSNerdFontMono-BoldItalic.ttf
```

## **3. Verificar el nombre interno de la fuente**

Ejecuta:

```
mdls -name kMDItemFonts "$HOME/Library/Fonts/MesloLGSNerdFontMono-Regular.ttf"
```

Resultado esperado:

```
kMDItemFonts = (
    "MesloLGS Nerd Font Mono",
    "MesloLGS Nerd Font Mono Regular",
    "MesloLGSNFM-Regular",
    Regular
)
```

Esto permite conocer tanto el nombre de la familia como su nombre interno PostScript.

## **4. Comprobar que macOS reconoce la fuente**

Ejecuta:

```
swift -e 'import AppKit; print(NSFont(name: "MesloLGSNFM-Regular", size: 14) as Any)'
```

| Resultado       | Interpretación                            |
| --------------- | ----------------------------------------- |
| `Optional(...)` | La fuente es reconocida por macOS.        |
| `nil`           | La fuente no está disponible para AppKit. |

Si devuelve `nil`, continúa con el siguiente paso. Si la fuente ya está reconocida, puedes saltar al paso 6.

## **5. Registrar explícitamente las fuentes en macOS**

**Este fue el paso clave que solucionó nuestro problema.**

Aunque los archivos estaban instalados correctamente, macOS no estaba reconociendo las fuentes.

Utilizamos CoreText, la API nativa de macOS, para registrar las cuatro variantes de manera persistente.

Ejecuta el siguiente bloque completo desde la terminal:

```
swift -e '
import Foundation
import CoreText

let directory = FileManager.default.homeDirectoryForCurrentUser
    .appendingPathComponent("Library/Fonts")

let styles = ["Regular", "Bold", "Italic", "BoldItalic"]

for style in styles {
    let url = directory.appendingPathComponent(
        "MesloLGSNerdFontMono-\(style).ttf"
    )

    var error: Unmanaged<CFError>?

    if CTFontManagerRegisterFontsForURL(url as CFURL, .persistent, &error) {
        print("OK: \(style)")
    } else {
        print("ERROR \(style): \(String(describing: error?.takeRetainedValue()))")
    }
}
'
```

Resultado esperado:

OK: Regular

OK: Bold

OK: Italic

OK: BoldItalic

Verifica nuevamente que macOS reconoce la familia:

```
swift -e 'import AppKit; NSFontManager.shared.availableFontFamilies.filter { $0.contains("Meslo") }.forEach { print($0) }'
```

Deberá aparecer:

```
MesloLGS Nerd Font Mono
```

Si el registro devuelve un error indicando que la fuente ya está registrada, comprueba si aparece en la lista antes de realizar cualquier otro cambio.

## **6. Configurar VS Code y Antigravity**

En ambos editores, abre la paleta de comandos:

`⌘ + Shift + P`

Selecciona:

```
Preferences: Open User Settings (JSON)
```

Agrega las siguientes propiedades a tu archivo `settings.json`:

```
"terminal.integrated.fontFamily": "MesloLGS Nerd Font Mono",
"terminal.integrated.fontSize": 14
```

No es necesario modificar otras configuraciones del editor.

## **7. Reiniciar el editor**

Cierra completamente VS Code y Antigravity utilizando `⌘ + Q`.

Abre nuevamente el editor, elimina la sesión anterior de la terminal y crea una nueva.

## **8. Verificar que los iconos funcionan**

Ejecuta:

```
printf '\uf07c  \uf09b  \ue0b0  \ue0b2  \uf121  \ue73c\n'
```

Deberás visualizar los símbolos correctamente, en lugar de cuadrados.

[New ZSH theme on macOS: Powerlevel10k](https://images.openai.com/static-rsc-4/7wCsoUPZvbTcDCkmUjjwPlwtpM38UshGsFdhM3PD5geznC2ewnbgMFcON2M3jzIFbAtfSWfAgR8V8RwhCBBLu9TWjvn3vM9Kvu3JAUMY7k6GsFtQSChVvWgsAHQUJURhmWbvY2WKUI2h4dB8p_hgXkhpzaXvxiiEZf5zUWn_GGg?purpose=inline)

[dnsmichi.at](https://dnsmichi.at/2022/03/11/new-zsh-theme-on-macos-powerlevel10k/?utm_source=chatgpt.com)

## **Resumen del procedimiento**

**Checklist de instalación**

0 de 8

Instalar Meslo Nerd Font mediante Homebrew.

Verificar los archivos TTF en \~/Library/Fonts.

Identificar el nombre interno de la fuente.

Comprobar que macOS reconoce la fuente mediante AppKit.

Registrar las fuentes mediante CoreText si no son reconocidas.

Configurar terminal.integrated.fontFamily en el editor.

Reiniciar completamente el editor.

Verificar la visualización de los iconos.

Reiniciar checklist

## **Conclusión**

En nuestro caso, el problema no estaba en iTerm2, Powerlevel10k, VS Code ni Antigravity. Los archivos de las fuentes existían y CoreText podía leerlos, pero no estaban disponibles correctamente para AppKit.

El registro explícito mediante `CTFontManagerRegisterFontsForURL` permitió solucionar el problema. No fue necesario utilizar `sudo`, reinstalar las herramientas ni modificar el archivo `.zshrc`.

No determinamos por qué macOS no había registrado originalmente las fuentes, pero sí encontramos un procedimiento funcional para resolverlo.