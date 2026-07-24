```text
 .--..--..--..--..--..--..--..--..--..--..--. 
/ .. \.. \.. \.. \.. \.. \.. \.. \.. \.. \.. \
\ \ /\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ \ / /
 \/ /`--'`--'`--'`--'`--'`--'`--'`--'`--'\/ / 
 / /\                                    / /\ 
/ /\ \  .d8b.  db      d88888b  .d8b.   / /\ \
\ \/ / d8' `8b 88      88'     d8' `8b  \ \/ /
 \/ /  88ooo88 88      88ooo   88ooo88   \/ /   ATXPK v1.2.0
 / /\  88~~~88 88      88~~~   88~~~88   / /\ 
/ /\ \ 88   88 88booo. 88      88   88  / /\ \
\ \/ / YP   YP Y88888P YP      YP   YP  \ \/ /
 \/ /                                    \/ / 
 / /\.--..--..--..--..--..--..--..--..--./ /\ 
/ /\ \.. \.. \.. \.. \.. \.. \.. \.. \.. \/\ \
\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `'\ `' /
 `--'`--'`--'`--'`--'`--'`--'`--'`--'`--'`--' 
```

# atxpk — Alfa ACHM TX Power Keeper

**For English, click [here](https://github.com/KiMiGuel/ALFA-TXPower-Keeper/blob/main/README.md).**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Platform: Linux](https://img.shields.io/badge/platform-linux-lightgrey.svg)](https://www.kernel.org/)
[![Version](https://img.shields.io/badge/version-v1.2.0-blue.svg)](#)
[![GitHub stars](https://img.shields.io/github/stars/KiMiGuel/ALFA-TXPower-Keeper?style=social)](https://github.com/KiMiGuel/ALFA-TXPower-Keeper/stargazers)

Una utilidad sencilla en Python para entender y gestionar las lecturas de TX power del adaptador WiFi Alfa ACHM (MT7610U) en Linux.

## Qué Hace Este Script

`atxpk` te ayuda a:

- Consultar el TX power actual y el estado del adaptador Alfa ACHM.
- Aplicar un parche EEPROM para mantener el adaptador en el TX power objetivo.
- Usar un bucle de respaldo con `iw` cuando el parche EEPROM no puede verificarse.
- Instalar un servicio systemd para que la corrección se aplique automáticamente al conectar el adaptador.
- Entender por qué las lecturas de TX power de `iw dev` se comportan como lo hacen.

## El «Misterio de los 7 dBm» — Explicado

Si has visto tu Alfa mostrar `txpower 7.00 dBm` y entraste en pánico, esto es lo que aprendimos tras probar en tres plataformas:

### Plataformas Probadas

| Plataforma | Dispositivo | Arquitectura |
|------------|-------------|--------------|
| Kali 3 | MacBook USB boot | x86_64 |
| Kali 2 | Raspberry Pi 4 | ARM64 |
| Kali 1 | Raspberry Pi 3B+ | ARM |

### Hallazgo Clave

**El TX power de `iw dev` NO es una medición en vivo.** Es un **valor de calibración de la EEPROM del adaptador**, específico de cada canal/banda de frecuencia. NO cambia con los ajustes del regulatory domain.

### Lo Que Encontramos

| Canal | Banda | TX Power (todas las plataformas) |
|-------|-------|----------------------------------|
| 1, 6 | 2.4 GHz | ~4 dBm |
| 11 | 2.4 GHz | ~5 dBm |
| 36, 149 | 5 GHz | ~17 dBm |
| 165 | 5 GHz | ~19 dBm |

### El «Bug» de los 7 dBm

**7 dBm es solo un valor de relleno (placeholder).** Cuando la interfaz está en **managed mode** sin un canal activo configurado, `iw dev` muestra 7 dBm como valor por defecto. Ese NO es tu TX power real.

**Para ver los valores reales de TX power:**

1. Pon la interfaz en monitor mode
2. Fija un canal específico
3. Consulta `iw dev` de nuevo

```bash
sudo airmon-ng check kill
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set channel 149
sudo iw dev wlan0 info
```

### Regulatory Domain

`iw reg set` puede o no aplicarse al PHY de tu adaptador dependiendo de tu kernel/driver. Pero **NO afecta la lectura de txpower de `iw dev`** — esa proviene de la propia tabla de calibración del adaptador, sin importar lo que muestre `iw reg get`.

## Por Qué Importa

- **No confíes en 7 dBm en managed mode** — no significa nada.
- **No entres en pánico si el reg domain muestra «99» o «UNSET»** — el adaptador sigue funcionando a su potencia calibrada.
- **Monitor mode + canal fijado = números reales**.
- Tu potencia de transmisión real la determina el firmware del adaptador, no lo que muestra `iw`.

## Instalación

Clona el repositorio e instala el servicio systemd:

```bash
git clone https://github.com/KiMiGuel/ALFA-TXPower-Keeper
cd ~/atxpk
sudo ./atxpk install
```

Esto hará lo siguiente:

- Copiar el keeper a `/opt/atxpk/`
- Crear `/usr/local/sbin/atxpk`
- Instalar el servicio systemd `atxpk.service`
- Instalar la regla udev `99-atxpk.rules`
- Iniciar y habilitar el servicio

Consultar el estado:

```bash
sudo systemctl status atxpk
sudo journalctl -u atxpk -f
```

## Uso

Ejecuta sin argumentos para abrir el menú interactivo:

```bash
sudo ./atxpk
```

Opciones del menú:

1. **Fix Now** — detecta el Alfa y aplica el parche EEPROM / el respaldo con iw.
2. **Monitor & Patch** — cambia a monitor mode en el canal 149 y luego aplica la corrección (la lectura de TX power más fiable).
3. **Fix iw reg** — configura el regulatory domain en BO y lo verifica.
4. **Install Service** — instala el servicio systemd y las reglas udev.
5. **Uninstall Service** — elimina el servicio systemd y las reglas udev.
6. **Check Status** — muestra la presencia del adaptador, phy, interfaz, MAC permanente y TX power.
7. **Exit** — salir.

### Comandos manuales

```bash
# Show adapter state
sudo ./atxpk status

