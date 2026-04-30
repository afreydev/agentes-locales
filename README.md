# 🛠️ Taller: IA Local, Agentes de Código y Sandboxing Seguro

> **Duración:** ~2 horas · **Modalidad:** Virtual (Zoom) · **Nivel:** Principiante/Intermedio  
> **Público:** Estudiantes de últimos semestres de Ingeniería de Sistemas y docentes

---

## 📋 Tabla de contenidos

1. [Descripción general](#-descripción-general)
2. [Herramientas del taller](#-herramientas-del-taller)
3. [Agenda](#-agenda)
4. [Instalación de WSL2 en Windows](#-instalación-de-wsl2-en-windows)
5. [Configurar Visual Studio Code con WSL](#-configurar-visual-studio-code-con-wsl)
6. [Inicio rápido — comandos de instalación](./QUICKSTART.md)
7. [Módulo 1 — Ollama: modelos LLM locales](#-módulo-1--ollama-modelos-llm-locales)
8. [Módulo 2 — OpenCode: agente de codificación](#-módulo-2--opencode-agente-de-codificación)
9. [Módulo 3 — Greywall: sandboxing para agentes IA](#-módulo-3--greywall-sandboxing-para-agentes-ia)
10. [Módulo 4 — Todo junto: flujo completo](#-módulo-4--todo-junto-flujo-completo)
11. [Método PREP para trabajar con agentes de código](#-método-prep-para-trabajar-con-agentes-de-código)
12. [Requisitos previos](#-requisitos-previos)
13. [Recursos adicionales](#-recursos-adicionales)

---

## 📌 Descripción general

En este taller aprenderás a construir un entorno de desarrollo asistido por IA que corre **completamente en tu máquina**: sin costos de API, sin enviar tu código a la nube y con controles de seguridad sobre lo que el agente puede hacer.

```
Tu computador
├── Ollama          ← Sirve modelos LLM localmente (Llama 3, DeepSeek, etc.)
├── OpenCode        ← Agente de codificación que usa esos modelos
└── Greywall        ← Sandbox que controla qué puede tocar el agente
```

**¿Por qué importa esto?**

- Los agentes de IA pueden leer, modificar y crear archivos en tu sistema.
- Sin controles, un agente podría instalar dependencias inesperadas, exfiltrar código o modificar archivos fuera del proyecto.
- Greywall actúa como "correa de seguridad" sin reemplazar las protecciones propias del agente.

---

## 🧰 Herramientas del taller

| Herramienta | Qué hace | Sitio |
|-------------|----------|-------|
| **Ollama** | Descarga y sirve modelos LLM localmente vía API REST | [ollama.com](https://ollama.com) |
| **OpenCode** | Agente de codificación open source para la terminal (similar a Claude Code) | [opencode.ai](https://opencode.ai) |
| **Greywall** | Sandbox deny-by-default para comandos y agentes IA | [docs.greywall.io](https://docs.greywall.io) |

---

## 📅 Agenda

| Tiempo | Bloque | Descripción |
|--------|--------|-------------|
| `0:00 – 0:10` | 🎯 Bienvenida | Contexto, objetivos, verificación técnica |
| `0:10 – 0:40` | 🦙 Módulo 1 | Ollama: instalar, descargar modelos, usar la API |
| `0:40 – 1:10` | 🤖 Módulo 2 | OpenCode: instalar, configurar con Ollama, primer agente |
| `1:10 – 1:15` | ☕ Pausa | — |
| `1:15 – 1:45` | 🔒 Módulo 3 | Greywall: instalar, modo aprendizaje, sandboxear OpenCode |
| `1:45 – 2:00` | 🔗 Módulo 4 | Flujo completo + Método PREP + Q&A |

---

## 🪟 Instalación de WSL2 en Windows

Si tu equipo tiene Windows, **necesitas WSL2** (Windows Subsystem for Linux) para correr Ollama, OpenCode y Greywall. WSL2 te da un Ubuntu real corriendo dentro de Windows. Si usas macOS o Linux nativo, salta esta sección.

### Requisitos
- Windows 10 versión 2004 o superior (Build 19041+) **o** Windows 11
- Permisos de administrador en el equipo

### Pasos

1. **Abre PowerShell como Administrador**
   - Clic derecho sobre el menú Inicio → *"Terminal (Administrador)"* o *"Windows PowerShell (Administrador)"*.

2. **Ejecuta el comando único de instalación:**

   ```powershell
   wsl --install
   ```

   Esto habilita las características necesarias de Windows (Virtual Machine Platform, WSL), establece WSL2 como versión por defecto e instala Ubuntu automáticamente.

3. **Reinicia el equipo** cuando lo solicite.

4. Tras el reinicio, **Ubuntu se abrirá automáticamente** (o búscalo en el menú Inicio). La primera vez te pedirá:
   - Un nombre de usuario para Linux (puede ser distinto al de Windows)
   - Una contraseña

5. **Verifica desde PowerShell** que Ubuntu está en WSL2:

   ```powershell
   wsl --list --verbose
   ```

   La columna `VERSION` debe mostrar `2`. Si muestra `1`, actualiza con:

   ```powershell
   wsl --set-default-version 2
   wsl --set-version Ubuntu 2
   ```

6. **Verifica desde Ubuntu**:

   ```bash
   lsb_release -a
   ```

### Solución de problemas frecuentes

- **`wsl --install` solo muestra ayuda:** WSL ya estaba parcialmente instalado. Lista distros disponibles con `wsl --list --online` y luego instala una con `wsl --install -d Ubuntu`. Si la descarga falla, prueba `wsl --install --web-download -d Ubuntu`.
- **Quieres una distro distinta a Ubuntu por defecto:** usa `wsl --install -d <Distro>` (ej. `Ubuntu-22.04`, `Debian`).
- **Virtualización deshabilitada en BIOS:** si la instalación falla con un error de virtualización, entra al BIOS/UEFI y habilita Intel VT-x o AMD-V.

> 💡 De aquí en adelante, **todos los comandos del taller se ejecutan dentro de Ubuntu (WSL2)**, no en PowerShell.

📚 Documentación oficial: [learn.microsoft.com/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install)

---

## 🧩 Configurar Visual Studio Code con WSL

Recomendamos editar el código del taller con **VS Code conectado a WSL**: Windows aloja la interfaz, pero el editor, la terminal integrada, las extensiones y los procesos corren dentro de Ubuntu. Así trabajas sobre los mismos archivos y entornos que Ollama, OpenCode y Greywall sin problemas de rutas ni permisos.

### Pasos

1. **Instala Visual Studio Code en Windows** (no en WSL) desde [code.visualstudio.com/download](https://code.visualstudio.com/download).
   - Durante la instalación, marca *"Add to PATH"* (viene activo por defecto).

2. **Instala la extensión WSL en VS Code**
   - Abre VS Code → ícono de extensiones (`Ctrl+Shift+X`) → busca **`WSL`** (publicado por Microsoft, ID `ms-vscode-remote.remote-wsl`) → *Install*.

3. **Conecta VS Code a tu Ubuntu** (elige una opción):

   **Opción A — desde la terminal de WSL (recomendada):**

   ```bash
   # Dentro de Ubuntu/WSL2, ubícate en el proyecto
   cd ~/mi-proyecto
   code .
   ```

   La primera vez VS Code descargará el *VS Code Server* dentro de Ubuntu automáticamente.

   **Opción B — desde la interfaz de VS Code:**
   - Abre VS Code en Windows → `F1` (o `Ctrl+Shift+P`) → escribe **`WSL: Connect to WSL`** → selecciona tu distribución (ej. *Ubuntu*).

4. **Verifica que estás conectado a WSL**
   - En la esquina inferior izquierda debe aparecer una etiqueta verde como **`WSL: Ubuntu`**.
   - La terminal integrada (``Ctrl+` ``) debe abrir un shell de Ubuntu, no PowerShell.

5. **(Opcional) Extensiones útiles para el taller**

   Instálalas *dentro de la sesión WSL* — VS Code las marcará como "Install in WSL: Ubuntu":
   - **Python** (`ms-python.python`)
   - **GitLens** (`eamodio.gitlens`)
   - **Markdown All in One** (`yzhang.markdown-all-in-one`)

### Buenas prácticas

- **Guarda tus proyectos dentro del filesystem de Linux** (`~/proyectos/...`), no en `/mnt/c/...`. El acceso desde WSL2 al sistema de archivos de Windows es mucho más lento.
- **Para abrir OpenCode dentro de VS Code**, simplemente usa la terminal integrada (que ya está dentro de WSL) y ejecuta `opencode` o `greywall --profile code -- opencode` ahí mismo.
- Si la terminal integrada abre PowerShell en lugar de bash, haz clic en la flecha al lado del `+` y elige el perfil **WSL** o **Ubuntu**.

📚 Documentación oficial: [code.visualstudio.com/docs/remote/wsl](https://code.visualstudio.com/docs/remote/wsl)

---

## 🚀 Inicio rápido — comandos de instalación

> 📅 **Antes del taller**, completa la guía consolidada en **[QUICKSTART.md](./QUICKSTART.md)** para llegar con todo instalado.

Incluye comandos paso a paso para 🪟 Windows (WSL2), 🍎 macOS y 🐧 Linux para Ollama (con `ollama pull qwen3:4b`), OpenCode y Greywall, más una verificación final. Aparta unos 30–45 minutos.

> 💡 La descarga de `qwen3:4b` (~2.6 GB) es la operación más lenta. Déjala corriendo mientras instalas las demás herramientas.

---

## 🦙 Módulo 1 — Ollama: modelos LLM locales

**Duración:** 30 minutos

### ¿Qué es Ollama?

Ollama es el "Docker para modelos de IA": descarga modelos open source, los empaqueta con su configuración y los expone como un servidor REST local en el puerto `11434`. Tu código o cualquier herramienta puede llamarlo igual que llamaría a la API de OpenAI, sin salir de tu red.

**Ventajas para el contexto universitario:**
- Sin costo por token
- Los datos (código, documentos) nunca salen del equipo
- Funciona offline una vez descargado el modelo

### Requisitos de hardware

| RAM disponible | Modelos recomendados |
|---------------|---------------------|
| 8 GB | `llama3.2:3b`, `gemma3:4b`, `qwen2.5-coder:3b` |
| 16 GB | `llama3.2:8b`, `deepseek-coder:7b`, `mistral:7b` |
| 32 GB+ | `llama3.1:13b`, `deepseek-coder:33b` |

> 💡 Para este taller usaremos modelos de 3–7B que funcionan bien sin GPU dedicada.

---

### 1.1 Instalación

#### Windows (WSL2) y Linux (Ubuntu/Debian)

```bash
# Dentro de tu terminal de Ubuntu (WSL2 o Linux nativo)
curl -fsSL https://ollama.com/install.sh | sh

# Verificar instalación
ollama --version
```

> ⚠️ **Importante en WSL2:** Ollama corre como servicio en segundo plano. Si el comando anterior no arranca el servicio automáticamente, ejecuta `ollama serve &` en una terminal separada.

#### macOS

Descarga el instalador oficial desde **[ollama.com/download/mac](https://ollama.com/download/mac)** y arrástralo a la carpeta *Aplicaciones*. Esa es la vía recomendada por el equipo de Ollama y la que mejor se integra con el sistema.

```bash
# Verificar (después de abrir Ollama.app la primera vez)
ollama --version
```

---

### 1.2 Descargar y correr tu primer modelo

```bash
# Descargar un modelo compacto para codificación (~2 GB)
ollama pull qwen3:4b

# Interactuar con él directamente en la terminal
ollama run qwen3:4b

# Salir del chat interactivo
/bye
```

**Comandos útiles de Ollama:**

```bash
ollama list                          # Ver modelos descargados
ollama show qwen3:4b                 # Info del modelo (parámetros, tamaño)
ollama rm qwen3:4b                   # Eliminar un modelo
ollama ps                            # Ver modelos cargados en memoria
```

---

### 1.3 Explorar la API REST

Ollama expone una API compatible con OpenAI. Puedes probarlo con curl:

```bash
# Chat simple
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3:4b",
  "messages": [{"role": "user", "content": "Escribe un hola mundo en Python"}],
  "stream": false
}'

# Listar modelos disponibles vía API
curl http://localhost:11434/api/tags
```

> 💡 El endpoint base es `http://localhost:11434/v1` para compatibilidad con el formato de OpenAI, lo que permite conectar casi cualquier herramienta que soporte OpenAI.

---

### 1.4 Ampliar el contexto de Ollama (Linux / WSL2)

Por defecto Ollama usa una ventana de contexto pequeña (~2 048 tokens). Para proyectos de código reales conviene ampliarla y además exponer el servidor en todas las interfaces de red (útil si quieres acceder a Ollama desde otra herramienta o desde el host de WSL2).

Edita el servicio de systemd con:

```bash
sudo systemctl edit ollama
```

Agrega lo siguiente entre los comentarios que indica el editor (el archivo que se edita es `/etc/systemd/system/ollama.service.d/override.conf`):

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_CONTEXT_LENGTH=64000"
```

Guarda y aplica los cambios:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

> ⚠️ **En WSL2** los servicios de systemd pueden no estar activos. Verifica con `systemctl is-active ollama`. Si no está corriendo como servicio, puedes exportar las variables antes de lanzar `ollama serve`:
>
> ```bash
> export OLLAMA_HOST=0.0.0.0:11434
> export OLLAMA_CONTEXT_LENGTH=64000
> ollama serve &
> ```

---

### 1.6 Mini-ejercicio (5 min)

1. Descarga el modelo `llama3.2:3b` con `ollama pull llama3.2:3b`
2. Corre el modelo con `ollama run llama3.2:3b`
3. Pregúntale: *"¿Cuál es la diferencia entre un proceso y un hilo en sistemas operativos?"*
4. Sal con `/bye`

---

## 🤖 Módulo 2 — OpenCode: agente de codificación

**Duración:** 30 minutos

### ¿Qué es OpenCode?

OpenCode es un agente de codificación open source disponible como interfaz de terminal, aplicación de escritorio o extensión de IDE. Funciona de manera similar a Claude Code, pero no está acoplado a ningún proveedor específico: aunque recomiendan sus modelos propios, puede usarse con Claude, OpenAI, Google o incluso modelos locales.

Para este taller lo conectaremos directamente con Ollama.

---

### 2.1 Instalación

#### Windows (WSL2) / Linux / macOS

```bash
# Método recomendado (script oficial)
curl -fsSL https://opencode.ai/install | bash

# O con npm
npm i -g opencode-ai@latest

# O con Homebrew (macOS/Linux)
brew install anomalyco/tap/opencode

# Verificar
opencode --version
```

> ⚠️ **En WSL2:** Si OpenCode está instalado vía Homebrew de Linuxbrew, puede haber conflictos con el sandbox de Greywall en el Módulo 3. Se recomienda instalar vía `npm` con un prefijo en el home (`npm config set prefix ~/.npm-global`) o vía el script `curl`.

---

### 2.2 Configurar Ollama como proveedor local

OpenCode puede cargar y usar modelos de un proveedor auto-hospedado compatible con OpenAI. Se configura directamente en el archivo `opencode.json` sin necesidad de variables de entorno.

Ubicación del archivo de configuración:

```bash
# Linux / WSL / macOS
~/.config/opencode/opencode.json

# Windows
%APPDATA%\opencode\opencode.json
```

Contenido del archivo:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3:4b": {
          "name": "Qwen3 4b",
          "tools": true
        }
      }
    },
    "sglang": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "SGLang",
      "options": {
        "baseURL": "http://192.168.1.55:3001/v1"
      },
      "models": {
        "QuantTrio/Qwen3.5-9B-AWQ": {
          "name": "Qwen3.5 9B AWQ",
          "tools": true
        }
      }
    }
  }
}
```

> 💡 `"tools": true` habilita el uso de herramientas (tool use) en el modelo, lo que permite a OpenCode leer archivos, ejecutar comandos y hacer cambios en el código. Asegúrate de incluirlo para aprovechar todas las capacidades del agente.

Con esta configuración, solo necesitas correr:

```bash
opencode
```

> 💡 El archivo de config se aplica globalmente. Para un proyecto específico, puedes colocar un `opencode.json` en la raíz del proyecto con la misma estructura.

---

### 2.3 Primeros pasos en OpenCode

Si eres nuevo usando un agente de codificación IA, aquí algunos ejemplos para empezar: puedes pedirle a OpenCode que explique el codebase, usar la tecla `@` para buscar archivos en el proyecto, o pedirle que agregue nuevas funcionalidades.

**Flujo básico de uso:**

```bash
# Navegar al proyecto donde quieres trabajar
cd ~/mi-proyecto

# Iniciar OpenCode (Ollama ya configurado en opencode.json)
opencode
```

**Atajos de teclado importantes:**

| Tecla | Acción |
|-------|--------|
| `Tab` | Alternar entre modo Plan y modo Build |
| `@` | Buscar y referenciar archivos del proyecto |
| `/undo` | Revertir los últimos cambios |
| `Ctrl+C` | Salir |

**Modo Plan vs Modo Build:**

OpenCode tiene un modo Plan que desactiva su capacidad de hacer cambios y en su lugar sugiere cómo implementará la funcionalidad. Una vez que te sientas cómodo con el plan, puedes volver al modo Build presionando `Tab` de nuevo.

> 💡 **Buena práctica:** Siempre empezar en modo Plan para tareas que no conoces bien, antes de dejar que el agente haga cambios.

---

### 2.4 Mini-ejercicio (10 min)

1. Crea una carpeta de práctica: `mkdir ~/taller-opencode && cd ~/taller-opencode`
2. Crea un archivo vacío: `touch calculadora.py`
3. Inicia OpenCode: `opencode`
4. En modo Plan, escribe: *"Crea una calculadora en Python con las operaciones básicas y manejo de errores"*
5. Revisa el plan propuesto, luego cambia a modo Build con `Tab` y acepta los cambios
6. Usa `/undo` para ver cómo se revierten los cambios

---

## 🔒 Módulo 3 — Greywall: sandboxing para agentes IA

**Duración:** 30 minutos

### ¿Qué es Greywall?

Greywall es una herramienta de sandbox con política deny-by-default para comandos. Restringe escrituras al sistema de archivos, bloquea la red por defecto y enruta el tráfico a través de un proxy SOCKS5. Soporta Linux y macOS.

En términos simples: **envuelve cualquier comando (incluido un agente IA) en una "jaula" que solo permite lo que tú autorices explícitamente.**

La filosofía recomendada es tratar al agente como "automatización semi-confiable": restringir escrituras al workspace, configurar el proxy externo para permitir solo los destinos de red que necesitas, y usar el modo `-m` (monitor) para auditar intentos bloqueados y ajustar la política.

---

### 3.1 Instalación

#### macOS — Homebrew (recomendado en Mac)

```bash
brew tap greyhavenhq/tap
brew install greywall
# Instala Greywall y Greyproxy juntos
```

#### Linux / WSL2 / macOS — script oficial

Primero, en **Linux / WSL2**, instala las dependencias del sistema. Greywall suele pedir todas estas al ejecutar `greywall check`:

```bash
sudo apt install bubblewrap socat xdg-dbus-proxy libsecret-tools
```

> 💡 `bubblewrap` aísla el filesystem, `socat` enruta la red al proxy, `xdg-dbus-proxy` filtra el bus de D-Bus, y `libsecret-tools` permite a Greywall manejar secretos del keyring.

Luego instala Greywall con el script oficial (funciona tanto en Linux como en macOS):

```bash
curl -fsSL https://raw.githubusercontent.com/GreyhavenHQ/greywall/main/install.sh | sh
```

Instala el binario en `~/.local/bin/greywall`. Si el comando `greywall` no se reconoce luego, agrega ese directorio al PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

#### Go install

```bash
go install github.com/GreyhavenHQ/greywall/cmd/greywall@latest
```

#### Desde código fuente

```bash
git clone https://github.com/GreyhavenHQ/greywall
cd greywall
make setup && make build
```

---

### 3.2 Verificar instalación y explorar características

```bash
# Ver versión instalada
greywall --version

# Ver dependencias, características de seguridad disponibles y estado de Greyproxy
greywall check
```

---

### 3.3 Instalar Greyproxy (componente de red)

Greyproxy provee SOCKS5 proxying y un dashboard live de allow/deny para comandos en sandbox. Sin él, todo acceso de red es bloqueado. Puedes usar cualquier proxy SOCKS5 con Greywall, pero Greyproxy es el compañero recomendado.

```bash
# Instala Greyproxy y arranca el servicio (solo necesario si NO usaste Homebrew)
greywall setup
# → Descarga el binario a ~/.local/bin/greyproxy y crea un servicio systemd de usuario
```

> 💡 **macOS con Homebrew:** Greyproxy ya fue instalado como dependencia automática. Solo ejecuta `greywall check` para verificar que está activo.

Una vez instalado, Greyproxy expone:
- **Proxy SOCKS5** en `localhost:43052`
- **DNS** en `localhost:43053`
- **Dashboard web** en `http://localhost:43080` (para aprobar/denegar dominios en tiempo real)

---

### 3.4 Modo de aprendizaje — descubrir qué necesita tu comando

El modo `--learning` traza qué rutas del sistema de archivos necesita tu comando y auto-genera un perfil de configuración.

```bash
# Correr OpenCode en modo aprendizaje para ver qué rutas necesita
greywall --learning -- opencode

# Trabaja normalmente unos minutos, luego Ctrl+C
# Greywall mostrará las rutas que OpenCode intentó acceder
```

Este modo es ideal para principiantes: primero aprendes qué necesita la herramienta, luego creas una política ajustada.

---

### 3.5 Usar una plantilla pre-configurada para agentes

Greywall provee plantillas para agentes de codificación populares. La plantilla `code` enruta todo el tráfico de red a través de un proxy SOCKS5 externo y protege secretos y comandos peligrosos. OpenCode es compatible con esta plantilla.

```bash
# Sandboxear OpenCode con el perfil 'code' (recomendado)
# Ollama ya está configurado en opencode.json, no se necesita variable de entorno
greywall --profile code -- opencode
```

**Tabla de compatibilidad:**

| Agente | Perfil | Notas |
|--------|--------|-------|
| OpenCode | `code` | Funciona directo |
| Claude Code | `code` | Funciona directo |
| Codex CLI | `code` | Funciona directo |
| Gemini CLI | `code` | Instalar fuera de Linuxbrew en WSL |
| Cursor Agent | `code-relaxed` | Node.js/undici no respeta HTTP_PROXY |

---

### 3.6 Modo monitor — auditar sin bloquear

```bash
# Ver qué intenta acceder tu comando sin bloquearlo
greywall -m -- opencode

# Ideal para:
# - Entender el comportamiento de un paquete antes de ejecutarlo
# - Depurar por qué algo no funciona dentro del sandbox
# - Ajustar políticas gradualmente
```

---

### 3.7 Configuración manual (avanzado)

Si quieres controlar exactamente qué puede hacer el agente, crea tu propio archivo de configuración:

```json
{
  "filesystem": {
    "allowWrite": [
      ".",
      "/tmp"
    ]
  },
  "network": {
    "proxyUrl": "socks5://localhost:43052"
  }
}
```

```bash
# Usar tu configuración personalizada
greywall --settings ./greywall.json -- opencode

# Combinar perfil con toolchain (ej. perfil de código + entorno Python)
greywall --profile code,python -- opencode
```

Greywall incluye protección adicional de "archivos peligrosos" — escrituras bloqueadas independientemente de la config — para reducir vectores de persistencia y manipulación del entorno como `.git/hooks/*`, archivos de inicio de shell (`.zshrc`, `.bashrc`, etc.) y algunos directorios de configuración de editores.

---

### 3.8 Mini-ejercicio (10 min)

1. Instala Greyproxy (solo la primera vez):
   - **macOS con Homebrew:** ya instalado — solo verifica con `greywall check`
   - **Linux / WSL2 / curl install:** ejecuta `greywall setup`
2. Abre el dashboard en el navegador: `http://localhost:43080`
3. Corre `curl` en modo monitor para ver qué conexiones intenta:
   ```bash
   greywall -m -- curl www.udea.edu.co
   ```
4. Observa en la terminal qué conexiones de red registró Greywall
6. Ahora corre con el sandbox real y el perfil `code`:
   ```bash
   greywall --profile code -- opencode
   ```

---

## 🔗 Módulo 4 — Todo junto: flujo completo

**Duración:** 15 minutos

### El stack completo funcionando

```bash
# Terminal 1: Asegurarse de que Ollama está corriendo
ollama serve

# Terminal 2: Lanzar OpenCode dentro del sandbox de Greywall
# (Ollama ya configurado en ~/.config/opencode/opencode.json)
cd ~/mi-proyecto
greywall --profile code -- opencode
```

### Flujo recomendado para una sesión de trabajo

```
1. cd al directorio del proyecto
2. Lanzar: greywall --profile code -- opencode
3. En OpenCode: Tab → modo Plan
4. Describir la tarea con contexto claro (ver Método PREP abajo)
5. Revisar el plan propuesto
6. Tab → modo Build para ejecutar
7. Revisar los cambios generados
8. Si algo salió mal: /undo
```

### Verificar que el sandbox está funcionando

```bash
# Dentro de la sesión de OpenCode en Greywall, pide al agente:
# "intenta hacer curl a https://google.com y dime el resultado"
# → Debería fallar o redirigirse por el proxy, no salir libremente a internet
```

---

## 🧠 Método PREP para trabajar con agentes de código

Los agentes de codificación como OpenCode son muy poderosos, pero la calidad del resultado depende directamente de cómo planteas las tareas. El método **PREP** es una guía simple para principiantes:

---

### P — Propósito claro

Describe **qué quieres lograr**, no cómo crees que se implementa. El agente elige la implementación.

| ❌ Vago | ✅ Claro |
|--------|---------|
| "Mejora mi código" | "Agrega validación de entrada al formulario de registro para que el email tenga formato válido y la contraseña tenga al menos 8 caracteres" |
| "Arregla el bug" | "La función `calcular_promedio()` falla con `ZeroDivisionError` cuando la lista está vacía. Corrígela para que retorne 0 en ese caso" |

---

### R — Restricciones explícitas

Dile al agente **qué no debe tocar** o qué limitaciones tiene.

```
Ejemplos:
- "No modifiques los tests existentes"
- "Usa solo la librería estándar de Python, sin instalar dependencias nuevas"
- "Mantén la interfaz pública de la clase sin cambios"
- "Solo modifica el archivo calculadora.py"
```

---

### E — Ejemplos cuando puedas

Un ejemplo concreto vale más que una descripción abstracta.

```
❌ "Maneja los errores correctamente"

✅ "Si el usuario ingresa una letra donde se espera un número,
   el programa debe mostrar: 'Error: ingresa solo números' 
   y pedir el dato de nuevo, sin terminar el programa"
```

---

### P — Plan primero, Build después

Siempre empieza en modo Plan (`Tab` en OpenCode):

1. **Leer el plan completo** antes de ejecutar
2. Verificar que el agente entendió correctamente el alcance
3. Si el plan toca archivos que no debería → cancelar y reformular
4. Solo pasar a Build cuando el plan se ve razonable

> 💡 Esta última "P" es la más importante para principiantes: nunca ejecutes a ciegas. Un agente de IA puede hacer muchos cambios en paralelo. Revisar el plan toma 30 segundos; revertir cambios no deseados puede tomar mucho más.

---

### Ejemplo completo usando PREP

```
Contexto dado al agente:

"Tengo un script Python llamado scraper.py que descarga datos de una API pública
y los guarda en un CSV. El problema es que cuando la API devuelve un error 429
(too many requests), el script termina abruptamente.

Necesito que el script:
1. Reintente automáticamente hasta 3 veces con espera exponencial (1s, 2s, 4s)
2. Si después de 3 intentos sigue fallando, guarde los datos parciales que ya
   descargó y muestre un mensaje indicando cuántos registros se guardaron

Restricciones:
- Solo modifica scraper.py
- No uses librerías externas (solo las que ya están importadas)
- No cambies la estructura del CSV de salida

Antes de hacer cambios, muéstrame el plan"
```

---

## ✅ Requisitos previos

Antes del taller, asegúrate de tener lo siguiente instalado y funcionando:

### Windows (vía WSL2)

```powershell
# En PowerShell como Administrador
wsl --install

# Reiniciar el equipo si es la primera vez
# Luego abrir Ubuntu desde el menú inicio y completar la configuración inicial
```

```bash
# Dentro de WSL2, actualizar e instalar dependencias base
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential

# Verificar versión de Node.js (para OpenCode)
node --version  # Debe ser v18 o superior

# Si no tienes Node.js:
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### macOS

```bash
# Instalar Homebrew si no lo tienes
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Dependencias base (Go ya no es necesario para macOS con Homebrew)
brew install git node
```

### Linux (Ubuntu/Debian nativo)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential bubblewrap socat xdg-dbus-proxy libsecret-tools
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

---

### Lista de verificación pre-taller

Ejecuta esto antes de conectarte al Zoom:

```bash
# ¿Tienes curl?
curl --version

# ¿Tienes Node.js 18+?
node --version

# ¿Tienes al menos 10 GB libres en disco?
df -h ~

# ¿Tienes al menos 8 GB de RAM?
free -h     # Linux/WSL
# En macOS: Menú Apple → Acerca de esta Mac → Memoria
```

---

## 📚 Recursos adicionales

### Ollama
- [Documentación oficial](https://ollama.com/docs)
- [Librería de modelos disponibles](https://ollama.com/library)
- [Repositorio GitHub](https://github.com/ollama/ollama)

### OpenCode
- [Documentación oficial](https://opencode.ai/docs)
- [Primeros pasos](https://opencode.ai/docs/)
- [Repositorio GitHub](https://github.com/sst/opencode)
- [Referencia de la CLI](https://opencode.ai/docs/cli/)
- [Configuración de agentes](https://opencode.ai/docs/agents/)

### Greywall
- [Documentación oficial](https://docs.greywall.io)
- [Quickstart](https://docs.greywall.io/greywall/quickstart)
- [Integración con agentes IA](https://docs.greywall.io/greywall/agents)
- [Importar config desde Claude Code](https://docs.greywall.io/greywall/import-claude)
- [Repositorio GitHub](https://github.com/GreyhavenHQ/greywall)

### Modelos recomendados para codificación (Ollama)

| Modelo | Tamaño | Ideal para |
|--------|--------|-----------|
| `qwen2.5-coder:3b` | ~2 GB | Equipos con 8 GB RAM, tareas simples |
| `qwen2.5-coder:7b` | ~4.5 GB | Balance calidad/velocidad |
| `deepseek-coder:7b` | ~4.1 GB | Codificación general |
| `codellama:7b` | ~3.8 GB | Contexto extenso, refactoring |
| `llama3.2:3b` | ~2 GB | Conversación + código básico |

---

## 🗒️ Notas para el facilitador

### Antes del taller (día anterior)
- Descarga los modelos que vas a demostrar: `ollama pull qwen3:4b && ollama pull llama3.2:3b`
- Prueba el flujo completo: Ollama → OpenCode → Greywall
- Ten a mano el link del repositorio para compartir en el chat de Zoom
- Prepara un proyecto de práctica pequeño (un script Python de ~50 líneas funciona bien)

### Durante el taller
- En Zoom, comparte terminal + navegador (para el dashboard de Greyproxy)
- Los módulos 1 y 2 se pueden hacer en paralelo con los asistentes
- El módulo 3 (Greywall) es más técnico — muéstralo tú primero, luego ellos lo instalan
- Si alguien tiene problemas de instalación, sugiérele seguir mirando y hacerlo después con la guía

### Puntos donde suelen surgir dudas
- **WSL2 y Ollama:** El servicio de Ollama puede no arrancar automáticamente en WSL2. Solución: `ollama serve &` en terminal separada.
- **OpenCode + Linuxbrew en WSL2:** Si instalaron OpenCode vía Homebrew de Linux, Greywall puede bloquear el binario de Node de Linuxbrew. Solución: instalar OpenCode vía `npm` con prefijo en home o vía el script `curl`.
- **Greywall en WSL2 — PATH:** Si usaron el script `curl` para instalar Greywall, asegurarse de que `~/.local/bin` esté en el `$PATH` del usuario.
- **Greywall en Windows nativo:** Greywall usa `bubblewrap` para el sandbox en Linux; en Windows solo funciona dentro de WSL2.
- **Modelos lentos sin GPU:** Es normal que los modelos de 7B tarden 5–15 segundos por respuesta en CPU. Para el taller, los modelos de 3B son más ágiles.

---

*Taller preparado para la comunidad de Ingeniería de Sistemas — 2026*
