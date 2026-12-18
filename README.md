# PP4MNK-ssd-care


PP4MNK SSD Care 1.1
Copyright (C) 2026 PP4MNK
GPL-3.0-only — see COPYING. Retain the copyright and license notices when redistributing.
Release: 2026-12-18
Target: TrixiePup64 XFCE_FUSILLI and F96CE XFCE_FUSILLI (x86_64)
Language: ES / EN. No systemd, daemon, cloud or network access required.

================ ESPAÑOL ================

1. INSTALACIÓN
ACTUALIZACIÓN DESDE 1.0: espere a que no haya mantenimiento en curso.
Desinstale 1.0 mediante PPM antes de instalar 1.1 para evitar registros
duplicados de los mismos archivos. La desinstalación conserva state.json,
contador, intervalos, idioma e historial. No borre .pp4mnk-ssd-care.
Abra el PET con ROX o el gestor de paquetes de Puppy y acepte la instalación.
En PUPMODE 13 guarde la sesión UNA vez para conservar los archivos instalados.
Para integrarlo en una ISO, instale antes de remasterizar.
Inicio desde Menú > Sistema > PP4MNK SSD Care, o desde terminal:
  pp4mnk-ssd-care --gui

Dependencias del sistema (no se incluyen binarios externos en el PET):
  python3 (3.7+), yad, fstrim (util-linux), smartctl (smartmontools).
Compruebe:
  command -v python3 yad fstrim smartctl
Si falta alguna, instálela mediante PPM y el repositorio de SU Puppy.
No se ejecuta apt ni se altera dpkg durante la instalación. No mezcle
paquetes de Ubuntu Focal con Debian Trixie. En Trixie, si su gestor
APT funciona correctamente, smartmontools puede instalarse con:
  apt install smartmontools
En F96CE utilice PPM/repositorios Focal correspondientes a su sistema.
La falta de smartctl no impide registrar arranques o ejecutar TRIM.
Sin yad, utilice los comandos de terminal. Sin python3 no funcionará.

2. FUNCIONAMIENTO
Cada inicio del escritorio Puppy/XFCE lanza el controlador tras 20 segundos.
Se registra un arranque por identificador de arranque del kernel; reiniciar X,
abrir la GUI o ejecutar --boot repetidamente NO suma arranques adicionales.
Se utiliza Startup de Puppy y un autostart XDG específico de XFCE.
El bloqueo impide ejecuciones simultáneas. Si ambos arranques coinciden, el
segundo puede registrar un aviso de bloqueo en /tmp/pp4mnk-ssd-care-start.log.
La primera ejecución de TRIM ocurre tras 20 arranques registrados por defecto.
Puede cambiarlo de 1 a 365 o desactivar el mantenimiento automático en Ajustes.
No recomendamos TRIM muy frecuente; ajuste los arranques a su uso real.
En un fallo se conserva el contador y se reintenta a partir del próximo
arranque; el informe SMART se toma también en el mantenimiento programado.
El mantenimiento manual cuenta el arranque actual si aún no estaba contado,
y si TRIM tiene éxito reinicia el intervalo. Una consulta SMART sola no lo hace.
Los arranques sin escritorio, que finalicen antes de esos 20 segundos o sin
la aplicación disponible NO se cuentan. --boot permite registrarlos manualmente.

3. DATOS PERSISTENTES
Se usa /mnt/home o /initrd/mnt/dev_save, siempre que sea una partición
de almacenamiento real, montada en lectura-escritura y no una capa RAM.
Directorio:
  /mnt/home/.pp4mnk-ssd-care/<identificador>/state.json
Identificador derivado de la ruta PUPSFS (o DISTRO_FILE_PREFIX).
Distintos savefiles del mismo Puppy y ruta comparten historial; instalaciones
con otras rutas tendrán historiales separados. Un cambio de ruta puede iniciar
un contador nuevo. Si /mnt/home apunta a otra ruta, la GUI muestra la real.
El archivo se escribe atómicamente y se sincroniza con fsync, fuera del
savefile; no hace falta pulsar Save para cada arranque. Se conservan 200
entradas (informes SMART incluidos). No se transmiten datos.
Las particiones FAT/exFAT/NTFS con permisos que no permitan un directorio
privado de root se rechazan con un error: no se usa un contador temporal
como si fuera persistente. El diseño está orientado a una partición ext4.
Un arranque con pfix=ram solo será contado si la utilidad forma parte de
la ISO/SFS o sigue instalada y la partición de origen está montada.
No se monta ninguna partición automáticamente. Si no se puede escribir
el estado, no se realiza mantenimiento programado.

