# ICE-360 · Hackatón Innóvate Grupo EPM 2026

## Estructura
```
run.py  config.toml  app.py (Streamlit)  servidor.py + index.html (app web)  generar_fichas.py
verificar_entradas.py  verificar.py  requirements.txt  requirements-lock.txt  ICE_notebook_v2.ipynb
ice360/   __init__, config (reconstruido), pipeline, salida, segmentos, entregables
salidas/  resultados ya generados + salidas/entregables/ (Excel y PDF de fichas)
datos-reto/   <- NO incluida: poner aquí los 6 CSV de EPM (ver manifiesto.json)
```

## Qué funciona hoy (sin las bases crudas)
```
pip install -r requirements.txt
python generar_fichas.py      # Excel + PDF de 22 fichas desde salidas/ice_real.json
streamlit run app.py          # dashboard interactivo
```

## Verificar las bases
```
python verificar_entradas.py --datos datos-reto   # compara los sha256 con salidas/manifiesto.json
```
Las 6 bases entregadas por el equipo (consumos, cuentas, dias_mora, facturas, fecha_pago, portafolio) coinciden con el manifiesto.

## Dos formas de ver el dashboard
```
streamlit run app.py        # dashboard Streamlit
python servidor.py          # app web + API en http://localhost:8000 (solo biblioteca estándar)
python verificar.py         # compara salidas con la referencia (hoy: diferencia máxima del ICE = 0.0000)
```

## Versiones
Las salidas en `salidas/` son de la v2.1.0. `manifiesto_referencia.json` y `referencia_ice_por_hogar.csv` vienen de la v2.0.0: el ICE por hogar es idéntico entre ambas.
`ICE_notebook_real.ipynb` (si se incluye) es una versión anterior autónoma: reproduce el WAPE (33,7 %) pero no el ICE exacto.

## Qué sigue faltando (NO reconstruido a propósito)
`ice360/datos.py`, `modelo.py`, `indice.py`, `productos.py`, `reentrenamiento.py`, `figuras.py` (el notebook también lo importa) y la carpeta `datos-reto/`
(`consumos.csv, cuentas.csv, dias_mora.csv, facturas.csv, fecha_pago.csv, portafolio.csv`).
Son el núcleo analítico: reescribirlos sin las bases cambiaría las cifras reportadas. Copia los originales
a `ice360/` y las bases a `datos-reto/`; luego `python run.py` debe reproducir las métricas
(verifica con los hashes de `salidas/manifiesto.json`; el sha256 de la configuración ya coincide).

## Notas
- `ice360/config.py` es una reconstrucción: `hash_config` reproduce el hash original; `rng` (semilla + k) es una convención inferida.
- Los datos reservados de EPM no deben subirse a servicios externos sin aprobación expresa (términos, sección 13).
