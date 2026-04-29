⚙️ OpenClaw — Configuración e Instalación

Documentación completa del proceso de configuración de OpenClaw como asistente virtual personal conectado a Telegram, utilizando modelos de lenguaje gratuitos a través de OpenRouter.


📋 Contenido

Descripción
Requisitos Previos
Instalación Rápida
Estructura del Proyecto
Documentación
Estado de Cuentas


Descripción
OpenClaw es un gateway de asistente virtual personal que permite interactuar con modelos de lenguaje a través de Telegram. Este repositorio contiene la documentación completa del proceso de instalación, configuración y mantenimiento del sistema.
Características principales

🤖 Integración con Telegram — control total vía bot personal
🔁 Failover automático de API keys — sistema multi-key para disponibilidad continua
🆓 Modelos gratuitos de OpenRouter — sin coste mensual
🔧 Auto-inicio con Systemd — arranque automático con el sistema


Requisitos Previos
HerramientaVersión mínimaNode.js + npmv18 o superiorGitCualquier versión recienteTelegram BotCreado vía @BotFatherOpenRouterCuenta con API key gratuita

Instalación Rápida
bash# 1. Configurar npm sin permisos root
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# 2. Instalar OpenClaw
npm install -g openclaw@latest

# 3. Crear estructura de directorios
mkdir -p ~/.openclaw/{scripts,logs,state,agents/main/agent}

# 4. Verificar instalación
openclaw --version

Estructura del Proyecto
~/.openclaw/
├── openclaw.json          # Configuración principal
├── logs/                  # Archivos de registro
├── scripts/
│   └── key-health.sh      # Script de rotación de API keys
├── state/                 # Estado persistente del gateway
├── agents/main/agent/
│   ├── auth-profiles.json
│   └── models.json
└── workspace/
    ├── SOUL.md
    ├── AGENTS.md
    └── TOOLS.md

Documentación
📄 La documentación completa está disponible en el archivo PDF de este repositorio:
Configuración e instalación de OpenClaw.pdf
Incluye:

Configuración detallada del archivo openclaw.json
Guía de vinculación con Telegram (pairing)
Modelos gratuitos disponibles en OpenRouter
Sistema de multi-key con failover automático
Configuración del servicio systemd
Guía de diagnóstico y solución de errores


Estado de Cuentas
CuentaEstadoVersión 1 (principal)❌ Rate limitedVersión 2 (ivancitouso)✅ FuncionandoVersión 3 (gravity 1)❌ Rate limitedVersión 4 (gravity 2)✅ FuncionandoVersión 5❌ Rate limitedVersión 6❌ Rate limited

⚠️ Ejecutar ~/.openclaw/scripts/key-health.sh para detectar y activar automáticamente la primera key operativa.


Comandos Útiles
bash# Gestión del servicio
systemctl --user start   openclaw.service
systemctl --user stop    openclaw.service
systemctl --user restart openclaw.service
systemctl --user status  openclaw.service

# Diagnóstico
openclaw doctor
openclaw models status

# Ver logs en tiempo real
journalctl --user -u openclaw.service -f

Historial de Cambios
FechaCambio2026-04-22Instalación inicial y configuración base2026-04-22Integración del canal de Telegram2026-04-22Sistema de multi-key con failover automático2026-04-22Configuración del auto-inicio con systemd

<div align="center">
  <sub>Documentación creada el 22 de Abril de 2026 · Uso interno</sub>
</div>
