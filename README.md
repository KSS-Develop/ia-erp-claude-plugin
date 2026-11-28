# IA ERP para Claude

Plugin oficial de [IA ERP](https://ia-erp.cl) para Claude (operado por Ex-Volt, LLC). Conecta la facturación electrónica ante el SII y la gestión empresarial en Chile directamente desde Claude.

## Qué permite hacer

- Consultar ventas, clientes, folios disponibles y facturas de proveedores.
- Preparar borradores de facturas electrónicas, boletas, cotizaciones, notas de crédito y guías de despacho.
- Revisar el borrador completo y emitir ante el SII únicamente con confirmación explícita del usuario.
- Operar múltiples empresas con permisos por persona.

## Requisitos y suscripción

Instalar este plugin es gratuito, pero **operar IA ERP requiere una cuenta autenticada (OAuth 2.0) y una suscripción activa en IA ERP**. Para contratar o activar tu empresa, escribe a `cloud@ia-erp.cl` o visita [ia-erp.cl](https://ia-erp.cl).

## Instalación

En Claude, agrégalo desde el directorio de plugins. En Claude Code:

```bash
/plugin install ia-erp --marketplace KSS-Develop/ia-erp-claude-plugin
```

## Qué contiene

- `.mcp.json`: puntero al conector remoto `https://mcp.ia-erp.cl/mcp/facturacion` (Model Context Protocol sobre HTTPS con OAuth 2.0 + PKCE).
- `skills/facturar-con-ia-erp`: instrucciones generales de flujo (contexto multiempresa, borrador previo y confirmación antes de emitir).

Este paquete no ejecuta código local en tu equipo ni incluye el software propietario de IA ERP.

## Privacidad y soporte

- Política de privacidad: https://ia-erp.cl/legal/privacidad
- Términos del servicio: https://ia-erp.cl/legal/terminos
- Soporte: `cloud@ia-erp.cl` · https://ia-erp.cl/legal/
