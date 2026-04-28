# 🚀 Inicio rápido — comandos de instalación

> 📅 **Esta guía es para que avances en la instalación ANTES del taller.** Llegar con Ollama, OpenCode y Greywall ya instalados (y el modelo `qwen3:4b` descargado) te permitirá enfocarte en aprender a usarlos durante la sesión, en lugar de pelear con descargas y dependencias.

Este documento consolida todos los comandos en un solo lugar. Identifica tu sistema operativo y ejecuta los comandos del bloque correspondiente.

Para el contexto completo del taller, consulta el [README.md](./README.md).

> ⏱️ **Aparta unos 30–45 minutos** para completar todos los pasos. La descarga del modelo y de los binarios depende de tu conexión a internet.

> 🪟 **En Windows todos los comandos se ejecutan dentro de Ubuntu (WSL2)**, no en PowerShell. Empieza por el paso **0️⃣** abajo.

> 📦 La descarga del modelo `qwen3:4b` (~2.6 GB) es lo más lento. Déjala corriendo en segundo plano mientras instalas las demás herramientas.

---

## 0️⃣ Instalar WSL2 (solo Windows)

Si usas macOS o Linux nativo, salta al paso 1️⃣.

**Requisitos:** Windows 10 versión 2004+ (Build 19041+) o Windows 11, con permisos de administrador.

1. **Abre PowerShell como Administrador**
   - Clic derecho sobre el menú Inicio → *"Terminal (Administrador)"* o *"Windows PowerShell (Administrador)"*.

2. **Ejecuta el comando único de instalación:**

   ```powershell
   wsl --install
   ```

   Esto habilita las características de Windows necesarias, establece WSL2 por defecto e instala Ubuntu.

3. **Reinicia el equipo** cuando lo solicite.

4. Tras el reinicio, **Ubuntu se abrirá automáticamente** (o búscalo en el menú Inicio). Crea un nombre de usuario y contraseña para Linux.

5. **Verifica desde PowerShell:**

   ```powershell
   wsl --list --verbose
   ```

   La columna `VERSION` debe mostrar `2`. Si muestra `1`:

   ```powershell
   wsl --set-default-version 2
   wsl --set-version Ubuntu 2
   ```

6. **A partir de aquí, abre Ubuntu** (desde el menú Inicio o ejecutando `wsl` en PowerShell) y continúa con el paso 1️⃣ dentro de esa terminal.

> 💡 ¿Problemas? Consulta la sección de troubleshooting en el [README → Instalación de WSL2](./README.md#-instalación-de-wsl2-en-windows) o la [doc oficial de Microsoft](https://learn.microsoft.com/en-us/windows/wsl/install).

---

## 1️⃣ Instalar Ollama

**🪟 Windows (WSL2/Ubuntu) y 🐧 Linux:**

```bash
curl -fsSL https://ollama.com/install.sh | sh

# En WSL2, si el servicio no arranca solo:
ollama serve &
```

**🍎 macOS:**

Descarga el instalador oficial desde **[ollama.com/download/mac](https://ollama.com/download/mac)** y arrástralo a *Aplicaciones*. Ábrelo una vez para que el servicio quede corriendo en segundo plano.

**Descargar el modelo del taller (todos los SO):**

```bash
ollama pull qwen3:4b   # ~2.6 GB

# Verificar
ollama --version
ollama list            # debe aparecer qwen3:4b
```

---

## 2️⃣ Instalar OpenCode

**🪟 Windows (WSL2/Ubuntu) y 🐧 Linux:**

```bash
# Opción A — script oficial (recomendado)
curl -fsSL https://opencode.ai/install | bash

# Opción B — npm (requiere Node.js 18+)
npm i -g opencode-ai@latest
```

**🍎 macOS:**

```bash
# Opción A — Homebrew
brew install anomalyco/tap/opencode

# Opción B — script oficial
curl -fsSL https://opencode.ai/install | bash
```

**Verificar (todos los SO):**

```bash
opencode --version
```

> ⚠️ **WSL2 + Linuxbrew:** evita instalar OpenCode con Homebrew dentro de WSL2; puede chocar con el sandbox de Greywall. Usa el script `curl` o `npm`.

---

## 3️⃣ Instalar Greywall (sandbox)

**🍎 macOS — Homebrew (recomendado en Mac):**

```bash
# Instala Greywall + Greyproxy juntos
brew tap greyhavenhq/tap
brew install greywall
```

**🪟 Windows (WSL2/Ubuntu) y 🐧 Linux — script oficial:**

```bash
# Dependencias del sistema (Greywall las exige al ejecutar 'greywall check')
sudo apt install -y bubblewrap socat xdg-dbus-proxy libsecret-tools

# Instalar Greywall (este script también funciona en macOS si prefieres no usar Homebrew)
curl -fsSL https://raw.githubusercontent.com/GreyhavenHQ/greywall/main/install.sh | sh

# Si el comando 'greywall' no se reconoce, agrega ~/.local/bin al PATH:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc

# Instalar Greyproxy (componente de red)
greywall setup
```

**Otras opciones (todos los SO):**

```bash
# Go install
go install github.com/GreyhavenHQ/greywall/cmd/greywall@latest

# Desde código fuente
git clone https://github.com/GreyhavenHQ/greywall
cd greywall && make setup && make build
```

**Verificar (todos los SO):**

```bash
greywall --version
greywall check        # valida dependencias y estado de Greyproxy
```

---

## 4️⃣ Verificación final (todos los SO)

```bash
ollama --version && opencode --version && greywall --version
ollama list   # debe aparecer qwen3:4b
```

✅ Si los tres comandos responden con su versión y `qwen3:4b` aparece en la lista de modelos, **estás listo para llegar al taller**. ¡Nos vemos ahí!

> 💡 Si algún paso falla, no te detengas: continúa con los demás. Revisa el módulo correspondiente en el [README.md](./README.md) para entender qué hace cada herramienta, y trae tus dudas al taller — resolveremos los problemas en vivo.
