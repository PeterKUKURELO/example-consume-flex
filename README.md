# Bitel VFF Ejemplo

Demo de integración de FlexPaymentForms con:
- Opciones de pago (normal, pop up, expandido).
- Selector de métodos de pago habilitados.
- Respuestas visibles en pantalla (response + payload + consulta API).
- Estilos Bitel + layout responsive.

## Requisitos
- Navegador moderno (Chrome/Edge/Firefox).
- Conexión a Internet (usa endpoints de Alignet y librerías remotas).

## Cómo usar
1. Abrir `Bitel_VFF_Ejemplo.html` en el navegador.
2. Elegir una opción de pago:
   - **Formulario normal**: se carga en la misma página.
   - **Pop up**: se abre modal con el formulario.
   - **Formulario expandido**: ocupa toda la pantalla.
3. (Opcional) Marcar métodos de pago a habilitar.
4. Completar el flujo de pago.
5. Ver la respuesta:
   - **Ver respuesta**: respuesta de la transacción.
   - **Ver payload**: payload enviado.
   - **Consultar charge**: consulta el endpoint de charges con `merchant_code`, `merchant_operation_number` y `transaction_id`.

## Notas importantes
- El token y el nonce se obtienen en tiempo real desde `auth.wip.alignet.io`.
- La consulta de charge usa el header `ALG-API-VERSION`.
- La respuesta se muestra en pantalla y se puede expandir/contraer.
- El “Bienvenido” inicial cambia a “Cargando pasarela…” cuando se inicia la carga.

## Archivos
- `Bitel_VFF_Ejemplo.html`: demo principal.

## Personalización rápida
- Cambia colores y sombras en `:root` y en los bloques de estilos.
- Ajusta el ancho del popup en `.modal-content`.
- Ajusta el texto de bienvenida en `#loading` y `#loadingModal`.