# Run a single patch/verify cycle
sudo ./atxpk oneshot

# Run continuously in the foreground
sudo ./atxpk daemon

# Interactive fix mode (connect USB)
sudo ./atxpk fix

# Verbose output
sudo ./atxpk -v daemon
sudo ./atxpk oneshot -v
```

### Opciones de línea de comandos

| Opción | Por defecto | Descripción |
|--------|-------------|-------------|
| -i, --interface | auto-discover | Nombre de interfaz opcional para el respaldo con iw |
| -t, --target-dbm | 20 | TX power objetivo en dBm |
| --interval | 3 | Intervalo de comprobación del daemon en segundos |
| --eeprom-offset | 0x52 | Offset de EEPROM a parchear |
| --eeprom-value | 0x1e | Valor EEPROM a escribir |
| --max-retries | 30 | Reintentos al esperar el adaptador/phy |

## Desinstalación

```bash
sudo ./atxpk uninstall
```

Esto detiene el servicio, elimina la integración systemd/udev y borra
`/opt/atxpk` y `/usr/local/sbin/atxpk`.

## Cómo funciona

1. Al arrancar (o cuando el daemon despierta), enumera los dispositivos USB con
   `idVendor=0e8d`, `idProduct=7610`.
2. Para cada `phy*` en `/sys/class/ieee80211/`, resuelve el enlace simbólico
   `device` y comprueba si pertenece al dispositivo USB encontrado.
3. Monta debugfs si es necesario.
4. Intenta escribir `0x1e` en el offset `0x52` del nodo EEPROM descubierto.
5. Lee el byte de vuelta. Si es igual a `0x1e`, el parche queda verificado.
6. En los modos interactivos, cambia la interfaz a monitor mode, fija el canal 149 y lee el TX power real.
7. Si no se alcanza el TX power objetivo, entra en el bucle de respaldo con `iw`.
8. Si el adaptador desaparece, reinicia el estado y espera la reconexión.

## Notas importantes

- El nodo EEPROM de debugfs puede aparecer con modo `0400` (solo lectura). La
  herramienta intenta la escritura directamente, porque muchos kernels aún
  permiten a root escribir en él mediante `dd`.
- El respaldo `iw set txpower` es un workaround de mejor esfuerzo. El driver
  `mt76x0u` vincula el TX power a los valores de la EEPROM, así que `iw` puede
  ser ignorado dependiendo de la versión del kernel y del estado del driver.
- Una corrección completa requiere parchear el propio driver del kernel; esta
  herramienta es un workaround en espacio de usuario.

## Solución de problemas

**El servicio no arranca:**

```bash
sudo journalctl -u atxpk -n 50
```

**No se detecta el adaptador:**

- Confirma que el adaptador está conectado.
- Comprueba `lsusb | grep 0e8d:7610`.

**El parche EEPROM falla:**

- Algunos kernels bloquean fuertemente el nodo EEPROM de debugfs. La herramienta
  recurrirá automáticamente al bucle de `iw`.

**Nombre de interfaz incorrecto o ausente:**

- La herramienta autodetecta la interfaz a partir del `phyX` correspondiente. Si
  eso falla, pasa `-i <interface>` o configúralo en la línea `ExecStart`
  del servicio systemd.
- Si no se encuentra ninguna interfaz, el parcheo EEPROM se ejecuta igualmente,
  pero el respaldo con `iw` y la verificación de TX power se omiten.

## Dependencias

- `iw` (wireless tools)
- `airmon-ng` (suite aircrack-ng) — para diagnósticos en monitor mode
- Python 3.7+
- systemd — para la integración de servicio/udev

## Créditos

Pruebas y validación realizadas en MacBook USB boot, Raspberry Pi 4 y Raspberry Pi 3B+ ejecutando Kali Linux. Gracias a la comunidad morrownr/8812au-8821au-linux-wireless-drivers por la orientación en el diagnóstico.

---

*Nota: Este script tiene fines educativos y de diagnóstico. Cumple siempre con la normativa local sobre radiofrecuencia.*
