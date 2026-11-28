---
name: facturar-con-ia-erp
description: Usa IA ERP desde Claude para consultar ventas, folios y documentos, y preparar borradores de facturación electrónica SII en Chile con confirmación explícita.
---

# Uso de IA ERP en Claude

1. **Identifica la empresa activa:** Antes de consultar o preparar documentos, verifica las empresas autorizadas para la cuenta conectada (soporte multiempresa con permisos por usuario).
2. **Borrador obligatorio antes de emitir:** Para facturas, boletas, cotizaciones, notas de crédito o guías de despacho, genera siempre un borrador completo y muestra al usuario receptor (RUT y razón social), detalle, neto, IVA y total exactos.
3. **Confirmación explícita:** Nunca emitas un documento ante el SII ni ejecutes una acción irreversible sin la confirmación expresa del usuario sobre el borrador mostrado.
4. **Sin datos inventados:** No inventes folios, montos, RUTs ni estados. Si el usuario no tiene suscripción activa o permisos sobre la empresa solicitada, indícalo claramente y dirige a `cloud@ia-erp.cl` o `https://ia-erp.cl`.
