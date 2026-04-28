# 🚀 Inicio rápido — comandos de instalación

> 📅 **Esta guía es para que avances en la instalación ANTES del taller.** Llegar con Ollama, OpenCode y Greywall ya instalados (y el modelo `qwen3:4b` descargado) te permitirá enfocarte en aprender a usarlos durante la sesión, en lugar de pelear con descargas y dependencias.

Este documento consolida todos los comandos en un solo lugar. Identifica tu sistema operativo y ejecuta los comandos del bloque correspondiente.

Para el contexto completo del taller, consulta el [README.md](./README.md).

> ⏱️ **Aparta unos 30–45 minutos** para completar todos los pasos. La descarga del modelo y de los binarios depende de tu conexión a internet.

> 🪟 **En Windows todos los comandos se ejecutan dentro de Ubuntu (WSL2)**, no en PowerShell. Si aún no tienes WSL2, revisa la sección [Instalación de WSL2 en Windows](./README.md#-instalación-de-wsl2-en-windows) del README **antes** de seguir esta guía.

> 📦 La descarga del modelo `qwen3:4b` (~2.6 GB) es lo más lento. Déjala corriendo en segundo plano mientras instalas las demás herramientas.

---

## 1️⃣ Instalar Ollama

**🪟 Windows (WSL2/Ubuntu) y 🐧 Linux:**

```bash
curl -fsSL https://ollama.com/install.sh | sh

# En WSL2, si el servicio no arranca solo:
ollama serve &
```

**🍎 macOS:**

```bash
# Opción A — Homebrew (recomendado)
brew install ollama
brew services start ollama

# Opción B — instalador gráfico desde https://ollama.com/download
```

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
