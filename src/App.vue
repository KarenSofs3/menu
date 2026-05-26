<template>
  <div class="contenedor">
    <div class="barra">
      <div class="navegacion">
        <a href="#">Inicio</a>
        <a href="#">Menú</a>
        <a href="#">Pages</a>
      </div>
      <div class="info-derecha">
        <div class="horario">
          <span class="etiqueta">Lunes – Sábado</span>
          <span class="valor">12:00 – 21:00</span>
        </div>
        <button class="telefono" @click="abrirModalAgregarProducto">+ AGREGAR PRODUCTO</button>
      </div>
    </div>

    <header>
      <div class="hero">
        <h1>BURGUERSAURIO</h1>
        <p class="subtitulo">La mejor comida rápida de la ciudad</p>
      </div>
    </header>

    <!-- Barra MENU + botón carrito -->
    <div class="me">
      <div class="h2">MENU</div>
      <button class="b-listado" @click="abrirCarrito">
        🛒
        <span class="cant-listado" v-if="carrito.length > 0">{{ totalItems }}</span>
      </button>
    </div>

    <!-- Filtros -->
    <div class="opcion">
      <button class="btn" :class="{ activo: categoriaActiva === 'Todos' }" @click="filtrar('Todos')">Todo</button>
      <button class="btn" :class="{ activo: categoriaActiva === 'Hamburguesas' }"
        @click="filtrar('Hamburguesas')">Hamburguesas</button>
      <button class="btn" :class="{ activo: categoriaActiva === 'Perros Calientes' }"
        @click="filtrar('Perros Calientes')">Perros Calientes</button>
      <button class="btn" :class="{ activo: categoriaActiva === 'Salchipapas' }"
        @click="filtrar('Salchipapas')">Salchipapas</button>
      <button class="btn" :class="{ activo: categoriaActiva === 'Mazorcadas' }"
        @click="filtrar('Mazorcadas')">Mazorcadas</button>
      <button class="btn" :class="{ activo: categoriaActiva === 'Bebidas' }"
        @click="filtrar('Bebidas')">Bebidas</button>
    </div>

    <!-- Cards -->
    <div>
      <div class="contenedor-comidas">
        <div class="card" v-for="(item) in productosFiltrados" :key="item.id">
          <div class="card-img-wrap">
            <img :src="item.imagen" :alt="item.nombre" onerror="this.parentElement.style.background='#222'" />
            <span class="price-badge">${{ item.precio.toLocaleString() }}</span>
          </div>
          <div class="card-body">
            <p class="card-title">{{ item.nombre }}</p>
            <p class="card-desc">{{ item.descripcion }}</p>
            <div class="stock-badge-wrap">
              <div class="stock-badge">
                <span class="stock-dot" :class="{ 'stock-agotado': item.stock === 0 }"></span>
                <span :class="{ 'texto-agotado': item.stock === 0 }">
                  {{ item.stock === 0 ? 'Agotado' : item.stock + ' en stock' }}
                </span>
              </div>
              <button class="edit-stock-btn" @click="abrirModalStock(item)" title="Editar stock">➕</button>
            </div>
            <!-- Solo el botón agregar, sin qty-control -->
            <div class="card-footer">
              <button class="add-btn-full" @click="agregarAlCarrito(item)" :disabled="item.stock === 0"
                title="Agregar al carrito">
                {{ item.stock === 0 ? 'Agotado' : '+ Agregar al carrito' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ── MODAL CARRITO ── -->
    <div class="modal-overlay" v-if="modalAbierto" @click.self="cerrarCarrito">
      <div class="modal">
        <div class="modal-header">
          <h2>🛒 Pedido</h2>
          <button class="cerrar-btn" @click="cerrarCarrito">✕</button>
        </div>
        <div class="carrito-vacio" v-if="carrito.length === 0">
          <p>No hay productos agregados aún.</p>
        </div>
        <div class="modal-body" v-else>
          <div class="carrito-item" v-for="(c) in carrito" :key="c.id">
            <img :src="c.imagen" :alt="c.nombre" class="carrito-img" />
            <div class="carrito-info">
              <span class="carrito-nombre">{{ c.nombre }}</span>
              <span class="carrito-sub">${{ c.precio.toLocaleString() }} × {{ c.cantidad }}</span>
            </div>
            <div class="carrito-acciones">
              <button class="qty-btn" @click="quitarDelCarrito(c)">−</button>
              <span class="qty-num">{{ c.cantidad }}</span>
              <button class="qty-btn" @click="sumarEnCarrito(c)" :disabled="c.cantidad >= obtenerStock(c.id)"
                :style="c.cantidad >= obtenerStock(c.id) ? 'opacity:0.3; cursor:not-allowed' : ''">+</button>
              <button class="eliminar-btn" @click="eliminarDelCarrito(c)">🗑</button>
            </div>
            <span class="carrito-total">${{ (c.precio * c.cantidad).toLocaleString() }}</span>
          </div>
        </div>
        <div class="modal-footer" v-if="carrito.length > 0">
          <div class="total-linea">
            <span>Total</span>
            <span class="total-precio">${{ totalPrecio.toLocaleString() }}</span>
          </div>
          <button class="finalizar-btn" @click="finalizarCompra">Finalizar compra</button>
        </div>
      </div>
    </div>

    <!-- ── MODAL FACTURA ── -->
    <div class="modal-overlay" v-if="modalConfirmacion" @click.self="modalConfirmacion = false">
      <div class="modal modal-factura">
        <div class="modal-header">
          <h2>✅ ¡Compra Exitosa!</h2>
          <button class="cerrar-btn" @click="modalConfirmacion = false">✕</button>
        </div>
        <div class="factura-preview" id="factura-contenido">
          <div class="factura-header">
            <div class="factura-logo">BURGUERSAURIO</div>
            <div class="factura-meta">
              <span class="factura-num">Factura #{{ facturaActual.numero }}</span>
              <span class="factura-fecha">{{ facturaActual.fecha }}</span>
            </div>
          </div>
          <div class="factura-divider"></div>
          <table class="factura-tabla">
            <thead>
              <tr>
                <th>Producto</th>
                <th>Cant.</th>
                <th>Precio Unit.</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in facturaActual.items" :key="item.id">
                <td>{{ item.nombre }}</td>
                <td class="text-center">{{ item.cantidad }}</td>
                <td class="text-right">${{ item.precio.toLocaleString() }}</td>
                <td class="text-right">${{ (item.precio * item.cantidad).toLocaleString() }}</td>
              </tr>
            </tbody>
          </table>
          <div class="factura-divider"></div>
          <div class="factura-totales">
            <div class="factura-total-row">
              <span>Subtotal:</span>
              <span>${{ facturaActual.subtotal.toLocaleString() }}</span>
            </div>
            <div class="factura-total-row">
              <span>IVA (0%):</span>
              <span>$0</span>
            </div>
            <div class="factura-total-row factura-total-final">
              <span>TOTAL:</span>
              <span>${{ facturaActual.total.toLocaleString() }}</span>
            </div>
          </div>
          <div class="factura-divider"></div>
          <p class="factura-pie">¡Gracias por tu compra! 🍔 Lunes – Sábado 12:00 – 21:00</p>
        </div>
        <div class="modal-footer factura-footer">
          <button class="descargar-btn" @click="descargarFactura">📥 Descargar Factura PDF</button>
          <button class="finalizar-btn" @click="modalConfirmacion = false">Cerrar</button>
        </div>
      </div>
    </div>

    <!-- ── MODAL EDITAR STOCK ── -->
    <div class="modal-overlay" v-if="modalStockAbierto" @click.self="cerrarModalStock">
      <div class="modal modal-stock">
        <div class="modal-header">
          <h2>📦 Editar Stock</h2>
          <button class="cerrar-btn" @click="cerrarModalStock">✕</button>
        </div>
        <div class="modal-body stock-body" v-if="productoEditandoStock">
          <div class="stock-edit-info">
            <img :src="productoEditandoStock.imagen" :alt="productoEditandoStock.nombre" class="stock-edit-img" />
            <div>
              <p class="stock-edit-nombre">{{ productoEditandoStock.nombre }}</p>
              <p class="stock-edit-actual">Stock actual: <strong>{{ productoEditandoStock.stock }}</strong></p>
            </div>
          </div>
          <div class="stock-edit-form">
            <label>Nuevo stock:</label>
            <div class="stock-input-wrap">
              <button class="qty-btn" @click="nuevoStock = Math.max(0, nuevoStock - 1)">−</button>
              <input type="number" class="stock-input" v-model.number="nuevoStock" min="0" />
              <button class="qty-btn" @click="nuevoStock++">+</button>
            </div>
            <div class="stock-acciones-rapidas">
              <span>Agregar rápido:</span>
              <button class="stock-quick-btn" @click="nuevoStock = productoEditandoStock.stock + 10">+10</button>
              <button class="stock-quick-btn" @click="nuevoStock = productoEditandoStock.stock + 25">+25</button>
              <button class="stock-quick-btn" @click="nuevoStock = productoEditandoStock.stock + 50">+50</button>
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button class="finalizar-btn" @click="guardarStock">Guardar Stock</button>
          <button class="cerrar-btn-outline" @click="cerrarModalStock">Cancelar</button>
        </div>
      </div>
    </div>

    <!-- ── MODAL AGREGAR PRODUCTO ── -->
    <div class="modal-overlay" v-if="modalAgregarProducto" @click.self="cerrarModalAgregarProducto">
      <div class="modal modal-agregar">
        <div class="modal-header">
          <h2>Nuevo Producto</h2>
          <button class="cerrar-btn" @click="cerrarModalAgregarProducto">✕</button>
        </div>
        <div class="modal-body agregar-body">
          <div class="form-group">
            <label>Nombre del producto *</label>
            <input type="text" v-model="nuevoProducto.nombre" placeholder="Ej: Hamburguesa Especial"
              class="form-input" />
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>Categoría *</label>
              <select v-model="nuevoProducto.categoria" class="form-input">
                <option value="">Seleccionar...</option>
                <option>Hamburguesas</option>
                <option>Perros Calientes</option>
                <option>Salchipapas</option>
                <option>Mazorcadas</option>
                <option>Bebidas</option>
              </select>
            </div>
            <div class="form-group">
              <label>Precio (COP) *</label>
              <input type="number" v-model.number="nuevoProducto.precio" placeholder="Ej: 18500" class="form-input"
                min="0" />
            </div>
          </div>
          <div class="form-group">
            <label>Descripción</label>
            <textarea v-model="nuevoProducto.descripcion" placeholder="Describe el producto..."
              class="form-input form-textarea"></textarea>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>Stock inicial *</label>
              <input type="number" v-model.number="nuevoProducto.stock" placeholder="Ej: 10" class="form-input"
                min="0" />
            </div>
            <div class="form-group">
              <label>URL de imagen</label>
              <input type="text" v-model="nuevoProducto.imagen" placeholder="https://..." class="form-input" />
            </div>
          </div>
          <div class="img-preview-wrap" v-if="nuevoProducto.imagen">
            <img :src="nuevoProducto.imagen" alt="preview" class="img-preview" onerror="this.style.display='none'" />
          </div>
          <p class="form-error" v-if="errorAgregar">{{ errorAgregar }}</p>
        </div>
        <div class="modal-footer">
          <button class="finalizar-btn" @click="agregarProducto">Agregar Producto</button>
          <button class="cerrar-btn-outline" @click="cerrarModalAgregarProducto">Cancelar</button>
        </div>
      </div>
    </div>

  </div>

  <!-- Toast fuera del contenedor para evitar overflow:hidden -->
  <transition name="toast">
    <div class="toast-exito" v-if="mensajeExito">
      ✅ ¡Producto registrado exitosamente!
    </div>
  </transition>

</template>

<script setup>
import { ref } from 'vue';

// ── Carrito ──
const carrito = ref([]);
const modalAbierto = ref(false);
const modalConfirmacion = ref(false);
const totalItems = ref(0);
const totalPrecio = ref(0);

const facturaActual = ref({
  numero: '', fecha: '', items: [], subtotal: 0, total: 0,
});

function recalcular() {
  totalItems.value = carrito.value.reduce((acc, c) => acc + c.cantidad, 0);
  totalPrecio.value = carrito.value.reduce((acc, c) => acc + c.precio * c.cantidad, 0);
}

// Agrega 1 unidad directamente al carrito sin qty-control
function agregarAlCarrito(item) {
  if (item.stock === 0) return;
  const existente = carrito.value.find(c => c.id === item.id);
  if (existente) {
    existente.cantidad++;
  } else {
    carrito.value.push({ ...item, cantidad: 1 });
  }
  recalcular();
}

function sumarEnCarrito(c) {
  const producto = productos.value.find(p => p.id === c.id);
  if (producto && c.cantidad < producto.stock) {
    c.cantidad++;
    recalcular();
  }
}

function obtenerStock(id) {
  const producto = productos.value.find(p => p.id === id);
  return producto ? producto.stock : 0;
}

function quitarDelCarrito(c) {
  if (c.cantidad > 1) { c.cantidad--; } else { eliminarDelCarrito(c); }
  recalcular();
}

function eliminarDelCarrito(c) {
  carrito.value = carrito.value.filter(item => item.id !== c.id);
  recalcular();
}

function abrirCarrito() { modalAbierto.value = true; }
function cerrarCarrito() { modalAbierto.value = false; }

function finalizarCompra() {
  carrito.value.forEach(c => {
    const producto = productos.value.find(p => p.id === c.id);
    if (producto) producto.stock = Math.max(0, producto.stock - c.cantidad);
  });
  filtrar(categoriaActiva.value);

  const now = new Date();
  facturaActual.value = {
    numero: generarNumeroFactura(),
    fecha: now.toLocaleString('es-CO', { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' }),
    items: carrito.value.map(c => ({ ...c })),
    subtotal: totalPrecio.value,
    total: totalPrecio.value,
  };

  carrito.value = [];
  totalItems.value = 0;
  totalPrecio.value = 0;
  modalAbierto.value = false;
  modalConfirmacion.value = true;
}

function generarNumeroFactura() {
  const timestamp = Date.now().toString().slice(-6);
  const random = Math.floor(Math.random() * 100).toString().padStart(2, '0');
  return `BS-${timestamp}-${random}`;
}

async function descargarFactura() {
  if (!window.jspdf) {
    await new Promise((resolve, reject) => {
      const script = document.createElement('script');
      script.src = 'https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js';
      script.onload = resolve;
      script.onerror = reject;
      document.head.appendChild(script);
    });
  }
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ unit: 'mm', format: 'a4' });
  const margen = 15, anchoUtil = 180;
  let y = 20;

  // ── Encabezado ──
  doc.setFillColor(30, 30, 30);
  doc.rect(0, 0, 210, 52, 'F');
  doc.setTextColor(255, 193, 7);
  doc.setFontSize(30);                        // era 22
  doc.setFont('helvetica', 'bold');
  doc.text('BURGUERSAURIO', 105, 22, { align: 'center' });
  doc.setTextColor(200, 200, 200);
  doc.setFontSize(13);                        // era 9
  doc.setFont('helvetica', 'normal');
  doc.text('La mejor comida rapida de la ciudad', 105, 34, { align: 'center' });
  doc.text('Lunes - Sabado  12:00 - 21:00', 105, 44, { align: 'center' });

  y = 64;

  // ── Número y fecha ──
  doc.setTextColor(40, 40, 40);
  doc.setFontSize(16);                        // era 11
  doc.setFont('helvetica', 'bold');
  doc.text('FACTURA DE VENTA', margen, y);
  doc.setFont('helvetica', 'normal');
  doc.setFontSize(13);                        // era 9
  doc.text(`No. ${facturaActual.value.numero}`, 210 - margen, y, { align: 'right' });
  y += 9;
  doc.text(`Fecha: ${facturaActual.value.fecha}`, 210 - margen, y, { align: 'right' });
  y += 12;

  doc.setDrawColor(220, 220, 220);
  doc.setLineWidth(0.5);
  doc.line(margen, y, 210 - margen, y);
  y += 10;

  // ── Cabecera tabla ──
  doc.setFillColor(30, 30, 30);
  doc.rect(margen, y - 6, anchoUtil, 12, 'F');
  doc.setTextColor(255, 193, 7);
  doc.setFontSize(14);                        // era 9
  doc.setFont('helvetica', 'bold');
  doc.text('PRODUCTO', margen + 2, y);
  doc.text('CANT.', margen + 100, y, { align: 'center' });
  doc.text('PRECIO UNIT.', margen + 140, y, { align: 'right' });
  doc.text('SUBTOTAL', margen + anchoUtil - 2, y, { align: 'right' });
  y += 12;

  // ── Filas de productos ──
  doc.setTextColor(40, 40, 40);
  doc.setFont('helvetica', 'normal');
  doc.setFontSize(14);                        // era 9
  facturaActual.value.items.forEach((item, index) => {
    if (index % 2 === 0) {
      doc.setFillColor(248, 248, 248);
      doc.rect(margen, y - 5, anchoUtil, 11, 'F');
    }
    doc.text(item.nombre, margen + 2, y);
    doc.text(String(item.cantidad), margen + 100, y, { align: 'center' });
    doc.text(`$${item.precio.toLocaleString('es-CO')}`, margen + 140, y, { align: 'right' });
    doc.text(`$${(item.precio * item.cantidad).toLocaleString('es-CO')}`, margen + anchoUtil - 2, y, { align: 'right' });
    y += 13;                                  // era 9 — más espacio entre filas
  });

  y += 6;
  doc.setDrawColor(180, 180, 180);
  doc.line(margen, y, 210 - margen, y);
  y += 10;

  // ── Totales ──
  const colLabel = 140, colVal = 210 - margen;
  doc.setFont('helvetica', 'normal');
  doc.setFontSize(13);                        // era 9
  doc.setTextColor(80, 80, 80);
  doc.text('Subtotal:', colLabel, y, { align: 'right' });
  doc.text(`$${facturaActual.value.subtotal.toLocaleString('es-CO')}`, colVal, y, { align: 'right' });
  y += 10;
  doc.text('IVA (0%):', colLabel, y, { align: 'right' });
  doc.text('$0', colVal, y, { align: 'right' });
  y += 6;

  // ── Total final ──
  doc.setFillColor(30, 30, 30);
  doc.rect(95, y - 2, 100, 14, 'F');
  doc.setTextColor(255, 193, 7);
  doc.setFont('helvetica', 'bold');
  doc.setFontSize(16);                        // era 11
  doc.text('TOTAL:', colLabel, y + 8, { align: 'right' });
  doc.text(`$${facturaActual.value.total.toLocaleString('es-CO')}`, colVal, y + 8, { align: 'right' });
  y += 28;

  // ── Pie ──
  doc.setDrawColor(220, 220, 220);
  doc.line(margen, y, 210 - margen, y);
  y += 10;
  doc.setFont('helvetica', 'normal');
  doc.setFontSize(12);                        // era 8
  doc.setTextColor(150, 150, 150);
  doc.text('Gracias por tu compra. Este documento es valido como comprobante de pago.', 105, y, { align: 'center' });

  doc.save(`Factura_${facturaActual.value.numero}.pdf`);
}

// ── Productos ──
const productos = ref([
  { id: 1, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa Clásica", stock: 15, descripcion: "Carne de res 150g, lechuga, tomate y queso cheddar.", precio: 18500, imagen: "https://i.pinimg.com/736x/ef/d1/ab/efd1ab4b55f460cd93a174e139a0da96.jpg" },
  { id: 2, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa BBQ Bacon", stock: 10, descripcion: "Doble tocino crujiente, salsa BBQ artesanal y cebolla caramelizada.", precio: 22000, imagen: "https://i.pinimg.com/1200x/b4/a5/d3/b4a5d33dc56539ce51653d2065f5c168.jpg" },
  { id: 3, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa Doble Carne", stock: 8, descripcion: "300g de pura carne, doble queso y salsa especial de la casa.", precio: 28000, imagen: "https://i.pinimg.com/1200x/2a/e2/cc/2ae2cca2df5c972d3e3928de84e1bc0e.jpg" },
  { id: 4, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa Mexicana", stock: 12, descripcion: "Guacamole fresco, jalapeños y totopos crujientes.", precio: 24500, imagen: "https://i.pinimg.com/736x/c9/c5/01/c9c5013a47c78dde12d22a8659cdb945.jpg" },
  { id: 5, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa Pollo Crispy", stock: 20, descripcion: "Pechuga apanada, salsa tártara y vegetales frescos.", precio: 19500, imagen: "https://i.pinimg.com/736x/74/2e/49/742e494b8afb3e9cb7578b59baebec7f.jpg" },
  { id: 6, qty: 0, categoria: "Hamburguesas", nombre: "Hamburguesa Veggie", stock: 10, descripcion: "Medallón de lentejas, champiñones salteados y pan integral.", precio: 17000, imagen: "https://i.pinimg.com/1200x/4a/3d/88/4a3d8822d33597037bf28fca8389c7fb.jpg" },
  { id: 7, qty: 0, categoria: "Perros Calientes", nombre: "Perro Caliente Tradicional", stock: 30, descripcion: "Salchicha americana, ripio de papa y salsas básicas.", precio: 12000, imagen: "https://i.pinimg.com/736x/96/7c/88/967c886f5e34ab3ef22446548a43a06c.jpg" },
  { id: 8, qty: 0, categoria: "Perros Calientes", nombre: "Perro Suizo Especial", stock: 15, descripcion: "Salchicha suiza, queso gratinado y tocineta picada.", precio: 16500, imagen: "https://i.pinimg.com/736x/02/e4/23/02e423c6998bc49c04d272040c429e87.jpg" },
  { id: 9, qty: 0, categoria: "Perros Calientes", nombre: "Perro Mexicano", stock: 12, descripcion: "Chiles, pico de gallo y un toque de crema agria.", precio: 15500, imagen: "https://i.pinimg.com/736x/8b/08/c6/8b08c610ee13a9b0df00472e51921bba.jpg" },
  { id: 10, qty: 0, categoria: "Perros Calientes", nombre: "Perro Ranchero", stock: 10, descripcion: "Salchicha premium, maíz tierno y cebolla grillé.", precio: 17000, imagen: "https://i.pinimg.com/1200x/ba/0e/7c/ba0e7cd4458542d068724bff4252f99a.jpg" },
  { id: 11, qty: 0, categoria: "Perros Calientes", nombre: "Perro Doble Salchicha", stock: 25, descripcion: "Para los que tienen hambre: doble proteína y extra ripio.", precio: 14000, imagen: "https://i.pinimg.com/736x/11/96/f7/1196f77a8f94b106cf19be9339679965.jpg" },
  { id: 12, qty: 0, categoria: "Perros Calientes", nombre: "Perro Hawaiano", stock: 18, descripcion: "Piña caramelizada artesanal, jamón y queso mozzarella.", precio: 14500, imagen: "https://i.pinimg.com/1200x/ed/31/1c/ed311c37988950bd63078fe8c27773a3.jpg" },
  { id: 13, qty: 0, categoria: "Salchipapas", nombre: "Salchipapa Clásica", stock: 40, descripcion: "Papas a la francesa crocantes con salchicha picada.", precio: 10000, imagen: "https://i.pinimg.com/1200x/98/c5/cb/98c5cb0d474b1e7cda6298d2445f8036.jpg" },
  { id: 14, qty: 0, categoria: "Salchipapas", nombre: "Salchipapa Especial", stock: 20, descripcion: "Con queso costeño rallado, huevo de codorniz y tocineta.", precio: 18000, imagen: "https://i.pinimg.com/1200x/81/b2/e9/81b2e9ff5ecf5c079fbe37f4f9682642.jpg" },
  { id: 15, qty: 0, categoria: "Salchipapas", nombre: "Choripapa Mix", stock: 15, descripcion: "Mezcla de chorizo santarrosano y salchicha de la casa.", precio: 21000, imagen: "https://i.pinimg.com/1200x/7a/20/34/7a20341264ba519d5231c1449a447d1b.jpg" },
  { id: 16, qty: 0, categoria: "Salchipapas", nombre: "Salchipapa Familiar", stock: 5, descripcion: "Porción gigante para 4 personas con todas las carnes.", precio: 45000, imagen: "https://i.pinimg.com/736x/91/3a/6d/913a6d92cb9d61f593a20239667caf8c.jpg" },
  { id: 17, qty: 0, categoria: "Salchipapas", nombre: "Salchipapa Ranchera", stock: 12, descripcion: "Maíz tierno, queso cheddar fundido y salchicha ranchera.", precio: 19500, imagen: "https://i.pinimg.com/736x/e5/6f/cb/e56fcb14b059567e4c776ba8a5e45d45.jpg" },
  { id: 18, qty: 0, categoria: "Salchipapas", nombre: "Salchipapa Costeña", stock: 14, descripcion: "Papas criollas, salchicha manguera y mucho queso costeño.", precio: 16000, imagen: "https://i.pinimg.com/1200x/58/bb/bc/58bbbc44146d7f80d560139890ad56d4.jpg" },
  { id: 19, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada de Res", stock: 10, descripcion: "Maíz tierno salteado con carne desmechada y queso.", precio: 22000, imagen: "https://i.pinimg.com/736x/ba/5b/90/ba5b9044cb59c14944aa89b6b2c868f5.jpg" },
  { id: 20, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada de Pollo", stock: 15, descripcion: "Pollo en cubos a la plancha sobre cama de maíz dulce.", precio: 20000, imagen: "https://i.pinimg.com/1200x/2d/6c/90/2d6c9072d2c3a681c39be31dcff75446.jpg" },
  { id: 21, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada Mixta", stock: 12, descripcion: "Res, pollo y cerdo con una lluvia de ripio de papa.", precio: 25000, imagen: "https://i.pinimg.com/736x/b6/d2/2e/b6d22e7ac03ed4826dbe99f52e4a296e.jpg" },
  { id: 22, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada Gratinada", stock: 8, descripcion: "Capa extra de queso mozzarella fundido al horno.", precio: 23500, imagen: "https://i.pinimg.com/736x/bf/22/cf/bf22cf2eac856d046f075f64144a4c70.jpg" },
  { id: 23, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada Ranchera", stock: 10, descripcion: "Salchicha ranchera, maíz y salsa de ajo artesanal.", precio: 19000, imagen: "https://i.pinimg.com/736x/82/aa/ce/82aace920012e306879dbcb8eadc9f0b.jpg" },
  { id: 24, qty: 0, categoria: "Mazorcadas", nombre: "Mazorcada Especial", stock: 7, descripcion: "Todas las carnes + tocineta + champiñones.", precio: 27000, imagen: "https://i.pinimg.com/736x/36/04/6e/36046e7a5b7cf8f1cdc7d5b520672432.jpg" },
  { id: 25, qty: 0, categoria: "Bebidas", nombre: "Coca-Cola 400ml", stock: 50, descripcion: "Gaseosa original bien fría.", precio: 4500, imagen: "https://i.pinimg.com/736x/32/29/eb/3229eb066f1c9a51f9437510b334e911.jpg" },
  { id: 26, qty: 0, categoria: "Bebidas", nombre: "Limonada Cerezada", stock: 20, descripcion: "Limonada natural con trozos de cereza.", precio: 7500, imagen: "https://i.pinimg.com/736x/38/ca/93/38ca9342a50b34a77c08afe048d6fe28.jpg" },
  { id: 27, qty: 0, categoria: "Bebidas", nombre: "Té Frío de la Casa", stock: 25, descripcion: "Té de frutos rojos con hierbabuena.", precio: 6000, imagen: "https://i.pinimg.com/736x/4f/59/ff/4f59ffc9bf4f40f835ed18d275a7e71c.jpg" },
  { id: 28, qty: 0, categoria: "Bebidas", nombre: "Cerveza Artesanal", stock: 30, descripcion: "Tipo rubia, ideal para acompañar carnes.", precio: 9000, imagen: "https://i.pinimg.com/736x/bb/fb/3d/bbfb3da7ab8f41744d9de3cced857ca2.jpg" },
  { id: 29, qty: 0, categoria: "Bebidas", nombre: "Jugo Natural (Mango)", stock: 15, descripcion: "Preparado en agua o leche al instante.", precio: 5500, imagen: "https://i.pinimg.com/736x/ec/d0/d1/ecd0d19bf34ae071e2f7865d2ae005e1.jpg" },
  { id: 30, qty: 0, categoria: "Bebidas", nombre: "Agua Mineral", stock: 40, descripcion: "Sin gas, purificada.", precio: 3000, imagen: "https://i.pinimg.com/736x/3c/7d/94/3c7d9476c7d61316507ddb061a8dd21a.jpg" },
]);

const productosFiltrados = ref([...productos.value]);
const categoriaActiva = ref('Todos');

function filtrar(categoria) {
  categoriaActiva.value = categoria;
  productosFiltrados.value = categoria === 'Todos'
    ? [...productos.value]
    : productos.value.filter(p => p.categoria === categoria);
}

// ── Modal Editar Stock ──
const modalStockAbierto = ref(false);
const productoEditandoStock = ref(null);
const nuevoStock = ref(0);

function abrirModalStock(item) {
  productoEditandoStock.value = item;
  nuevoStock.value = item.stock;
  modalStockAbierto.value = true;
}
function cerrarModalStock() {
  modalStockAbierto.value = false;
  productoEditandoStock.value = null;
}
function guardarStock() {
  if (productoEditandoStock.value && nuevoStock.value >= 0) {
    const prod = productos.value.find(p => p.id === productoEditandoStock.value.id);
    if (prod) { prod.stock = nuevoStock.value; filtrar(categoriaActiva.value); }
  }
  cerrarModalStock();
}

// ── Modal Agregar Producto ──
const modalAgregarProducto = ref(false);
const errorAgregar = ref('');
const mensajeExito = ref(false);
const nuevoProducto = ref({ nombre: '', categoria: '', precio: null, descripcion: '', stock: null, imagen: '' });

function abrirModalAgregarProducto() {
  nuevoProducto.value = { nombre: '', categoria: '', precio: null, descripcion: '', stock: null, imagen: '' };
  errorAgregar.value = '';
  modalAgregarProducto.value = true;
}
function cerrarModalAgregarProducto() {
  modalAgregarProducto.value = false;
  errorAgregar.value = '';
}
function agregarProducto() {
  const p = nuevoProducto.value;
  if (!p.nombre.trim()) { errorAgregar.value = 'El nombre es obligatorio.'; return; }
  if (!p.categoria) { errorAgregar.value = 'Selecciona una categoría.'; return; }
  if (!p.precio || p.precio <= 0) { errorAgregar.value = 'El precio debe ser mayor a 0.'; return; }
  if (p.stock === null || p.stock < 0) { errorAgregar.value = 'El stock no puede ser negativo.'; return; }

  const maxId = productos.value.reduce((max, prod) => Math.max(max, prod.id), 0);
  productos.value.push({
    id: maxId + 1, qty: 0,
    categoria: p.categoria,
    nombre: p.nombre.trim(),
    descripcion: p.descripcion.trim(),
    precio: p.precio,
    stock: p.stock,
    imagen: p.imagen.trim() || 'https://i.pinimg.com/736x/ef/d1/ab/efd1ab4b55f460cd93a174e139a0da96.jpg',
  });

  filtrar(categoriaActiva.value);

  // 1. Mostrar toast
  mensajeExito.value = true;
  // 2. Cerrar modal con pequeño delay
  setTimeout(() => { modalAgregarProducto.value = false; errorAgregar.value = ''; }, 100);
  // 3. Ocultar toast a los 3.5s
  setTimeout(() => { mensajeExito.value = false; }, 3500);
}
</script>