4. SEGURIDAD Y ALCANCE
TRIM se limita a la partición donde Puppy guarda/lee su instalación frugal.
Solo se admite un dispositivo SATA/SCSI sdX o NVMe directamente conectado
y no extraíble, con rotational=0 y discard_max_bytes > 0, montado en
escritura como ext4, XFS o F2FS. Se omiten HDD, USB, loop, overlay, RAID,
LVM, dm-crypt, btrfs, FAT, NTFS y otros no contemplados.
No se ejecuta fstrim -a, blkdiscard, fsck ni comandos destructivos de SMART.
No se realiza reparación del sistema de archivos. TRIM descarta bloques libres
y no es un test de salud; es posible que no libere bytes si nada ha cambiado.
SMART consulta información, estado de salud y atributos de SSD fijos
detectados por el kernel usando smartctl -i -H -A. No lanza autotests largos
ni cambia ajustes del firmware. El informe bruto incluye datos como el número
de serie, temperatura, desgaste y errores si el firmware los ofrece.
Un SMART sin alertas no garantiza que el disco no vaya a fallar. Haga copias.
La detección depende de los valores que informe el kernel/controlador.
TRIM puede tardar varios segundos o minutos, con posible impacto temporal
en el rendimiento. La GUI muestra una barra animada y las fases 1/2 (TRIM)
y 2/2 (SMART), con tiempo transcurrido MM:SS. No se inventa el porcentaje
real de bloques procesados: fstrim no proporciona avance continuo.
Durante esta operación el menú principal no está disponible. Si se cierra
la ventana de progreso, el proceso de mantenimiento sigue hasta terminar.
Al finalizar se abre un informe de éxito o avisos, con fecha, duración,
resultado de TRIM y cantidad de espacio comunicada por fstrim (no representa
espacio recuperado ni nuevo espacio disponible), y el informe SMART.
La pantalla principal muestra el último mantenimiento registrado desde 1.1.
Un aviso SMART no anula un TRIM exitoso. No se altera el mantenimiento
automático silencioso: sus resultados se guardan en el historial.
Si TRIM no es compatible, se muestra un aviso y no se fuerza.
El código no modifica GRUB, initrd, fstab, kernel ni parámetros de guardado.

5. COMANDOS (como root)
  pp4mnk-ssd-care --status   # estado, ruta persistente y dependencias
  pp4mnk-ssd-care --gui      # interfaz YAD: mantenimiento, SMART, historial y ajustes
  pp4mnk-ssd-care --smart    # consultar SMART y registrar informe
  pp4mnk-ssd-care --trim     # TRIM manual en partición de Puppy + SMART
  pp4mnk-ssd-care --history  # leer historial
  pp4mnk-ssd-care --boot     # registrar arranque y comprobar calendario
  pp4mnk-ssd-care --help
Código de salida --trim/--boot: 0 éxito o no programado; 2 TRIM omitido/fallido o SMART con avisos/no disponible;
1 error de aplicación. --smart registra flags de salida de smartctl en informe.
El idioma elige por LANG inicialmente; puede fijar es/en desde Ajustes.

6. DESINSTALACIÓN
Desactive Automático en Ajustes y espere a que termine cualquier operación.
Desinstale pp4mnk-ssd-care desde Puppy Package Manager. Se eliminan los
archivos del PET, incluidos ambos lanzadores. Guarde la sesión si procede.
NO se desinstalan dependencias del sistema ni se borra el historial.
Para borrar el historial de esta instalación, tras desinstalar y comprobar
la ruta que mostraba --status, elimine exclusivamente su state.json y su
directorio identificador mediante el gestor de archivos. No borre /mnt/home.
Una operación ya iniciada no se cancela al desinstalar; espere a su término.

