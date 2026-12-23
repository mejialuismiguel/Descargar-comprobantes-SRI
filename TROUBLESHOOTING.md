# 🐛 Solución de Problemas — Descargar Comprobantes SRI

## ✅ Problemas Resueltos

### Error: `AttributeError: module 'signal' has no attribute 'SIGTSTP'`

**Estado:** ✅ **CORREGIDO**

**Causa:** 
- `SIGTSTP` (Ctrl+Z) solo existe en Unix/Linux/macOS
- En Windows no existe, causando error al importar

**Solución Aplicada:**
- Detección automática del sistema operativo
- Si es Windows → solo Ctrl+C
- Si es Unix/Linux/macOS → Ctrl+C y Ctrl+Z

**Cómo Verificar:**
```bash
# Deberías ver esto sin errores:
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-01
```

---

### Error: `SessionNotCreatedException: no chrome binary at /usr/bin/google-chrome`

**Estado:** ✅ **CORREGIDO**

**Causa:**
- Ruta de Chrome estaba hardcodeada para Linux
- En Windows estaba buscando en `/usr/bin/google-chrome` (ruta Linux)
- Chrome en Windows está en `C:\Program Files\Google\Chrome\Application\chrome.exe`

**Solución Aplicada:**
- Función `_detectar_chrome_path()` detecta el SO
- Busca Chrome en las rutas correctas según Windows/macOS/Linux
- Si no encuentra, deja que Selenium lo busque automáticamente

**Rutas Detectadas Automáticamente:**
```
Windows:  C:\Program Files\Google\Chrome\Application\chrome.exe
macOS:    /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
Linux:    /usr/bin/google-chrome
```

---

## 🎮 Controles Disponibles por Sistema

### **Windows**
```
Ctrl+C → Detener ejecución (guardar sesión y salir)
```

### **Linux/macOS**
```
Ctrl+C → Detener ejecución
Ctrl+Z → Pausar/Reanudar ejecución
```

---

## 🔧 Otros Problemas Comunes

### Error: "Credenciales no configuradas"

**Solución:**
1. Verifica que existe el archivo `.env`
2. Verifica que tiene valores (no vacíos)
3. Instala python-dotenv:
   ```bash
   pip install python-dotenv
   ```

### Error: "Login falló"

**Verificaciones:**
1. ¿Las credenciales son correctas?
   ```bash
   # Verifica en el archivo .env
   cat .env  # Linux/macOS
   type .env # Windows
   ```
2. ¿El portal SRI está disponible?
   - Intenta manualmente: https://srienlinea.sri.gob.ec/
3. ¿Hay CAPTCHA activo?
   - Si aparece CAPTCHA, el script no puede proceder

### Error: "Chrome no encontrado"

**Solución (Windows):**
1. Instala Google Chrome desde: https://www.google.com/chrome/
2. El script debería detectarlo automáticamente

**Solución (Linux):**
```bash
sudo apt-get install google-chrome-stable
```

**Solución (macOS):**
```bash
brew install google-chrome
```

---

## 📋 Checklist Pre-Ejecución

Antes de ejecutar, verifica:

- [ ] `.env` existe en el directorio del proyecto
- [ ] `.env` tiene `SRI_RUC` y `SRI_CLAVE` configurados
- [ ] Python 3.7+ instalado (`python --version`)
- [ ] Dependencias instaladas (`pip install -r requirements.txt`)
- [ ] Google Chrome instalado

---

## 🚀 Ejecución de Prueba

Haz una prueba pequeña primero:

```bash
# Descargar solo enero 2024 (prueba rápida)
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-01

# Si funciona, prueba con más meses:
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-03

# Cuando esté listo, descarga todo:
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12
```

---

## 📊 Qué Esperar

### Salida Típica
```
════════════════════════════════════════════════════════════════
SRI — Descarga automática de comprobantes electrónicos
Períodos: 2024-01 → 2024-01
Directorio de salida: /ruta/al/proyecto/sri_comprobantes
════════════════════════════════════════════════════════════════
...
  → 15 comprobantes en esta página.
  → [1/15] Descargando...
  → [2/15] Descargando...
  ...
════════════════════════════════════════════════════════════════
RESUMEN DE DESCARGA
  2024-01: 15 comprobantes descargados
════════════════════════════════════════════════════════════════
```

### Tiempo Estimado
- Por período (mes): 2-5 minutos (depende de cantidad de comprobantes)
- Por comprobante: 10-30 segundos

---

## 🔍 Revisión de Logs

Los logs se guardan en `sri_descarga.log`:

```bash
# Ver todo el log
cat sri_descarga.log          # Linux/macOS
Get-Content sri_descarga.log  # Windows PowerShell

# Ver solo errores
grep -i error sri_descarga.log          # Linux/macOS
Select-String -Pattern "error" sri_descarga.log  # Windows

# Ver últimas líneas
tail -f sri_descarga.log                # Linux/macOS (tiempo real)
Get-Content sri_descarga.log -Tail 20   # Windows (últimas 20 líneas)
```

---

## 📞 Contacto / Soporte

Para problemas específicos del SRI:
- Portal: https://srienlinea.sri.gob.ec/
- Soporte SRI: https://www.sri.gob.ec/

Para problemas del script:
- Revisa `sri_descarga.log` para detalles
- Verifica [SECURITY-REVIEW.md](SECURITY-REVIEW.md) para cambios de seguridad
- Revisa [CONFIGURACION_SEGURA.md](CONFIGURACION_SEGURA.md) para credenciales

---

## ✨ Versiones Recientes

- v2.0: 🔐 Migraci贸n a `.env` local (python-dotenv)
- v1.5: 🐛 Compatibilidad con Windows (signal handlers)
- v1.0: 🔒 Correcciones de seguridad (4 vulnerabilidades)
