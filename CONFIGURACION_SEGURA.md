# 🔐 Configuración Segura de Credenciales

## ⚠️ IMPORTANTE: NO Guardes Credenciales en Variables de Entorno

Hemos migrado a un sistema **más seguro** usando archivos `.env` locales.

---

## 🚀 Paso 1: Instalar Dependencias

```bash
pip install -r requirements.txt
```

Esto instalará `python-dotenv` automáticamente.

---

## 🔑 Paso 2: Configurar Credenciales Localmente

### Opción A: Archivo `.env` (Recomendado - Fácil)

1. **Copia el archivo de plantilla:**
   ```bash
   # Windows
   copy .env.example .env
   
   # Linux/macOS
   cp .env.example .env
   ```

2. **Edita `.env` con tus credenciales reales:**
   ```env
   SRI_RUC=1234567890001
   SRI_CLAVE=tu_contraseña_aqui
   ```

3. **Ejecuta el script normalmente:**
   ```bash
   python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12
   ```

### Opción B: Variables de Entorno (Si prefieres)

```bash
# Windows PowerShell
$env:SRI_RUC = "1234567890001"
$env:SRI_CLAVE = "tu_contraseña"
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12

# Linux/macOS
export SRI_RUC="1234567890001"
export SRI_CLAVE="tu_contraseña"
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12
```

---

## ✅ Verificación de Seguridad

### ✔️ Lo que está seguro:

1. **Archivo `.env` local**
   - ✅ Se ignora en git (protegido en `.gitignore`)
   - ✅ Solo tú tienes acceso a tus credenciales
   - ✅ No se sincroniza a repositorio público

2. **Credenciales protegidas**
   - ✅ No aparecen en logs (redactadas)
   - ✅ Archivo de logs con permisos restrictivos
   - ✅ Validación antes de usar

3. **Mejor que variables de entorno**
   - ✅ Menos visible en `ps aux` / `Get-Process`
   - ✅ Centralizado en un archivo
   - ✅ Fácil de rotar

---

## 🔍 ¿Dónde están mis credenciales?

| Ubicación | Seguridad | Visibilidad |
|-----------|-----------|-------------|
| `.env` (local) | ⭐⭐⭐⭐⭐ | Solo en tu máquina |
| Variables de entorno | ⭐⭐⭐ | Visible en listado de procesos |
| Código fuente | ⭐ | NUNCA hagas esto |
| Git repository | ✖️ | NUNCA commits esto |

---

## 📋 Checklist Antes de Usar

- [ ] Creé `.env` a partir de `.env.example`
- [ ] Edité `.env` con mis credenciales reales
- [ ] Verificué que `.env` está en `.gitignore`
- [ ] Instalé `python-dotenv` con `pip install -r requirements.txt`
- [ ] No compartí el archivo `.env` con nadie
- [ ] No subí `.env` a git

---

## 🚫 Problemas Comunes

### Error: "Credenciales no configuradas"

**Solución:**
```bash
# Verifica que .env existe
ls -la .env        # Linux/macOS
dir .env           # Windows

# Si no existe, cópialo
cp .env.example .env

# Edita con tus credenciales
# (usa tu editor favorito: vim, nano, VSCode, etc.)
```

### Error: "No module named 'dotenv'"

**Solución:**
```bash
pip install python-dotenv
# O reinstala todo
pip install -r requirements.txt
```

### ¿Cómo verificar que se carga correctamente?

Crea un archivo temporal `test_env.py`:
```python
from dotenv import load_dotenv
import os

load_dotenv()
print(f"RUC: {'***' if os.environ.get('SRI_RUC') else 'NO CONFIGURADO'}")
print(f"CLAVE: {'***' if os.environ.get('SRI_CLAVE') else 'NO CONFIGURADO'}")
```

Ejecuta:
```bash
python test_env.py
```

---

## 🔐 Protección Adicional

### Permisos del archivo `.env` (Linux/macOS)
```bash
chmod 600 .env
# Esto restringe lectura/escritura solo al propietario
```

### No hagas esto:
```bash
# ❌ MAL: Dejar .env con permisos abiertos
chmod 644 .env

# ❌ MAL: Publicar .env en pastebin/Discord
# ❌ MAL: Commitear .env a git
# ❌ MAL: Dejar .env en el escritorio compartido
```

---

## 📚 Referencia Rápida

```bash
# 1. Configuración inicial (una sola vez)
cp .env.example .env
# Edita .env con tus credenciales

# 2. Instala dependencias (una sola vez)
pip install -r requirements.txt

# 3. Ejecuta el script (cada vez que lo necesites)
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12
```

---

## ❓ Preguntas Frecuentes

**P: ¿Es seguro tener `.env` en mi máquina?**  
R: Sí, siempre que:
- No lo compartas
- No lo subas a git
- Tu máquina esté protegida
- No tengas permisos abiertos en el archivo

**P: ¿Qué pasa si comprendo `.env` accidentalmente?**  
R: 
1. Regenera tus credenciales en el portal SRI
2. Revertir commit: `git revert <commit-hash>`
3. Contactar al equipo SRI si es necesario

**P: ¿Puedo usar `.env` en producción?**  
R: No recomendado. Para producción usa:
- Variables de entorno en el servidor
- Secretos de CI/CD (GitHub Secrets, AWS Secrets Manager, etc.)
- Vaults seguros (Vault, 1Password, etc.)

---

Para más detalles de seguridad, consulta: **SECURITY-REVIEW.md**
