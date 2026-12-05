# AstrOS — Guía de post-instalación

Colección de soluciones para problemas conocidos en AstrOS. Ejecuta los comandos con precaución y revisa las rutas, las variables y los identificadores antes de aplicarlos.

## Índice

- [Iconos de aplicaciones creadas con Brave](#iconos-de-aplicaciones-creadas-con-brave)
- [PWA como aplicación de correo predeterminada](#pwa-como-aplicación-de-correo-predeterminada)
- [Idioma del teclado en Cosmic Greeter](#idioma-del-teclado-en-cosmic-greeter)
- [Luz nocturna en Cosmic](#luz-nocturna-en-cosmic)
- [Exposición de seguridad de `tuned`](#exposición-de-seguridad-de-tuned)
- [Soporte de ntSync](#soporte-de-ntsync)
- [Rendimiento de juegos con Proton](#rendimiento-de-juegos-con-proton)
- [Overclocking de AMD GPU](#overclocking-de-amd-gpu)
- [Suspensión con AMD GPU](#suspensión-con-amd-gpu)
- [Endurecimiento de sysctl](#endurecimiento-de-sysctl)
- [Discos externos en Flatpak Steam](#discos-externos-en-flatpak-steam)
- [Overlay de Steam](#overlay-de-steam)
- [Montaje automático de discos](#montaje-automático-de-discos)
- [Repositorio adicional de Flatpak](#repositorio-adicional-de-flatpak)
- [Texto durante el apagado con un PIN de LUKS](#texto-durante-el-apagado-con-un-pin-de-luks)
- [Directorios de usuario en inglés](#directorios-de-usuario-en-inglés)

## Iconos de aplicaciones creadas con Brave

Las aplicaciones web creadas desde Brave pueden conservar una ruta incorrecta para sus iconos.

```bash
sed -i 's|/\.var/app/com\.brave\.Browser/data/icons|/\.local/share/icons|g' ~/.local/share/applications/*brave*.desktop
```

## PWA como aplicación de correo predeterminada

Añade el manejador `mailto` a la PWA correspondiente:

```ini
MimeType=x-scheme-handler/mailto;
```

Esta entrada debe añadirse dentro de la sección `[Desktop Entry]` de los archivos `.desktop` de la PWA ubicados en `~/.local/share/applications/`.

## Idioma del teclado en Cosmic Greeter

Copia la configuración del teclado de tu usuario al perfil del iniciador de sesión:

```bash
sudo mkdir -p /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1
sudo cp ~/.config/cosmic/com.system76.CosmicComp/v1/xkb_config /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1/xkb_config
sudo chown -R cosmic-greeter:cosmic-greeter /var/lib/cosmic-greeter/.config
```

## Luz nocturna en Cosmic

Descarga la versión más reciente desde [cosmic-nightlight](https://github.com/cosmic-nightlight/cosmic-nightlight/releases), instala el paquete Flatpak y añade un punto de montaje para permitir escribir en `/usr/local`:

```bash
flatpak install --user ./cosmic-nightlight-*.flatpak

sudo mkdir -p /var/usr-local/{bin,etc,games,include,lib,man,sbin,share,src}

sudo tee /etc/systemd/system/usr-local.mount >/dev/null <<'EOF'
[Unit]
Description=Bind mount para /usr/local
DefaultDependencies=no
Conflicts=umount.target
Before=local-fs.target umount.target
After=var.mount

[Mount]
What=/var/usr-local
Where=/usr/local
Type=none
Options=bind

[Install]
WantedBy=local-fs.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now usr-local.mount
sudo touch /usr/local/bin/test
sudo rm /usr/local/bin/test
```

Para revertir la configuración:

```bash
flatpak uninstall io.github.cosmic_nightlight
sudo systemctl disable --now usr-local.mount
sudo rm /etc/systemd/system/usr-local.mount
sudo rm -rf /var/usr-local
```

## Exposición de seguridad de `tuned`

Consulta el análisis relacionado en el [pull request 62](https://code.astros-linux.org/AstrOS/AstrOS/pulls/62/files). Para aplicar los ajustes incluidos en AstrOS:

```bash
sudo mkdir -p /etc/systemd/system/tuned.service.d /etc/systemd/system/tuned-ppd.service.d
sudo systemctl daemon-reload
sudo systemctl restart tuned.service tuned-ppd.service
systemctl status tuned.service tuned-ppd.service --no-pager
systemd-analyze security tuned.service tuned-ppd.service | grep "Overall exposure"
```

## Soporte de ntSync

Carga el módulo `ntsync` al iniciar el sistema:

```bash
echo "ntsync" | sudo tee /etc/modules-load.d/ntsync.conf
```

## Rendimiento de juegos con Proton

Desactiva la mitigación de bloqueos divididos de núcleo si provoca retrasos en determinados juegos:

```bash
echo 'kernel.split_lock_mitigate=0' | sudo tee /etc/sysctl.d/99-splitlock.conf
sudo sysctl --system
```

Añade las siguientes variables a las opciones de lanzamiento de Steam:

```text
PROTON_UPSCALER_UPGRADE=1 PROTON_UPSCALER_INFO=1 PROTON_RADV=1 DXVK_CONFIG="dxvk.maxFrameRate=110" VKD3D_FRAME_RATE=110 %command%
```

> Esta configuración puede afectar a la seguridad o estabilidad del sistema.

## Overclocking de AMD GPU

Activa la máscara de características necesaria para permitir la configuración tradicional de overclocking:

```bash
echo "options amdgpu ppfeaturemask=0xfffd7fff" | sudo tee /etc/modprobe.d/amdgpu.conf
echo 'kernel.printk = 0 3 3 3' | sudo tee /etc/sysctl.d/99-quiet-console.conf
```

Reinicia el equipo para cargar los nuevos parámetros.

## Suspensión con AMD GPU

Si la suspensión falla en determinados equipos con GPU AMD:

```bash
echo "options amdgpu runpm=0" | sudo tee /etc/modprobe.d/amdgpu-suspend.conf
```

Reinicia el equipo para aplicar el cambio.

## Endurecimiento de sysctl

Consulta los ajustes adicionales disponibles en el [pull request 64](https://code.astros-linux.org/AstrOS/AstrOS/pulls/64).

## Discos externos en Flatpak Steam

Actualiza Steam a la versión beta o concede temporalmente acceso de lectura al sistema de archivos:

```bash
flatpak override --user --filesystem=host-root:ro com.valvesoftware.Steam
```

Después de configurar los discos, restaura los permisos desde **Flatseal**:

```bash
flatpak override --user --reset com.valvesoftware.Steam
```

## Overlay de Steam

Edita el archivo de configuración de la capa Vulkan:

```bash
nano ~/.var/app/com.valvesoftware.Steam/.local/share/vulkan/implicit_layer.d/steamoverlay_x86_64.json
```

Consulta el [issue 1591 de Flathub](https://github.com/flathub/com.valvesoftware.Steam/issues/1591) para conocer la configuración compatible con tu versión de Steam.

## Montaje automático de discos

Añade una entrada a `/etc/fstab` usando el UUID del disco. Sustituye los valores de ejemplo:

```fstab
UUID=b9c9a7b9-f8f9-40b8-aaed-89f1cdc***** /run/media/usuario/Juegos btrfs defaults,nofail,noatime 0 0
```

Después de modificar el archivo, verifica la configuración antes de reiniciar:

```bash
sudo findmnt --verify --tab-file /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

## Repositorio adicional de Flatpak

Añade el repositorio `artcraft-oci` como remota del usuario:

```bash
flatpak remote-add --user --if-not-exists artcraft-oci https://getartcraft.com/artcraft-oci.flatpakrepo
```

## Texto durante el apagado con un PIN de LUKS

La salida de texto visible durante el apagado se puede suprimir mediante una configuración de `auditctl` ejecutada por una unidad de systemd personalizada.

> Antes de aplicar esta solución, identifica qué unidad o proceso genera el texto y evita desactivar indiscriminadamente el registro de auditoría del sistema.

Instala la unidad de sistema y habilítala:

```bash
sudo tee /etc/systemd/system/disable-audit-at-shutdown.service >/dev/null <<'EOF'
[Unit]
Description=Desactivar auditoría antes del apagado
Before=shutdown.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/auditctl -e 0

[Install]
WantedBy=shutdown.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable disable-audit-at-shutdown.service
```

## Directorios de usuario en inglés

El problema está relacionado con una posible corrección ya aplicada, documentada en el [issue 55](https://code.astros-linux.org/AstrOS/AstrOS/issues/55).

Para configurar los directorios en español y eliminar las carpetas inglesas:

```bash
LANG=es_ES.UTF-8 xdg-user-dirs-update --force
rm -rf ~/Desktop ~/Documents ~/Downloads ~/Music ~/Pictures ~/Projects ~/Public ~/Templates ~/Videos
```

> Elimina únicamente las carpetas que sean rutas antiguas no utilizadas. Si contienen archivos, muévelos antes de ejecutar el último comando.

## Advertencia

Las soluciones que modifican `/etc`, el cargador de arranque, el kernel o la configuración de systemd requieren privilegios administrativos y pueden afectar al arranque o al rendimiento del equipo. Realiza una copia de seguridad y confirma la compatibilidad antes de aplicarlas.
