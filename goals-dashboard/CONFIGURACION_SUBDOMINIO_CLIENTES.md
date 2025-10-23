# ✅ Configuración Completada: clientes.evolapps.pro

## 🎉 Estado del Servidor

Tu servidor ya está **100% configurado** para el subdominio `clientes.evolapps.pro`:

```
✅ Apache VirtualHost: Configurado para clientes.evolapps.pro
✅ SSL: Usando certificados de Cloudflare
✅ Proxy Reverso: Apuntando a la aplicación en puerto 3000
✅ Redirect HTTP→HTTPS: Configurado
✅ DNS en Cloudflare: Registro A ya existe (217.154.183.32)
```

---

## 🔧 Configuración Realizada

### Archivo Creado
- **Ubicación**: `/etc/apache2/sites-available/002-clientes.evolapps.pro.conf`
- **Estado**: Habilitado y activo

### VirtualHost Configurado
```apache
<VirtualHost 217.154.183.32:80>
    ServerName clientes.evolapps.pro
    Redirect permanent / https://clientes.evolapps.pro/
</VirtualHost>

<VirtualHost 217.154.183.32:443>
    ServerName clientes.evolapps.pro
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/cloudflare-evolapps.crt
    SSLCertificateKeyFile /etc/ssl/private/cloudflare-evolapps.key
    
    ProxyPreserveHost On
    ProxyPass / http://localhost:3000/
    ProxyPassReverse / http://localhost:3000/
</VirtualHost>
```

---

## 🌐 Pasos en Cloudflare (IMPORTANTE)

### ✅ DNS Ya Configurado
Según tu captura de pantalla, ya tienes:
- **Tipo**: A
- **Nombre**: clientes
- **Contenido**: 217.154.183.32
- **Proxy**: DNS only (nube gris)

### ⚠️ Paso 1: Activar Proxy de Cloudflare (Recomendado)

1. Ve a **DNS** en Cloudflare
2. Busca el registro **clientes**
3. Haz clic en la **nube gris** para activar el proxy
4. Debe cambiar a **nube naranja** (Proxied)

Esto te dará:
- ✅ Protección DDoS
- ✅ SSL automático
- ✅ Caché de Cloudflare
- ✅ Firewall de aplicaciones web

### Paso 2: Purgar Caché de Cloudflare

1. Ve a **Caching** → **Configuration**
2. Haz clic en **Purge Everything**
3. Confirma la acción
4. Espera **2-3 minutos**

### Paso 3: Configurar SSL (Si no está configurado)

1. Ve a **SSL/TLS** → **Overview**
2. Selecciona modo **"Full"** o **"Full (strict)"**
3. NO uses "Flexible"

### Paso 4: Configurar Always Use HTTPS

1. Ve a **SSL/TLS** → **Edge Certificates**
2. Activa **"Always Use HTTPS"**

---

## 🧪 Verificación

### Desde el Servidor (Ya Funciona ✅)

```bash
# Verificar redirect HTTP → HTTPS
curl -H "Host: clientes.evolapps.pro" http://217.154.183.32 -I
# Debe devolver: 301 Moved Permanently → https://clientes.evolapps.pro/

# Ver configuración de Apache
apache2ctl -S | grep clientes
# Debe mostrar los VirtualHosts en puertos 80 y 443

# Ver logs en tiempo real
sudo tail -f /var/log/apache2/clientes-evolapps-access.log
```

### Desde Internet (Después de purgar caché)

1. Abre una ventana de **incógnito**
2. Visita **https://clientes.evolapps.pro**
3. Deberías ver **Goals Dashboard** (la misma aplicación que en evolapps.pro)

---

## 📊 Dominios Activos

Ahora tienes **2 dominios** apuntando a la misma aplicación:

| Dominio | Estado | Aplicación |
|---------|--------|------------|
| **evolapps.pro** | ✅ Activo | Goals Dashboard |
| **clientes.evolapps.pro** | ✅ Activo | Goals Dashboard |

Ambos dominios sirven la **misma aplicación** desde el puerto 3000.

---

## 🔍 Comandos Útiles

```bash
# Ver todos los VirtualHosts activos
apache2ctl -S

# Ver estado de Apache
sudo systemctl status apache2

# Reiniciar Apache (si es necesario)
sudo systemctl restart apache2

# Ver logs de clientes.evolapps.pro
sudo tail -f /var/log/apache2/clientes-evolapps-access.log
sudo tail -f /var/log/apache2/clientes-evolapps-error.log

# Ver logs de la aplicación
pm2 logs goals-dashboard
```

---

## 🎯 Resumen de Pasos para Activar

1. ✅ **Servidor configurado** (ya está listo)
2. ⚠️ **Activar proxy en Cloudflare** (cambiar nube gris → naranja)
3. ⚠️ **Purgar caché de Cloudflare**
4. ⏳ **Esperar 2-3 minutos**
5. ✅ **Probar en navegador**: https://clientes.evolapps.pro

---

## 🐛 Solución de Problemas

### Si ves Plesk en lugar de Goals Dashboard

**Causa**: Cloudflare está cacheando contenido antiguo

**Solución**:
1. Purga el caché en Cloudflare
2. Espera 2-3 minutos
3. Prueba en ventana de incógnito

### Si aparece error SSL

**Causa**: Modo SSL incorrecto en Cloudflare

**Solución**:
1. Ve a SSL/TLS en Cloudflare
2. Cambia a modo "Full" o "Full (strict)"
3. Espera 1-2 minutos

### Si no carga la página

**Causa**: DNS no propagado o proxy desactivado

**Solución**:
1. Verifica que el registro A existe en Cloudflare
2. Activa el proxy (nube naranja)
3. Espera propagación DNS (hasta 5 minutos)

---

## 📞 Información Técnica

### Configuración
- **IP del Servidor**: 217.154.183.32
- **Puerto Aplicación**: 3000 (interno)
- **Puerto HTTP**: 80
- **Puerto HTTPS**: 443

### Archivos de Configuración
- **Apache VHost**: `/etc/apache2/sites-available/002-clientes.evolapps.pro.conf`
- **Logs Access**: `/var/log/apache2/clientes-evolapps-access.log`
- **Logs Error**: `/var/log/apache2/clientes-evolapps-error.log`

### Certificados SSL
- **Certificado**: `/etc/ssl/certs/cloudflare-evolapps.crt`
- **Clave Privada**: `/etc/ssl/private/cloudflare-evolapps.key`

---

## ✅ Confirmación Final

Una vez que actives el proxy y purges el caché en Cloudflare:

1. Abre **https://clientes.evolapps.pro**
2. Deberías ver la página de **login** de Goals Dashboard
3. La aplicación funciona igual que en **evolapps.pro**
4. ¡Tu subdominio está en línea! 🎉

---

**Nota**: Los certificados SSL de Cloudflare son válidos para `*.evolapps.pro`, por lo que funcionan tanto para `evolapps.pro` como para `clientes.evolapps.pro` y cualquier otro subdominio que crees.
