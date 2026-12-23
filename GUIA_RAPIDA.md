# 🚀 Guía Rápida: Usar .env Local (Seguro)

## 3 Pasos Simples

### Paso 1️⃣: Crear archivo `.env`
```bash
# Windows
copy .env.example .env

# Linux/macOS  
cp .env.example .env
```

### Paso 2️⃣: Editar `.env` con tus credenciales
Abre el archivo `.env` con tu editor favorito:
```env
SRI_RUC=1234567890001          # Tu RUC o cédula
SRI_CLAVE=tu_contraseña_real   # Tu contraseña del portal
```

### Paso 3️⃣: Ejecutar (como siempre)
```bash
python descargar_comprobantes_sri.py --desde 2024-01 --hasta 2024-12
```

---

## ✅ ¿Por Qué es Más Seguro?

| Aspecto | Variables Env | .env Local |
|--------|----------------|-----------|
| Visible en `ps aux` | ⚠️ Sí | ✅ No |
| Se sincroniza a git | ⚠️ Riesgo | ✅ No (.gitignore) |
| Fácil de compartir accidentalmente | ⚠️ Sí | ✅ No |
| Práctico de usar | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## 🔒 Protección

✅ **Automático:**
- `.env` está en `.gitignore` (nunca se sube a git)
- Credenciales no aparecen en logs
- Archivo de logs protegido

📝 **Debes hacer:**
1. No compartas el archivo `.env`
2. No lo publiques en pastebin/Discord
3. No lo dejes en carpeta compartida

---

## 🆘 Si Algo Sale Mal

```bash
# Error: "Credenciales no configuradas"
# → Verifica que .env existe y tiene valores reales
ls -la .env     # Verifica existencia

# Error: "No module named 'dotenv'"
# → Instala la dependencia
pip install -r requirements.txt

# "No puedo ver el archivo .env"
# → Los archivos que empiezan con . están ocultos
# Windows: Habilitar "Mostrar archivos ocultos"
# Linux/macOS: ls -la (la -a muestra ocultos)
```

---

## 📚 Más Información

Lee: **CONFIGURACION_SEGURA.md** para detalles completos
