[README.md](https://github.com/user-attachments/files/36117689/README.md)
# ☕ CLIENTE FIEL

> Cada compra suma, cada visita tiene recompensa.

Aplicación web de gestión de clientes y fidelización (CRM) para una cafetería en Huánuco, Perú. Registra clientes, productos y compras, acumula puntos (1 punto por cada S/ 10), gestiona canjes, historial y reportes.

## Módulos
Dashboard · Clientes · Productos · Compras y ventas · Puntos y fidelización · Recompensas · Historial · Reportes · Configuración

## Cómo publicarla en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `cliente-fiel`).
2. Sube los archivos `index.html` y `README.md` (botón **Add file → Upload files**).
3. Ve a **Settings → Pages**.
4. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Espera 1–2 minutos. Tu app estará en `https://TU-USUARIO.github.io/cliente-fiel/`.

## Cómo usarla en tu computadora
Descarga `index.html` y ábrelo con doble clic en tu navegador. No requiere instalación.

## Almacenamiento
Los datos se guardan en el navegador (localStorage). No es una base de datos centralizada: no se sincroniza entre dispositivos ni usuarios, y borrar los datos del navegador elimina la información. Usa **Configuración → Exportar copia JSON** para respaldar.

## Política de puntos
`puntos = parte entera de (importe / 10)`. El importe sobrante se conserva como saldo acumulable para la siguiente compra.

## Recompensas iniciales
- Café gratis: 10 puntos
- Descuento de S/ 10: 20 puntos
- Producto especial: 30 puntos

## Datos de demostración
Al abrir la app por primera vez se cargan datos de ejemplo. Para empezar con datos reales usa **Configuración → Empezar con datos reales (vaciar)**.

## Tecnología
HTML, CSS y JavaScript puro en un solo archivo. Sin dependencias externas.
