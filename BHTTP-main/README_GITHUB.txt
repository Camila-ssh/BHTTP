SUPERFLASH BHTTP - NEW GOLDEN v2.5.4 PORTS ON DEMAND
Engine 2.4.1-btun-compat-keepalive (SIN CAMBIOS)

Instalación / actualización:
  curl -fsSL "https://raw.githubusercontent.com/apksdemons/BHTTP/main/install.sh" | sudo bash -s -- install

Menú después de instalar:
  sudo bhttp

CAMBIO v2.5.4 — VPS NUEVA SIN PUERTO BHTTP POR DEFECTO
- En una VPS NUEVA, instalar el script NO abre automáticamente el puerto 80 ni ningún otro puerto BHTTP.
- El motor, el manager, el perfil HIGH PERFORMANCE + STABILITY y el autoarranque quedan preparados.
- El encabezado mostrará:
    Puerto BHTTP : ninguno
- Tú eliges después los puertos desde el menú:
    16) Abrir/agregar puerto BHTTP
    17) Cerrar/eliminar puerto BHTTP
- El primer puerto que abras queda activo y habilitado para reinicios.
- Puedes agregar tantos puertos BHTTP adicionales como necesites (siempre que estén libres).
- Todos los puertos administrados se muestran directamente en el encabezado, por ejemplo:
    Puerto BHTTP : 8080, 8880, 2052

ACTUALIZACIONES DE VPS YA INSTALADAS
- Si actualizas una VPS que ya tiene BHTTP configurado (por ejemplo :80), v2.5.4 CONSERVA esos puertos.
- No cierra ni migra automáticamente puertos existentes.
- El cambio "sin puerto por defecto" se aplica a instalaciones nuevas sin configuración BHTTP previa.

COMPORTAMIENTO DE CADA PUERTO
- Usa exactamente el mismo Engine 2.4.1-btun-compat-keepalive.
- BHP1 ORIGINAL + TCP Keep-Alive.
- Mismo SSH backend configurado (por defecto 127.0.0.1:22).
- Servicio systemd con auto-boot.
- Si UFW/firewalld está activo, el manager abre la regla solo para el puerto elegido.
- Al cerrar un puerto desde la opción 17, elimina su listener/auto-boot y quita la regla local solo si fue creada por este manager.
- Si el puerto ya está ocupado por otro servicio, el manager se niega a tocarlo.

NO CAMBIA
- Engine/BHP1.
- TCP Keep-Alive.
- BBR/fq/tuning.
- Rendimiento y estabilidad de BHTTP.
- SSH/sshd.
- XHTTP/H2, V2RAY u otros servicios.

Perfil recomendado para BTUN/SuperFlash:
  BHTTP | cualquiera de tus puertos abiertos | DNS 1.1.1.1 | Upload 16 | Download 32
