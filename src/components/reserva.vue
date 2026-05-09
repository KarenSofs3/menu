<template>
  <div class="contenedor">
    <header>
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
          <a href="tel:+573001234567" class="telefono">AGREGAR PRODUCTO</a>
        </div>
      </div>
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
            <div class="stock-badge">
              <span class="stock-dot"></span>
              {{ item.stock }} en stock
            </div>
            <div class="card-footer">
              <div class="qty-control">
                <button class="qty-btn" @click="decrement(item)">−</button>
                <span class="qty-num">{{ item.qty }}</span>
                <button class="qty-btn" @click="increment(item)">+</button>
              </div>
              <button class="add-btn" @click="agregarAlCarrito(item)" title="Agregar al carrito">+</button>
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

        <!-- Lista vacía -->
        <div class="carrito-vacio" v-if="carrito.length === 0">
          <p>No hay productos agregados aún.</p>
        </div>

        <!-- Lista de productos -->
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
              <button class="qty-btn" @click="sumarEnCarrito(c)">+</button>
              <button class="eliminar-btn" @click="eliminarDelCarrito(c)">🗑</button>
            </div>
            <span class="carrito-total">${{ (c.precio * c.cantidad).toLocaleString() }}</span>
          </div>
        </div>

        <!-- Total + botón finalizar -->
        <div class="modal-footer" v-if="carrito.length > 0">
          <div class="total-linea">
            <span>Total</span>
            <span class="total-precio">${{ totalPrecio.toLocaleString() }}</span>
          </div>
          <button class="finalizar-btn" @click="finalizarCompra">Finalizar compra</button>
        </div>
      </div>
    </div>

    <!-- ── MODAL CONFIRMACIÓN ── -->
    <div class="modal-overlay" v-if="modalConfirmacion" @click.self="modalConfirmacion = false">
      <div class="modal modal-confirm">
        <div class="confirm-icon">✅</div>
        <h2>¡Pedido enviado!</h2>
        <p>El pedido fue registrado correctamente.</p>
        <button class="finalizar-btn" @click="modalConfirmacion = false">Aceptar</button>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue';

// ── Carrito ──
const carrito = ref([]);
const modalAbierto = ref(false);
const modalConfirmacion = ref(false);

const totalItems = ref(0);
const totalPrecio = ref(0);

function recalcular() {
  totalItems.value = carrito.value.reduce((acc, c) => acc + c.cantidad, 0);
  totalPrecio.value = carrito.value.reduce((acc, c) => acc + c.precio * c.cantidad, 0);
}

function agregarAlCarrito(item) {
  if (item.qty === 0) return;
  const existente = carrito.value.find(c => c.id === item.id);
  if (existente) {
    existente.cantidad += item.qty;
  } else {
    carrito.value.push({ ...item, cantidad: item.qty });
  }
  item.qty = 0;
  recalcular();
}

function sumarEnCarrito(c) {
  c.cantidad++;
  recalcular();
}

function quitarDelCarrito(c) {
  if (c.cantidad > 1) {
    c.cantidad--;
  } else {
    eliminarDelCarrito(c);
  }
  recalcular();
}

function eliminarDelCarrito(c) {
  carrito.value = carrito.value.filter(item => item.id !== c.id);
  recalcular();
}

function abrirCarrito() { modalAbierto.value = true; }
function cerrarCarrito() { modalAbierto.value = false; }

function finalizarCompra() {
  carrito.value = [];
  totalItems.value = 0;
  totalPrecio.value = 0;
  modalAbierto.value = false;
  modalConfirmacion.value = true;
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

function increment(item) { if (item.qty < item.stock) item.qty++; }
function decrement(item) { if (item.qty > 0) item.qty--; }
</script>

