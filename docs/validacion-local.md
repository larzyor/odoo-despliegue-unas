# Verificación local del despliegue y del plugin

**Integrante:** Alvarado Ichpas, Benny Joshua
**Fecha:** 06/12/2026
**Commit base del repositorio:** `9269a77` (rama `main`)
**Objetivo:** repetir el despliegue del proyecto en una PC distinta a la del equipo y comprobar que
la base peruana, el plugin `l10n_pe_edi_unas` y sus pruebas funcionan tal como documenta el repo.

## Entorno

| Componente | Versión |
|---|---|
| Sistema operativo | Windows 11 Home Single Language 10.0.26300 |
| Docker | 29.8.2 (Docker Desktop con WSL 2) |
| Docker Compose | v5.6.0 |
| Odoo | imagen `odoo:18.0-20261124` (fijada en `.env`) |
| PostgreSQL | imagen `postgres:16.16`, clúster UTF-8 |
| Addon de terceros | submódulo fijado en `d9318da` (rama 18.0 de `l10n_pe_accounting_pro`) |

## Pasos ejecutados

```powershell
cd odoo-despliegue-unas
git submodule update --init --recursive   # addon SUNAT de terceros (115 archivos)
Copy-Item .env.example .env               # claves propias de 24 caracteres (no se versionan)
docker compose up -d                      # primera vez: base peruana + plugin (unos 3 min)
```

## Resultados

### Despliegue

```
NAME                          IMAGE                STATUS                   PORTS
odoo-despliegue-unas-db-1     postgres:16.16       Up (healthy)             5432/tcp
odoo-despliegue-unas-odoo-1   odoo:18.0-20261124   Up                       127.0.0.1:8070->8069/tcp
```

- Odoo respondió HTTP 200 en `http://127.0.0.1:8070/web/login` **a los ~2,3 minutos** del arranque.
- El entrypoint creó la base `odoo_docker`, configuró la **localización Perú** (PCGE, PEN, IGV 18 %,
  `es_PE`) e instaló el plugin; desinstaló `partner_autocomplete`.

### Base de datos

| Comprobación | Resultado |
|---|---|
| Encoding | `odoo_docker` UTF8 (collation C, ctype C.UTF-8) |
| Empresa | `Mi Empresa SAC`, `chart_template = pe`, moneda PEN |
| País | `PE` disponible como Perú |

### Módulos instalados

| Módulo | Versión | Estado |
|---|---|---|
| `l10n_pe_edi_unas` (plugin del equipo) | 18.0.1.0.0 | installed |
| `pe_edi_sunat` (terceros) | 18.0.1.0.0 | installed |
| `l10n_pe_accounting_pro` (terceros) | 18.0.2.0.0 | installed |
| `l10n_pe` | 18.0.3.0 | installed |
| `sale` / `account` | 18.0.1.2 / 18.0.1.3 | installed |

### Pruebas automáticas del plugin

```bash
bash scripts/probar_plugin.sh
```

```
odoo.tests.result: 0 failed, 0 error(s) of 23 tests when loading database 'prueba_plugin_unas'
```

- 23 pruebas, **0 fallidas y 0 errores**, en 551 s, sobre una base temporal que el script crea y borra.
- Salida por consola de Odoo (resumen): `23 post-tests in 551.41s`.

### Validación de un comprobante emitido con el plugin

```bash
docker compose exec -T odoo python3 /mnt/scripts/validar_comprobante.py - < \
  docs/evidencia-plugin/sunat-beta/lote3/01-gravada-contado_F010-00000001.xml
```

```
Comprobante:       F010-00000001 (tipo 01)
Emisor -> cliente: 20600695771 -> 20123456786
Emisión:           2026-12-04 15:21:00
Tipo de operación: 0101
Total:             PEN 330.40
Forma de pago:     Contado
Hash (Digest):     243qQnWXv6MKS26BrCjmIRnfKEjVSGFUltmM+D3duEA=

[OK] Codificación  ASCII con cabecera ISO-8859-1
[OK] XSD UBL 2.1   válido contra UBL-Invoice-2.1.xsd
[OK] Firma XMLDSig SignatureValue y DigestValue correctos (certificado: CN=PRUEBA SUNAT BETA)
```

## Capturas

| Archivo | Contenido |
|---|---|
| [`capturas/validacion-local/01-facturas.png`](capturas/validacion-local/01-facturas.png) | Módulo Facturas del Odoo levantado en esta PC |
| [`capturas/validacion-local/02-nueva-factura.png`](capturas/validacion-local/02-nueva-factura.png) | Formulario de factura de cliente |
| [`capturas/validacion-local/03-pestana-plugin.png`](capturas/validacion-local/03-pestana-plugin.png) | Pestaña **«Perú - Contabilidad Pro»** del plugin (percepción de IGV) |

## Observaciones

- Sin `git submodule update --init` el addon de terceros queda en una carpeta vacía y el plugin no
  instala; el propio `iniciar.sh` avisa de ello.
- `.env` requiere tres claves de 12+ caracteres y distintas de las de ejemplo; no se versiona.
- El despliegue publica solo `127.0.0.1:8070` (también en IPv6), no queda expuesto a la red local.
- `docker compose down -v` borra las bases: para apagar sin perder datos, `docker compose stop`.
- Todo se ejecutó en una PC distinta a la del compañero que documentó el despliegue, lo que confirma
  que el repositorio es reproducible fuera del equipo original.

## Conclusión

El despliegue del Parcial 3 y el plugin del Parcial 4 se pueden reproducir en una PC limpia
(Windows + Docker) sin pasos manuales fuera de `.env` y el submódulo. La base queda peruana, el
plugin y los addons de terceros se instalan, las 23 pruebas pasan y un comprobante real del lote 3
supera las validaciones de codificación, XSD y firma.
