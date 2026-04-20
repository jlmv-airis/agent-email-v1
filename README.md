# 📧 Agent Email AIRIS - Versión V1.0.13

Este es el sistema SaaS unificado de gestión de correos electrónicos. Se ha refactorizado para eliminar dependencias externas (como n8n) y utilizar una arquitectura limpia de **Python (Flask) + SQLite**.

## 📌 Estado Actual del Proyecto
- **Versión:** V1.0.12
- **Acceso:** [http://localhost:8000](http://localhost:8000) (Se requiere login).
- **Flujo:** Login ➔ Redirección a Dashboard (index.html).

## 📁 Estructura de Archivos
- `/backend`: Servidor Flask (`server.py`) y llave de cifrado (`.key`).
- `/frontend`: Interfaz de usuario (`login.html` e `index.html`).
- `/database`: Base de datos local SQLite (`agent_email.db`).
- `/logs`: Archivos de log del sistema.

## 🔐 Credenciales por Defecto
- **Email:** `admin@airis.com`
- **Contraseña:** `admin`

## 🚀 Cómo Iniciar el Sistema

### Opción 1: Script de PowerShell (Recomendado)
```powershell
.\INICIAR-SISTEMA.ps1
```

### Opción 2: Manual
```bash
cd backend
python server.py
```
Luego accede a: http://localhost:8000

## ✨ Características Implementadas (V1.0.12)

### 🖥️ Interfaz de Usuario
- [x] **Dashboard Estilo Gmail:** Panel de correos con diseño moderno similar a Gmail
- [x] **Inspector de Correos:** Vista detallada del correo con estilo Gmail (De, Para, CC, Fecha)
- [x] **Gestión de Cc y Cco (BCC):** Modal de respuesta con campos editables y soporte multi-destinatario.
- [x] **Sidebar con Empresas:** Navegación por buzones de empresas
- [x] **Gráficos de Tendencias:** Estadísticas visuales de tickets
- [x] **Gestión de Adjuntos:** Barra visual de archivos adjuntos con eliminación individual y previsualización.
- [x] **UI de Operador Simplificada:** Interfaz limpia que oculta controles de gestión y asignación para operadores.

### 📧 Gestión de Correos
- [x] **Sincronización IMAP:** Sincronización transparente de correos de múltiples cuentas
- [x] **Entregabilidad Optimizada (SMTP):** Generación de cabeceras profesionales (`Message-ID`, `Date`, `Reply-To`) para evitar filtros SPAM.
- [x] **Soporte Multi-correo:** Envío a múltiples destinatarios separados por comas.
- [x] **Estados Automáticos Dinámicos:** Pendiente → Asignado → Respondido por [Operador] → Cerrado
- [x] **Bandeja de Borradores Avanzada:** Autoguardado silencioso del editor y ventana "Mis Borradores" dedicada.

### 🤖 Inteligencia Artificial (Engine 3.1)
- [x] **Cascada Inteligente de IA:** Soporte dinámico para **Gemini 3.1 Pro**, **Gemini 2.5 Flash** y **Gemini 1.5 Flash**.
- [x] **Identificación de Modelos por Llave:** Soporte para llaves `AQ.` y `AIzaSy` con detección automática de cuota.

### ⚙️ Administración
- [x] **Gestión de Colaboradores:** Crear/editar/eliminar operadores
- [x] **Gestión de Empresas:** Agregar cuentas de correo IMAP
- [x] **Cifrado AES de Credenciales:** Seguridad mediante llave `.key` local.

### 🎨 Mejoras Visuales Recientes
- [x] Botón Eliminar con estilo Gmail (solo icono)
- [x] Línea divisoria entre header y cuerpo del mensaje
- [x] "PARA:" en negrita color oscuro
- [x] Botón de eliminar en barra de acciones inferiores

## 🔧 Configuración de API de IA

Para habilitar la generación automática de respuestas:

1. Obtén una API Key de **Google Gemini** en: https://aistudio.google.com/app/apikey
2. Abre **⚙️ Configuración** en el panel
3. En la sección "Configuración IA", ingresa tu API Key
4. Guarda y verifica que el estado muestre "API Key funcionando"

## 📊 Estados de Tickets

| Estado | Descripción |
|--------|-------------|
| ⏳ Pendiente | Correo nuevo, sin asignar |
| 🔄 En Proceso | Asignado a un operador |
| ✅ Respondido | Operator ha respondido |
| 🔒 Cerrado | Ticket completado |

## 🛠️ Tecnologías Usadas

- **Backend:** Python, Flask, SQLite
- **Frontend:** HTML, TailwindCSS, JavaScript
- **Seguridad:** JWT, Fernet Encryption
- **Email:** IMAP/SMTP

---

---

## �对比 Cambios de V1.0.11 a V1.0.13

### 🔄 Cambios en el Backend (`server.py`)
- **Líneas 1-50:** Imports y configuración centralizada con `config.py`
- **Líneas 97-108:** CORS configurado con whitelist desde `config.CORS_ALLOWED_ORIGINS`
- **Líneas 154-206:** API de autenticación completa (login, verify token)
- **Líneas 290-375:** Actualización de hilos con sincronización IMAP automática
- **Líneas 687-763:** APIs de administración: db-stats, db-optimize, backups, restore
- **Líneas 765-840:** Sincronización IMAP multi-carpetas (INBOX, SENT, DRAFTS, TRASH)
- **Líneas 883-976:** Motor IA con soporte multi-modelo (Gemini 1.5/2.0/2.5/3.1)
- **Líneas 977-1230:** CRUD completo: etiquetas, borradores, envíos programados
- **Líneas 1237-1330:** Envío SMTP con copias en IMAP

### 🆕 Nuevas Funcionalidades V1.0.12/V1.0.13
| # | Feature | Archivo |
|---|---------|---------|
| 1 | Health check endpoint (`/api/health`) | `server.py:147-151` |
| 2 | Sincronización IMAP por carpetas | `server.py:776-826` |
| 3 | Motor IA multi-modelo | `server.py:883-976` |
| 4 | CRUD Etiquetas | `server.py:977-1083` |
| 5 | API Borradores | `server.py:1085-1168` |
| 6 | Envíos Programados | `server.py:1170-1235` |
| 7 | Backup/Restore | `backup_manager.py` |
| 8 | Optimización BD | `database.py:optimize_all()` |

### 🔧 Archivos del Backend
| Archivo | Líneas | Propósito |
|---------|-------|-----------|
| `server.py` | 1330+ | API REST completa |
| `config.py` | - | Configuración centralizada |
| `security.py` | - | Headers y CORS |
| `database.py` | - | Gestión SQLite |
| `backup_manager.py` | - | Backups automáticos |
| `health.py` | - | Health checks |
| `init_db.py` | - | Schema inicial |

### 📊 Comparación de Ramas
```
master (V1.0.13)   → Versión actual con todas las features
v1.0.11            → Rama anterior (sin motor IA multi-modelo, sin envíos programados)
```

**Diferencia estimada:** ~200 líneas de código nuevas en server.py

---

**Última actualización:** lunes, 20 de abril de 2026
**Objetivo:** Mantener el código en `index.html` como la única fuente de verdad para el panel administrativo.