# Laboratorio de pedidos (o2c-integration-lab)

> **BORRADOR** para revisión de la Nene (KAN-6). El diagrama es una propuesta inicial: la versión final la diseña ella.

## Qué es este proyecto

Es un laboratorio de práctica. Imita lo que hace una distribuidora de materiales de construcción cuando un cliente le hace un pedido: lo recibe, lo revisa, lo traduce al formato de su sistema, lo guarda y avisa a quien corresponde. Si algo sale mal, lo deja anotado para corregirlo.

Es un proyecto de aprendizaje. No usa datos de ninguna empresa real ni un sistema de SAP real: todo es simulado.

## El recorrido de un pedido

1. **Entra el pedido.** Llega por un canal, por ejemplo una página web o una aplicación.
2. **Se revisa.** Se comprueba que esté completo y bien escrito: nombre del cliente, productos, cantidades.
3. **Se traduce.** Cada sistema habla un idioma distinto. Aquí el pedido se convierte al formato que entiende el sistema de la empresa.
4. **Se guarda.** El pedido queda registrado en el sistema de la empresa (en este laboratorio, un sistema simulado).
5. **Se avisa.** El sistema notifica a las áreas que lo necesitan, por ejemplo la que revisa el crédito del cliente.
6. **Si algo falla, queda anotado.** Los pedidos con error van a una lista aparte, con el motivo, para corregirlos y volver a enviarlos.

**Un ejemplo de otro mundo:** un cliente pide una cita por WhatsApp, la recepción confirma que hay espacio, la anota en la agenda y avisa al tatuador. Si la cita no se puede anotar, queda en una lista para llamar al cliente.

![Recorrido de un pedido: entra, se revisa, se traduce, se guarda y se avisa. Si algo falla, queda anotado en la lista de errores, se corrige y se vuelve a enviar.](docs/diagrama-pedido.png)

*Propuesta v0.1. La Nene diseña la versión final.*

## Cómo está organizado

| Carpeta | Para qué sirve |
|---|---|
| `simulator-s4` | El sistema de la empresa, simulado (el "SAP de mentira") |
| `integration` | Los pasos que mueven el pedido de un lado a otro |
| `contracts` | Los acuerdos sobre cómo debe verse un pedido |
| `docs` | Documentos y dibujos |
| `tests` | Las pruebas que comprueban que todo funciona |

## En qué estado está

Recién empezado (diciembre de 2026). Existe la estructura y la base del sistema simulado. Todavía no procesa pedidos. Las etapas siguientes están en el plan técnico en inglés (`README.md`).

## Cómo ponerlo en marcha

Pendiente. Se completará cuando el sistema simulado funcione.

## Palabras que aparecen en este proyecto

| Palabra | Qué significa |
|---|---|
| **SAP** | Un programa que las empresas grandes usan para manejar ventas, compras e inventario |
| **S/4HANA** | La versión actual de SAP |
| **Simulador** | Un programa que imita a otro para poder practicar sin riesgo |
| **README** | Este documento: la página de entrada de un proyecto |
| **Repositorio** | La carpeta del proyecto guardada en GitHub, con todo su historial |
