# localscan4me

Herramienta Bash para **auditoría básica de red local doméstica** (solo redes propias o autorizadas).

Está pensada para usuarios de entrada: descubre dispositivos en tu red, identifica el router y otros equipos, revisa servicios expuestos y muestra hallazgos en lenguaje simple.

## Qué hace

- Detecta interfaz, subred y puerta de enlace (gateway).
- Descubre hosts activos en la red local con `arp-scan`.
- Permite seleccionar dispositivos con menús `fzf`.
- Ejecuta auditorías con `nmap` mediante perfiles prácticos:
  - Identificación rápida del dispositivo
  - Chequeo rápido de seguridad (recomendado)
  - Servicios expuestos (puertos y versiones)
  - Auditoría de router/gateway
  - Revisión TLS/SSL
  - Auditoría completa (más lenta, no destructiva)
- Genera un **resumen para usuario** (ALTO/MEDIO/BAJO/INFO) con:
  - qué se encontró
  - por qué importa
  - qué hacer
- Permite guardar el informe en el Escritorio (`.txt` y opcionalmente `.md`).

## Requisitos

Herramientas necesarias:

- `bash`
- `nmap`
- `arp-scan`
- `fzf`
- `ip` (`iproute2`)
- utilidades básicas: `awk`, `sed`, `grep`, `mktemp`

El script puede ofrecer instalar dependencias faltantes (apt/dnf/pacman/zypper) si detecta el gestor.

## Uso

```bash
chmod +x lscan4me
sudo ./lscan4me
```

Opciones:

```bash
sudo ./lscan4me --help
sudo ./lscan4me --version
```

## Flujo principal (menú fzf)

1. Escanear/redescubrir dispositivos en la red.
2. Elegir **Chequeo rápido recomendado** o **Auditar mi router**.
3. Revisar el resumen en lenguaje simple.
4. Guardar el informe si lo necesitas.

## Notas de seguridad

- Usa esta herramienta **solo en redes propias o con autorización explícita**.
- Las comprobaciones están orientadas a auditoría defensiva y son **no destructivas**.
- No sustituye una auditoría profesional.

## Salida

Los reportes se guardan en el Escritorio del usuario real (cuando es posible), por ejemplo:

- `lscan4me_192.168.1.1_YYYYMMDD_HHMM.txt`
- `lscan4me_192.168.1.1_YYYYMMDD_HHMM.md` (opcional)