7. PRUEBAS Y LIMITACIONES
Realizadas en Linux de desarrollo
 - 15 pruebas unitarias: calendario/deduplicación, desactivación, lectura
   mountinfo, filtrado seguro, comando TRIM simulado, persistencia atómica,
   reintento tras fallo, flags SMART simulados, historial y validación.
 - sintaxis Python y scripts sh, comando --help, verificación del contenedor


================ ENGLISH ================

Upgrading from 1.0: wait until maintenance ends, then uninstall 1.0
in PPM before installing 1.1 to avoid duplicate package ownership. The
persistent boot counter, settings and history are retained. Do not delete
.pp4mnk-ssd-care.
Install the PET through Puppy Package Manager or ROX; save the installation
once in PUPMODE 13 or include it in your remaster. Launch from System menu
or run pp4mnk-ssd-care --gui. Requires Python 3.7+, YAD, util-linux fstrim
and smartmontools smartctl. These system dependencies are not bundled.
Install missing dependencies using the repositories for your specific Puppy.
No package manager commands are run by the installer.

A kernel boot ID deduplicates XFCE/Puppy Startup launches and desktop
restarts. The helper starts 20 seconds after desktop launch. Every 20
recorded boots by default, TRIM is attempted on the Puppy backing partition,
and SMART attributes of directly attached fixed SSDs are retrieved.
Settings allow 1–365 boots, disabling automation, and EN/ES language.
Manual successful TRIM resets the trim interval; a standalone SMART query
does not. The manual GUI displays an animated activity bar, actual stages
(TRIM and SMART), an elapsed timer, and a final success/warnings report.
The report includes the amount reported by fstrim, which is not the same
as newly freed space. Closing progress does not cancel disk operations.
The main screen shows the last maintenance recorded by version 1.1.
Scheduled maintenance remains silent and logged. Failed TRIM is logged and retried on a subsequent boot.
Boots without a running helper, or ending before startup delay, are not
counted. No desktop required for manual --boot.

Persistent JSON is stored on the actual mounted Puppy home device:
 /mnt/home/.pp4mnk-ssd-care/<installation-id>/state.json
or the equivalent real path. State is written atomically and fsync'd outside
the savefile. Root-owned non-world/group-writable directories are required;
ext4 is recommended. A frugal installation path identifies history; savefiles
sharing that path share the history. No automatic mounting, RAM fallback or
silent reset of invalid JSON. A pfix=ram boot can only run the helper if the
app is available (e.g. remastered into the base SFS) and home is mounted.

Safety: TRIM is restricted to the Puppy home filesystem, and only on direct
fixed SATA/SCSI/NVMe SSDs that report discard capability, nonrotational
media, writable ext4/XFS/F2FS and an intact mount identity. USB, rotating
disks, RAID, device-mapper, loop, overlay and unsupported filesystem types
are excluded. No all-disks trim, fsck, firmware changes or destructive
operations. SMART reads identity/health/attributes (-i -H -A) only, not a
long self-test. A healthy SMART result cannot guarantee future reliability.
Reports may contain drive serial numbers; they stay local. Keep backups.
See Spanish section for full commands and test status.

Uninstall using Puppy Package Manager after disabling automatic maintenance
and allowing any running operation to finish. Installed launchers and program
are removed. Dependencies and user history are retained. Before removing
history manually, verify the exact state path with --status. No bootloader,
initrd or system configuration is modified.

TEST STATUS: 15 automated unit tests passed 

Reference documentation:
https://bkhome.org/archive/puppylinux/development/createpet.htm
https://man7.org/linux/man-pages/man8/fstrim.8.html
https://www.smartmontools.org/


================ ANEXO / APPENDIX: TEST REPORT ================

PP4MNK SSD Care 1.1 — validation / validación
2026-12-18
15 tests passed (mocked disk operations, no actual TRIM/SMART).
- Original scheduling, eligibility, state storage and SMART bitmask tests.
- 1.0 state migration, stages, elapsed time, success summary and TRIM amount.
- SMART warning after successful TRIM: interval reset only by TRIM success.
- Missing SMART dependency is reported as warning.
- Early close of simulated progress display does not fail maintenance.
Python syntax, --help, shell syntax, PET MD5 trailer, layout, executable mode
and metadata checked.

