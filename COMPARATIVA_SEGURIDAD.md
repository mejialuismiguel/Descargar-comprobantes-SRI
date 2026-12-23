# 🔒 Comparativa: Métodos de Manejo de Credenciales

## Antes (❌ Inseguro) → Después (✅ Seguro)

```
❌ ANTES: Variables de Entorno
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
$ export SRI_RUC=1234567890001
$ export SRI_CLAVE=contraseña

✖️ Problemas:
  • Visible en: ps aux, Get-Process, env
  • Riesgo de exposición en scripts
  • Difícil de rotar
  • Puede aparecer en logs de sesión


✅ AHORA: Archivo .env Local (python-dotenv)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Archivo .env (local, NO en git):
─────────────────────────────────
SRI_RUC=1234567890001
SRI_CLAVE=contraseña

✅ Ventajas:
  ✓ Archivo local sin sincronizar a git
  ✓ No visible en listado de procesos
  ✓ Centralizado y fácil de gestionar
  ✓ Estándar de industria
  ✓ Mejor seguridad que variables de env
```

---

## 🔄 Flujo de Trabajo

### Setup Inicial (Una sola vez)

```
1. Descargar proyecto
   git clone <repo>
   
2. Crear .env desde plantilla
   cp .env.example .env
   
3. Editar .env con credenciales reales
   vim .env  # o tu editor favorito
   
4. Instalar dependencias
   pip install -r requirements.txt
   
✅ Listo! Ya puedes ejecutar el script
```

### Uso Diario (Cada vez)

```
Simplemente ejecuta:
$ python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12

¿Dónde carga credenciales?
load_dotenv() → Lee desde .env → ✅ Listo
```

---

## 📂 Estructura de Archivos

```
Descargar-comprobantes-SRI/
├── descargar_comprobantes_sri.py     # Código principal
├── requirements.txt                  # Dependencias (incluye python-dotenv)
├── .gitignore                        # Protege .env de git
│   └── .env  ← AQUÍ NUNCA SE SUBE
│
├── .env.example                      # Plantilla (SÍ se versiona)
├── CONFIGURACION_SEGURA.md           # Guía detallada
├── GUIA_RAPIDA.md                    # Inicio rápido (TÚ ESTÁS AQUÍ)
├── SECURITY-REVIEW.md                # Análisis de vulnerabilidades
│
└── sri_comprobantes/                 # Descargas (ignorado en git)
    ├── 2024-01/
    ├── 2024-02/
    └── ...
```

---

## 🛡️ Checklist de Seguridad

- [ ] `.env` existe (creé desde `.env.example`)
- [ ] `.env` tiene credenciales reales
- [ ] `.env` NO está en git (verificar `.gitignore`)
- [ ] `python-dotenv` está instalado
- [ ] Script se ejecuta sin errores
- [ ] NO compartí `.env` con nadie
- [ ] NO publiqué `.env` en pastebin/Discord/Chat

---

## ⚡ Comparativa Rápida

| Método | Seguridad | Comodidad | Recomendado |
|--------|-----------|----------|------------|
| Hardcodeado | ⭐ | ⭐⭐⭐⭐⭐ | ❌ NUNCA |
| Env vars | ⭐⭐⭐ | ⭐⭐ | ⚠️ Temporal |
| **.env local** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ RECOMENDADO |
| Keyring | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ✅ Producción |

---

## 🚀 Comienza Ahora

```bash
# 1. Crear .env
cp .env.example .env

# 2. Editar (abre con tu editor favorito)
# Reemplaza:
#   SRI_RUC=1234567890001 → SRI_RUC=TU_RUC_REAL
#   SRI_CLAVE=tu_contraseña_aqui → SRI_CLAVE=TU_CONTRASEÑA_REAL

# 3. Instalar (si no lo hiciste)
pip install -r requirements.txt

# 4. Ejecutar
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12

# ✅ ¡Listo!
```

---

## 📞 Soporte

- Guía completa: **CONFIGURACION_SEGURA.md**
- Vulnerabilidades corregidas: **SECURITY-REVIEW.md**
- Código: **descargar_comprobantes_sri.py**
