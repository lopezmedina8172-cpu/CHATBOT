<!DOCTYPE html>
<html lang="es" class="h-full">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tecno-Genius Shop - Chatbot Inteligente</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Alpine.js (con 'defer' para garantizar una correcta secuencia de inicialización) -->
  <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            slate: {
              850: '#1e293b',
              950: '#0b1329',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Estilos personalizados para scrollbar */
    .custom-scrollbar::-webkit-scrollbar {
      width: 6px;
    }
    .custom-scrollbar::-webkit-scrollbar-track {
      background: #0f172a;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 3px;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }
    /* Animación de entrada para mensajes */
    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-message {
      animation: fadeInUp 0.3s ease-out forwards;
    }
  </style>
</head>
<body class="bg-slate-900 text-slate-100 font-sans h-full flex flex-col antialiased selection:bg-cyan-500 selection:text-slate-950" 
      x-data="shopApp()">

  <!-- HEADER DE LA TIENDA -->
  <header class="bg-slate-950 border-b border-slate-800 py-4 px-6 sticky top-0 z-40 shadow-lg flex flex-col md:flex-row justify-between items-center gap-4">
    <div class="flex items-center gap-3">
      <div class="bg-gradient-to-tr from-cyan-500 to-indigo-600 p-2.5 rounded-2xl shadow-indigo-500/20 shadow-md">
        <i data-lucide="sparkles" class="w-6 h-6 text-white animate-pulse"></i>
      </div>
      <div>
        <h1 class="text-xl md:text-2xl font-black bg-gradient-to-r from-cyan-400 to-indigo-400 bg-clip-text text-transparent tracking-tight">
          TECNO-GENIUS SHOP
        </h1>
        <p class="text-xs text-slate-400 font-medium">Asistente Virtual y Catálogo de Última Generación</p>
      </div>
    </div>

    <!-- CONTROLES RÁPIDOS -->
    <div class="flex items-center gap-4 w-full md:w-auto justify-end">
      <button 
        @click="mostrarCarrito = !mostrarCarrito"
        class="relative p-2.5 bg-slate-800 hover:bg-slate-700 transition rounded-xl flex items-center gap-2 border border-slate-700"
      >
        <i data-lucide="shopping-cart" class="w-5 h-5 text-cyan-400"></i>
        <span class="hidden sm:inline text-sm font-semibold text-slate-200">Carrito</span>
        <template x-if="calcularTotalItems() > 0">
          <span 
            x-text="calcularTotalItems()" 
            class="absolute -top-2 -right-2 bg-gradient-to-r from-red-500 to-pink-500 text-white text-xs font-bold w-6 h-6 rounded-full flex items-center justify-center animate-bounce shadow-md">
          </span>
        </template>
      </button>
    </div>
  </header>

  <!-- CONTENIDO PRINCIPAL -->
  <main class="flex-1 max-w-[1600px] w-full mx-auto p-4 md:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
    
    <!-- SECCIÓN IZQUIERDA: EL CHATBOT INTELIGENTE -->
    <section class="lg:col-span-5 bg-slate-950 border border-slate-800 rounded-3xl overflow-hidden shadow-2xl flex flex-col h-[600px] lg:h-[calc(100vh-140px)] lg:sticky lg:top-24">
      
      <!-- Encabezado Chatbot -->
      <div class="bg-slate-900/80 p-4 border-b border-slate-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="relative">
            <div class="w-10 h-10 rounded-full bg-indigo-600/20 border border-indigo-400/30 flex items-center justify-center text-xl">
              🤖
            </div>
            <span class="absolute bottom-0 right-0 w-3 h-3 bg-emerald-500 border-2 border-slate-900 rounded-full animate-ping"></span>
            <span class="absolute bottom-0 right-0 w-3 h-3 bg-emerald-500 border-2 border-slate-900 rounded-full"></span>
          </div>
          <div>
            <h2 class="text-sm font-bold text-slate-100 flex items-center gap-1.5">
              TecnoBot 
              <span class="text-[10px] bg-indigo-500/10 text-indigo-400 py-0.5 px-2 rounded-full font-normal border border-indigo-500/20">Asistente IA</span>
            </h2>
            <p class="text-[11px] text-emerald-400 font-medium">En línea para ayudarte</p>
          </div>
        </div>
        <button 
          @click="reiniciarConversacion()" 
          class="p-2 hover:bg-slate-800 rounded-lg text-slate-400 hover:text-slate-200 transition"
          title="Reiniciar chat"
        >
          <i data-lucide="refresh-cw" class="w-4 h-4"></i>
        </button>
      </div>

      <!-- Caja de Mensajes -->
      <div id="chat-box" class="flex-1 overflow-y-auto p-4 space-y-4 custom-scrollbar">
        <template x-for="msg in mensajes" :key="msg.id">
          <div class="flex flex-col animate-message" :class="msg.sender === 'user' ? 'items-end' : 'items-start'">
            <!-- Burbuja del mensaje -->
            <div class="max-w-[85%] rounded-2xl p-3.5 shadow-md"
                 :class="msg.sender === 'user' ? 'bg-gradient-to-br from-indigo-600 to-indigo-700 text-white rounded-tr-none' : 'bg-slate-900 border border-slate-800 text-slate-200 rounded-tl-none'">
              <p class="text-sm whitespace-pre-wrap leading-relaxed" x-html="formatearMensaje(msg.texto)"></p>
              <span class="text-[10px] text-slate-400 block text-right mt-1.5" x-text="msg.timestamp"></span>
            </div>

            <!-- Botones de Opciones Rápidas -->
            <template x-if="msg.opciones && msg.opciones.length > 0">
              <div class="flex flex-wrap gap-2 mt-2 max-w-[90%]">
                <template x-for="opc in msg.opciones" :key="opc.id">
                  <button
                    @click="manejarAccionBoton(opc.accion, opc.texto)"
                    class="text-xs bg-slate-900 hover:bg-indigo-950/40 hover:border-indigo-500/50 border border-slate-800 text-slate-300 font-semibold py-2 px-3 rounded-xl transition-all duration-200 shadow-sm active:scale-95"
                    x-text="opc.texto"
                  ></button>
                </template>
              </div>
            </template>
          </div>
        </template>
      </div>

      <!-- Formulario del Chat -->
      <form 
        @submit.prevent="enviarMensajeTexto()"
        class="p-3 border-t border-slate-800 bg-slate-900/60 flex items-center gap-2"
      >
        <input
          type="text"
          x-model="inputMessage"
          placeholder="Pregúntame algo, ej: '¿Qué tablet me recomiendas para estudiar?'"
          class="flex-1 bg-slate-950 text-slate-200 text-sm py-2.5 px-4 rounded-xl border border-slate-800 focus:outline-none focus:border-cyan-500 transition-colors placeholder:text-slate-500"
        />
        <button
          type="submit"
          class="p-2.5 bg-gradient-to-r from-cyan-500 to-indigo-600 text-white rounded-xl hover:opacity-90 transition active:scale-95 flex items-center justify-center shadow-lg shadow-indigo-500/10"
        >
          <i data-lucide="send" class="w-4 h-4"></i>
        </button>
      </form>
    </section>

    <!-- SECCIÓN DERECHA: FILTROS Y EL CATÁLOGO DE PRODUCTOS -->
    <section class="lg:col-span-7 flex flex-col gap-6">
      
      <!-- PANEL DE FILTROS INTERACTIVO -->
      <div class="bg-slate-950 border border-slate-800 rounded-3xl p-6 shadow-xl">
        <div class="flex items-center gap-2 mb-4">
          <i data-lucide="sliders" class="w-5 h-5 text-cyan-400"></i>
          <h2 class="text-base font-bold text-slate-100">Filtrar Dispositivos</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <!-- Tipo de dispositivo -->
          <div>
            <label class="block text-xs text-slate-400 font-semibold mb-1.5 uppercase tracking-wider">Tipo de Equipo</label>
            <div class="flex rounded-xl bg-slate-900 p-1 border border-slate-800">
              <button
                @click="filtroTipo = 'todos'"
                :class="filtroTipo === 'todos' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'"
                class="flex-1 py-1.5 text-xs font-bold rounded-lg capitalize transition-all"
              >
                Todos
              </button>
              <button
                @click="filtroTipo = 'telefono'"
                :class="filtroTipo === 'telefono' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'"
                class="flex-1 py-1.5 text-xs font-bold rounded-lg capitalize transition-all"
              >
                Celulares
              </button>
              <button
                @click="filtroTipo = 'tablet'"
                :class="filtroTipo === 'tablet' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'"
                class="flex-1 py-1.5 text-xs font-bold rounded-lg capitalize transition-all"
              >
                Tabletas
              </button>
            </div>
          </div>

          <!-- Filtro por marca -->
          <div>
            <label class="block text-xs text-slate-400 font-semibold mb-1.5 uppercase tracking-wider">Marca</label>
            <select
              x-model="filtroMarca"
              class="w-full bg-slate-900 border border-slate-800 text-slate-200 rounded-xl py-2 px-3 text-xs focus:outline-none focus:border-cyan-500 font-semibold"
            >
              <option value="todas">Todas las marcas</option>
              <option value="Apple">Apple</option>
              <option value="Samsung">Samsung</option>
              <option value="Google">Google</option>
              <option value="Xiaomi">Xiaomi</option>
              <option value="Lenovo">Lenovo</option>
              <option value="Motorola">Motorola</option>
            </select>
          </div>

          <!-- Rango de presupuesto -->
          <div>
            <div class="flex justify-between items-center mb-1">
              <label class="text-xs text-slate-400 font-semibold uppercase tracking-wider">Presupuesto Máximo</label>
              <span class="text-xs font-bold text-cyan-400" x-text="'$' + rangoPrecio + ' USD'"></span>
            </div>
            <input
              type="range"
              min="300"
              max="1500"
              step="50"
              x-model="rangoPrecio"
              class="w-full h-1.5 bg-slate-900 rounded-lg appearance-none cursor-pointer accent-cyan-500"
            />
            <div class="flex justify-between text-[10px] text-slate-500 mt-1">
              <span>$300</span>
              <span>$900</span>
              <span>$1500+</span>
            </div>
          </div>
        </div>

        <!-- Búsqueda textual -->
        <div class="mt-4 pt-4 border-t border-slate-900 flex flex-col md:flex-row gap-3 items-center justify-between">
          <div class="relative w-full md:w-72">
            <input
              type="text"
              placeholder="Buscar por nombre, tags..."
              x-model="busqueda"
              class="w-full bg-slate-900 border border-slate-800 text-slate-200 text-xs py-2 px-4 pl-9 rounded-xl focus:outline-none focus:border-cyan-500"
            />
            <span class="absolute left-3 top-2.5 text-slate-500 text-xs">🔍</span>
            <template x-if="busqueda">
              <button 
                @click="busqueda = ''" 
                class="absolute right-3 top-2 text-slate-400 hover:text-slate-100 text-sm"
              >
                ×
              </button>
            </template>
          </div>

          <!-- Botón de reset general de filtros -->
          <template x-if="filtrosActivos()">
            <button
              @click="limpiarFiltros()"
              class="text-xs flex items-center gap-1.5 text-pink-400 hover:text-pink-300 transition font-bold"
            >
              <i data-lucide="refresh-cw" class="w-3.5 h-3.5 inline"></i> Limpiar Filtros
            </button>
          </template>
        </div>
      </div>

      <!-- CATÁLOGO DE PRODUCTOS -->
      <div class="flex-1">
        <div class="flex items-center justify-between mb-4">
          <h2 class="text-lg font-extrabold text-slate-100 flex items-center gap-2">
            📦 Equipos Disponibles 
            <span 
              x-text="productosFiltrados().length + ' productos'" 
              class="text-xs font-normal bg-slate-800 text-slate-400 py-1 px-2.5 rounded-full border border-slate-700"
            ></span>
          </h2>
        </div>

        <!-- Sin Resultados -->
        <template x-if="productosFiltrados().length === 0">
          <div class="bg-slate-950 border border-slate-850 rounded-3xl p-12 text-center flex flex-col items-center justify-center">
            <div class="w-16 h-16 bg-slate-900 border border-slate-800 rounded-full flex items-center justify-center mb-4">
              <i data-lucide="smartphone" class="w-8 h-8 text-slate-500"></i>
            </div>
            <h3 class="text-base font-bold text-slate-200 mb-1">Sin coincidencias con los filtros</h3>
            <p class="text-xs text-slate-400 max-w-sm mb-4">
              Prueba modificando los filtros de búsqueda o pídele ayuda rápida a TecnoBot.
            </p>
            <button
              @click="limpiarFiltros()"
              class="bg-indigo-600 text-white text-xs font-bold py-2 px-4 rounded-xl hover:bg-indigo-500 transition shadow-lg"
            >
              Ver todos los productos
            </button>
          </div>
        </template>

        <!-- Cuadrícula de Productos -->
        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-2 gap-4">
          <template x-for="prod in productosFiltrados()" :key="prod.id">
            <div class="bg-slate-950 border border-slate-850 hover:border-slate-700 rounded-2xl p-4 flex flex-col justify-between transition-all duration-300 hover:-translate-y-1 shadow-lg hover:shadow-cyan-950/20 group">
              <div>
                <!-- Imagen con Tags -->
                <div class="relative rounded-xl overflow-hidden bg-slate-900 aspect-[4/3] mb-3 flex items-center justify-center">
                  <img 
                    :src="prod.imagen" 
                    :alt="prod.nombre" 
                    class="object-cover w-full h-full group-hover:scale-105 transition duration-500 opacity-90"
                    @error="$event.target.src = 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=300&q=80'"
                  />
                  <!-- Badges en imagen -->
                  <div class="absolute top-2 left-2 flex flex-wrap gap-1">
                    <span 
                      x-text="prod.tipo"
                      :class="prod.tipo === 'telefono' ? 'bg-cyan-600' : 'bg-purple-600'"
                      class="text-[9px] font-black uppercase tracking-wide px-2 py-0.5 rounded-md text-white shadow-sm"
                    ></span>
                    <span 
                      x-text="prod.marca"
                      class="text-[9px] font-black bg-slate-950/80 text-slate-200 px-2 py-0.5 rounded-md backdrop-blur-sm"
                    ></span>
                  </div>
                  <div 
                    x-text="'$' + prod.precio + ' USD'"
                    class="absolute bottom-2 right-2 bg-slate-950/90 text-cyan-400 font-extrabold text-sm py-1 px-2.5 rounded-lg backdrop-blur-sm shadow-md"
                  ></div>
                </div>

                <!-- Info -->
                <h3 x-text="prod.nombre" class="font-bold text-sm text-slate-100 group-hover:text-cyan-400 transition-colors"></h3>
                <p x-text="prod.descripcion" class="text-[11px] text-slate-400 mt-1 line-clamp-2 min-h-[32px]"></p>

                <!-- Atributos -->
                <div class="grid grid-cols-2 gap-1.5 my-3 bg-slate-900/60 p-2 rounded-xl text-[10px] text-slate-400 border border-slate-850">
                  <div>📏 Pantalla: <span x-text="prod.caracteristicas.pantalla" class="font-semibold text-slate-300"></span></div>
                  <div>💾 Almac.: <span x-text="prod.caracteristicas.almacenamiento" class="font-semibold text-slate-300"></span></div>
                  <div>⚡ RAM: <span x-text="prod.caracteristicas.ram" class="font-semibold text-slate-300"></span></div>
                  <div>🔋 Batería: <span x-text="prod.caracteristicas.bateria" class="font-semibold text-slate-300"></span></div>
                </div>
              </div>

              <!-- Botón Compra -->
              <button
                @click="agregarAlCarrito(prod)"
                class="w-full bg-slate-900 hover:bg-gradient-to-r hover:from-cyan-500 hover:to-indigo-600 border border-slate-800 hover:border-transparent text-slate-200 hover:text-white font-bold py-2 px-4 rounded-xl text-xs transition duration-200 flex items-center justify-center gap-1.5 active:scale-95 shadow-sm"
              >
                <i data-lucide="shopping-cart" class="w-3.5 h-3.5"></i> Añadir al Carrito
              </button>
            </div>
          </template>
        </div>
      </div>
    </section>
  </main>

  <!-- SECCIÓN: CARRITO & CHECKOUT DESLIZANTE -->
  <div 
    x-show="mostrarCarrito" 
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 overflow-hidden bg-slate-950/80 backdrop-blur-sm flex justify-end"
    style="display: none;"
  >
    <div 
      class="w-full max-w-md bg-slate-900 h-full shadow-2xl flex flex-col border-l border-slate-800"
      @click.away="mostrarCarrito = false"
    >
      <!-- Cabecera Carrito -->
      <div class="p-4 border-b border-slate-800 flex items-center justify-between bg-slate-950">
        <div class="flex items-center gap-2">
          <i data-lucide="shopping-bag" class="w-5 h-5 text-indigo-400"></i>
          <h2 class="text-base font-bold text-slate-100">Mi Orden de Compra</h2>
        </div>
        <button 
          @click="mostrarCarrito = false" 
          class="p-1 hover:bg-slate-800 rounded-lg text-slate-400 hover:text-slate-200 transition"
        >
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <!-- Cuerpo Carrito Dinámico según CheckoutStep -->
      <div class="flex-1 flex flex-col justify-between overflow-hidden">
        
        <!-- PASO 0: DETALLE DEL CARRITO -->
        <template x-if="checkoutStep === null">
          <div class="flex-1 flex flex-col justify-between overflow-hidden">
            <div class="flex-1 overflow-y-auto p-4 space-y-4 custom-scrollbar">
              <template x-if="carrito.length === 0">
                <div class="h-full flex flex-col items-center justify-center text-center p-6">
                  <div class="w-16 h-16 bg-slate-800/50 rounded-full flex items-center justify-center mb-3">
                    <i data-lucide="shopping-cart" class="w-7 h-7 text-slate-500"></i>
                  </div>
                  <p class="text-sm font-semibold text-slate-300">Tu carrito está vacío</p>
                  <p class="text-xs text-slate-500 mt-1 max-w-xs">Elige algún smartphone o tablet para iniciar tu simulación de compra.</p>
                </div>
              </template>

              <template x-for="item in carrito" :key="item.id">
                <div class="flex gap-3 bg-slate-950 p-3 rounded-xl border border-slate-850 items-center justify-between">
                  <div class="flex gap-3 items-center">
                    <img :src="item.imagen" :alt="item.nombre" class="w-12 h-12 rounded-lg object-cover bg-slate-900" />
                    <div>
                      <h4 x-text="item.nombre" class="text-xs font-bold text-slate-200 line-clamp-1"></h4>
                      <p x-text="'$' + item.precio + ' USD'" class="text-xs text-cyan-400 font-semibold mt-0.5"></p>
                      <span x-text="'Cantidad: ' + item.cantidad" class="text-[10px] text-slate-500 font-medium"></span>
                    </div>
                  </div>
                  <button 
                    @click="eliminarDelCarrito(item.id)"
                    class="p-1.5 hover:bg-red-950/40 text-slate-500 hover:text-red-400 rounded-lg transition"
                  >
                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                  </button>
                </div>
              </template>
            </div>

            <!-- Resumen y CheckoutBtn -->
            <template x-if="carrito.length > 0">
              <div class="p-4 border-t border-slate-800 bg-slate-950/80 space-y-4">
                <div class="flex justify-between items-center text-sm font-bold">
                  <span class="text-slate-400">Total acumulado:</span>
                  <span class="text-lg text-cyan-400" x-text="'$' + calcularTotalPrecio() + ' USD'"></span>
                </div>
                <div class="grid grid-cols-2 gap-2">
                  <button
                    @click="vaciarCarrito()"
                    class="py-2.5 px-4 text-xs font-bold border border-slate-800 hover:bg-slate-900 text-slate-400 rounded-xl transition animate-pulse"
                  >
                    Vaciar todo
                  </button>
                  <button
                    @click="checkoutStep = 'datos'"
                    class="py-2.5 px-4 text-xs font-bold bg-gradient-to-r from-cyan-500 to-indigo-600 text-white rounded-xl hover:opacity-95 transition flex items-center justify-center gap-1.5 shadow-lg"
                  >
                    Proceder al Pago <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                  </button>
                </div>
              </div>
            </template>
          </div>
        </template>

        <!-- PASO 1: DATOS DE ENVÍO -->
        <template x-if="checkoutStep === 'datos'">
          <form @submit.prevent="checkoutStep = 'pago'" class="flex-1 flex flex-col justify-between overflow-hidden">
            <div class="flex-1 overflow-y-auto p-4 space-y-4 custom-scrollbar">
              <div class="flex items-center gap-2 border-b border-slate-800 pb-2 mb-2">
                <span class="bg-indigo-500/10 text-indigo-400 w-5 h-5 rounded-full flex items-center justify-center text-[10px] font-bold">1</span>
                <h3 class="text-sm font-bold text-slate-200">Destino de Entrega</h3>
              </div>

              <div>
                <label class="block text-[11px] text-slate-400 font-semibold mb-1 uppercase tracking-wider">Nombre del Titular</label>
                <input 
                  type="text" 
                  required
                  placeholder="Carlos Mendoza"
                  x-model="checkoutForm.nombre"
                  class="w-full bg-slate-950 border border-slate-850 rounded-xl py-2 px-3 text-xs text-slate-200 focus:outline-none focus:border-cyan-500" 
                />
              </div>

              <div>
                <label class="block text-[11px] text-slate-400 font-semibold mb-1 uppercase tracking-wider">Correo Electrónico</label>
                <input 
                  type="email" 
                  required
                  placeholder="carlos@ejemplo.com"
                  x-model="checkoutForm.email"
                  class="w-full bg-slate-950 border border-slate-850 rounded-xl py-2 px-3 text-xs text-slate-200 focus:outline-none focus:border-cyan-500" 
                />
              </div>

              <div>
                <label class="block text-[11px] text-slate-400 font-semibold mb-1 uppercase tracking-wider">Dirección Postal Completa</label>
                <textarea 
                  required
                  rows="3"
                  placeholder="Avenida Reforma 456, Depto 2B, Ciudad de México, México"
                  x-model="checkoutForm.direccion"
                  class="w-full bg-slate-950 border border-slate-850 rounded-xl py-2 px-3 text-xs text-slate-200 focus:outline-none focus:border-cyan-500 resize-none" 
                ></textarea>
              </div>
            </div>

            <div class="p-4 border-t border-slate-800 bg-slate-950/80 flex gap-2">
              <button
                type="button"
                @click="checkoutStep = null"
                class="flex-1 py-2.5 px-4 text-xs font-bold border border-slate-800 hover:bg-slate-900 text-slate-400 rounded-xl transition"
              >
                Atrás
              </button>
              <button
                type="submit"
                class="flex-1 py-2.5 px-4 text-xs font-bold bg-gradient-to-r from-cyan-500 to-indigo-600 text-white rounded-xl hover:opacity-95 transition flex items-center justify-center gap-1.5 shadow-lg"
              >
                Siguiente Paso <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
              </button>
            </div>
          </form>
        </template>

        <!-- PASO 2: PASARELA DE TARJETA -->
        <template x-if="checkoutStep === 'pago'">
          <form @submit.prevent="completarPagoSimulado()" class="flex-1 flex flex-col justify-between overflow-hidden">
            <div class="flex-1 overflow-y-auto p-4 space-y-4 custom-scrollbar">
              <div class="flex items-center gap-2 border-b border-slate-800 pb-2 mb-2">
                <span class="bg-indigo-500/10 text-indigo-400 w-5 h-5 rounded-full flex items-center justify-center text-[10px] font-bold">2</span>
                <h3 class="text-sm font-bold text-slate-200">Información Financiera</h3>
              </div>

              <!-- Tarjeta Virtual Estética -->
              <div class="bg-gradient-to-tr from-slate-950 to-slate-850 p-4 rounded-2xl border border-slate-800 space-y-3 shadow-xl">
                <div class="flex justify-between items-start">
                  <i data-lucide="credit-card" class="w-8 h-8 text-cyan-400"></i>
                  <span class="text-[10px] font-black tracking-wider text-slate-500 uppercase">SecureTecno</span>
                </div>
                <div class="pt-2">
                  <label class="block text-[8px] text-slate-500 font-bold uppercase tracking-wider mb-0.5">Número de Tarjeta</label>
                  <input 
                    type="text" 
                    required
                    pattern="\d{16}"
                    maxlength="16"
                    placeholder="4000 1234 5678 9010"
                    x-model="checkoutForm.tarjeta"
                    class="w-full bg-transparent border-b border-slate-850 focus:border-cyan-500 text-sm tracking-widest text-slate-200 focus:outline-none py-1" 
                  />
                </div>
                <div class="grid grid-cols-2 gap-4">
                  <div>
                    <label class="block text-[8px] text-slate-500 font-bold uppercase tracking-wider mb-0.5">Vencimiento</label>
                    <input 
                      type="text" 
                      required
                      placeholder="MM/AA"
                      maxlength="5"
                      x-model="checkoutForm.exp"
                      class="w-full bg-transparent border-b border-slate-850 focus:border-cyan-500 text-xs text-slate-200 focus:outline-none py-1" 
                    />
                  </div>
                  <div>
                    <label class="block text-[8px] text-slate-500 font-bold uppercase tracking-wider mb-0.5">CVC</label>
                    <input 
                      type="password" 
                      required
                      pattern="\d{3}"
                      maxlength="3"
                      placeholder="•••"
                      x-model="checkoutForm.cvc"
                      class="w-full bg-transparent border-b border-slate-850 focus:border-cyan-500 text-xs text-slate-200 focus:outline-none py-1" 
                    />
                  </div>
                </div>
              </div>

              <!-- Facturación Express -->
              <div class="bg-slate-950/60 p-3 rounded-xl border border-slate-850 text-slate-400 text-[10px] space-y-1">
                <p class="font-semibold text-slate-300">📋 Comprobante:</p>
                <p x-text="'• Comprador: ' + checkoutForm.nombre"></p>
                <p>• Costo de Envío: <span class="text-emerald-400 font-bold">Bonificado</span></p>
                <p class="font-bold text-slate-200 text-xs pt-1 border-t border-slate-900 mt-1 flex justify-between">
                  <span>Total Neto:</span>
                  <span x-text="'$' + calcularTotalPrecio() + ' USD'" class="text-cyan-400"></span>
                </p>
              </div>
            </div>

            <div class="p-4 border-t border-slate-800 bg-slate-950/80 flex gap-2">
              <button
                type="button"
                @click="checkoutStep = 'datos'"
                class="flex-1 py-2.5 px-4 text-xs font-bold border border-slate-800 hover:bg-slate-900 text-slate-400 rounded-xl transition"
              >
                Atrás
              </button>
              <button
                type="submit"
                class="flex-1 py-2.5 px-4 text-xs font-bold bg-gradient-to-r from-emerald-500 to-teal-600 text-white rounded-xl hover:opacity-95 transition flex items-center justify-center gap-1.5 shadow-lg shadow-emerald-500/15"
              >
                Finalizar Transacción <i data-lucide="check" class="w-3.5 h-3.5"></i>
              </button>
            </div>
          </form>
        </template>

        <!-- PASO 3: CONFIRMADO -->
        <template x-if="checkoutStep === 'confirmado'">
          <div class="flex-1 flex flex-col justify-between overflow-hidden">
            <div class="flex-1 overflow-y-auto p-6 flex flex-col items-center justify-center text-center space-y-4">
              <div class="w-20 h-20 bg-emerald-500/10 border border-emerald-400/30 rounded-full flex items-center justify-center shadow-lg animate-bounce">
                <i data-lucide="check" class="w-10 h-10 text-emerald-400"></i>
              </div>
              <div>
                <h3 class="text-lg font-black text-slate-100">Transacción Aprobada</h3>
                <p class="text-xs text-slate-400 mt-2 leading-relaxed">
                  ¡Gracias por comprar! Tu pedido ha sido enviado al laboratorio logístico. Revisa la ventana de conversación con el bot para obtener los detalles de envío.
                </p>
              </div>
            </div>

            <div class="p-4 border-t border-slate-800 bg-slate-950/80">
              <button
                @click="cerrarCheckoutCompleto()"
                class="w-full py-2.5 px-4 text-xs font-bold bg-gradient-to-r from-cyan-500 to-indigo-600 text-white rounded-xl hover:opacity-95 transition shadow-lg"
              >
                Volver a la Tienda
              </button>
            </div>
          </div>
        </template>

      </div>
    </div>
  </div>

  <script>
    // --- DATOS DEL CATÁLOGO ---
    const PRODUCTOS = [
      {
        id: 'p1',
        nombre: 'iPhone 15 Pro Max',
        tipo: 'telefono',
        marca: 'Apple',
        precio: 1199,
        imagen: 'https://images.unsplash.com/photo-1695048133142-1a20484d2569?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Pantalla Super Retina XDR de 6.7", chip A17 Pro, sistema de cámaras de titanio.',
        caracteristicas: { pantalla: '6.7"', ram: '8GB', almacenamiento: '256GB', bateria: '4441 mAh' },
        tags: ['alta gama', 'apple', 'ios', 'camara', 'premium']
      },
      {
        id: 'p2',
        nombre: 'Samsung Galaxy S24 Ultra',
        tipo: 'telefono',
        marca: 'Samsung',
        precio: 1299,
        imagen: 'https://images.unsplash.com/photo-1610945265064-0e34e5519bbf?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Pantalla QHD+ de 6.8", procesador Snapdragon 8 Gen 3 e inteligencia artificial integrada.',
        caracteristicas: { pantalla: '6.8"', ram: '12GB', almacenamiento: '512GB', bateria: '5000 mAh' },
        tags: ['alta gama', 'samsung', 'android', 'productividad', 'gaming']
      },
      {
        id: 'p3',
        nombre: 'Google Pixel 8 Pro',
        tipo: 'telefono',
        marca: 'Google',
        precio: 999,
        imagen: 'https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=300&q=80',
        descripcion: 'La experiencia definitiva de Android con procesamiento de fotografía computacional inteligente.',
        caracteristicas: { pantalla: '6.7"', ram: '12GB', almacenamiento: '128GB', bateria: '5050 mAh' },
        tags: ['alta gama', 'google', 'android', 'camara']
      },
      {
        id: 'p4',
        nombre: 'Xiaomi Redmi Note 13 Pro+',
        tipo: 'telefono',
        marca: 'Xiaomi',
        precio: 449,
        imagen: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Cámara de 200MP y carga ultra rápida de 120W para tener batería llena en 20 minutos.',
        caracteristicas: { pantalla: '6.67"', ram: '12GB', almacenamiento: '512GB', bateria: '5000 mAh' },
        tags: ['calidad-precio', 'xiaomi', 'android', 'barato']
      },
      {
        id: 'p5',
        nombre: 'Motorola Edge 50 Ultra',
        tipo: 'telefono',
        marca: 'Motorola',
        precio: 899,
        imagen: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Diseño elegante con trasera de cuero vegano y carga inalámbrica súper veloz.',
        caracteristicas: { pantalla: '6.7"', ram: '16GB', almacenamiento: '1TB', bateria: '4500 mAh' },
        tags: ['alta gama', 'motorola', 'android', 'diseno']
      },
      {
        id: 'p6',
        nombre: 'Samsung Galaxy A55 5G',
        tipo: 'telefono',
        marca: 'Samsung',
        precio: 399,
        imagen: 'https://images.unsplash.com/photo-1565630916779-e303be97b6f5?auto=format&fit=crop&w=300&q=80',
        descripcion: 'El rey de la gama media. Resistente al agua, pantalla súper nítida y gran batería.',
        caracteristicas: { pantalla: '6.6"', ram: '8GB', almacenamiento: '128GB', bateria: '5000 mAh' },
        tags: ['gama media', 'samsung', 'barato', 'duradero']
      },
      {
        id: 't1',
        nombre: 'iPad Pro M4',
        tipo: 'tablet',
        marca: 'Apple',
        precio: 1099,
        imagen: 'https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Espectacular pantalla Tandem OLED de última generación impulsada por el asombroso chip M4.',
        caracteristicas: { pantalla: '11"', ram: '8GB', almacenamiento: '256GB', bateria: '8000 mAh' },
        tags: ['alta gama', 'apple', 'ipados', 'diseno-grafico', 'premium']
      },
      {
        id: 't2',
        nombre: 'Samsung Galaxy Tab S9 Ultra',
        tipo: 'tablet',
        marca: 'Samsung',
        precio: 1199,
        imagen: 'https://images.unsplash.com/photo-1589739900243-4b52cd9b104e?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Pantalla masiva de 14.6" AMOLED perfecta para artistas digitales y multi-tarea.',
        caracteristicas: { pantalla: '14.6"', ram: '12GB', almacenamiento: '256GB', bateria: '11200 mAh' },
        tags: ['alta gama', 'samsung', 'android', 'productividad', 'pantalla-grande']
      },
      {
        id: 't3',
        nombre: 'iPad Air M2',
        tipo: 'tablet',
        marca: 'Apple',
        precio: 599,
        imagen: 'https://images.unsplash.com/photo-1585776245991-cf89dd7fc73a?auto=format&fit=crop&w=300&q=80',
        descripcion: 'El equilibrio de potencia y precio con chip M2 compatible con Apple Pencil Pro.',
        caracteristicas: { pantalla: '11"', ram: '8GB', almacenamiento: '128GB', bateria: '7600 mAh' },
        tags: ['calidad-precio', 'apple', 'ipados', 'estudio']
      },
      {
        id: 't4',
        nombre: 'Xiaomi Pad 6',
        tipo: 'tablet',
        marca: 'Xiaomi',
        precio: 329,
        imagen: 'https://images.unsplash.com/photo-1527698266440-12104e498b76?auto=format&fit=crop&w=300&q=80',
        descripcion: 'Pantalla fluida de 144Hz perfecta para ver videos, juegos y multimedia portátil.',
        caracteristicas: { pantalla: '11"', ram: '6GB', almacenamiento: '128GB', bateria: '8840 mAh' },
        tags: ['barato', 'xiaomi', 'android', 'multimedia', 'gaming']
      }
    ];

    // --- OPCIONES INICIALES DEL CHAT ---
    const OPCIONES_INICIALES = [
      { id: 'buscar_tel', texto: '📱 Ver Teléfonos', accion: 'telefono' },
      { id: 'buscar_tab', texto: '💻 Ver Tabletas', accion: 'tablet' },
      { id: 'presupuesto', texto: '💸 Buscar por Presupuesto', accion: 'presupuesto' },
      { id: 'ofertas', texto: '🔥 Ofertas Destacadas', accion: 'ofertas' },
    ];

    function shopApp() {
      return {
        // --- ESTADOS ---
        productos: PRODUCTOS,
        mensajes: [],
        inputMessage: '',
        carrito: [],
        mostrarCarrito: false,
        checkoutStep: null,
        
        // Filtros del catálogo
        filtroTipo: 'todos',
        filtroMarca: 'todas',
        rangoPrecio: 1500,
        busqueda: '',

        // Formulario de pago simulado
        checkoutForm: {
          nombre: '',
          email: '',
          direccion: '',
          tarjeta: '',
          exp: '',
          cvc: ''
        },

        // --- INICIALIZACIÓN ---
        init() {
          this.mensajes = [
            {
              id: 1,
              sender: 'bot',
              texto: '¡Hola! 👋 Soy **TecnoBot**, tu asesor experto en tecnología. 🤖✨\n\n¿Estás buscando un nuevo **teléfono** o una **tableta digital**? Cuéntame qué necesitas o selecciona una opción de abajo para empezar.',
              timestamp: this.obtenerHoraActual(),
              opciones: OPCIONES_INICIALES
            }
          ];
          // Ejecutar Lucide en cada renderizado de Alpine si es necesario
          this.$nextTick(() => { lucide.createIcons(); });
        },

        // --- MÉTODOS DEL CHAT ---
        obtenerHoraActual() {
          return new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        },

        formatearMensaje(texto) {
          // Reemplaza **texto** por <strong class="text-cyan-400">texto</strong>
          return texto.replace(/\*\*(.*?)\*\*/g, '<strong class="text-cyan-400 font-bold">$1</strong>');
        },

        agregarMensajeBot(texto, opciones = []) {
          setTimeout(() => {
            this.mensajes.push({
              id: Date.now(),
              sender: 'bot',
              texto: texto,
              timestamp: this.obtenerHoraActual(),
              opciones: opciones
            });
            this.scrollAlUltimo();
            this.$nextTick(() => { lucide.createIcons(); });
          }, 400);
        },

        scrollAlUltimo() {
          this.$nextTick(() => {
            const chatBox = document.getElementById('chat-box');
            if (chatBox) {
              chatBox.scrollTop = chatBox.scrollHeight;
            }
          });
        },

        enviarMensajeTexto() {
          const texto = this.inputMessage.trim();
          if (!texto) return;

          // Añadir mensaje del usuario
          this.mensajes.push({
            id: Date.now(),
            sender: 'user',
            texto: texto,
            timestamp: this.obtenerHoraActual()
          });
          this.inputMessage = '';
          this.scrollAlUltimo();

          // Procesamiento NLP básico en JS
          const query = texto.toLowerCase();

          if (query.includes('hola') || query.includes('buenos') || query.includes('tardes')) {
            this.agregarMensajeBot('¡Hola! 😄 ¿Te gustaría que te recomiende un dispositivo hoy? Dime qué presupuesto tienes o qué marca prefieres.', OPCIONES_INICIALES);
          } else if (query.includes('telefono') || query.includes('celular') || query.includes('movil')) {
            this.filtroTipo = 'telefono';
            this.agregarMensajeBot('¡Excelente! He filtrado nuestro catálogo para mostrarte solo **teléfonos**. 📱\n\n¿Qué tipo de gama o presupuesto buscas?', [
              { id: 'barato_tel', texto: '💸 Menos de $500', accion: 'precio_bajo_tel' },
              { id: 'premium_tel', texto: '💎 Gama Alta / Premium', accion: 'precio_alto_tel' }
            ]);
          } else if (query.includes('tablet') || query.includes('tableta') || query.includes('ipad')) {
            this.filtroTipo = 'tablet';
            this.agregarMensajeBot('¡Buenísimo! He filtrado las **tabletas**. 💻\n\n¿Cuál será el uso de tu nueva tableta?', [
              { id: 'estudio', texto: '📚 Estudiar / Notas', accion: 'estudio_tab' },
              { id: 'diseno', texto: '🎨 Dibujo / Diseño', accion: 'diseno_tab' }
            ]);
          } else if (query.includes('precio') || query.includes('barato') || query.includes('economico') || query.includes('presupuesto')) {
            this.agregarMensajeBot('¿Cuál es tu rango máximo de inversión? 💰', [
              { id: 'p_bajo', texto: 'Hasta $400', accion: 'presupuesto_400' },
              { id: 'p_medio', texto: 'Hasta $800', accion: 'presupuesto_800' },
              { id: 'p_alto', texto: 'Sin límite', accion: 'presupuesto_inf' }
            ]);
          } else if (query.includes('samsung')) {
            this.filtroMarca = 'Samsung';
            this.agregarMensajeBot('Te muestro los equipos **Samsung**. Pantallas de alta fidelidad y ecosistema versátil. ¿Qué te parecen?');
          } else if (query.includes('apple') || query.includes('iphone') || query.includes('ipad')) {
            this.filtroMarca = 'Apple';
            this.agregarMensajeBot('Mostrando dispositivos **Apple**. Máximo rendimiento y ecosistema iOS/iPadOS premium.');
          } else if (query.includes('carrito') || query.includes('comprar') || query.includes('pagar')) {
            if (this.carrito.length === 0) {
              this.agregarMensajeBot('Tu carrito está vacío. Añade algún dispositivo haciendo clic en "Añadir al Carrito" y luego escribe "pagar".');
            } else {
              this.mostrarCarrito = true;
              this.agregarMensajeBot('He abierto tu panel de pago seguro. 💳🛒');
            }
          } else {
            // Busqueda dinámica genérica en base al texto libre
            const encontrados = this.productos.filter(p => 
              p.nombre.toLowerCase().includes(query) || 
              p.descripcion.toLowerCase().includes(query) ||
              p.tags.some(t => t.includes(query))
            );

            if (encontrados.length > 0) {
              this.busqueda = query;
              this.agregarMensajeBot(`He encontrado **${encontrados.length}** equipos relacionados con tu búsqueda. Échales un vistazo en el catálogo. 👇`);
            } else {
              this.agregarMensajeBot('Lo siento, no pude encontrar exactamente eso. 😅 ¿Qué te parece si buscamos por categoría?', OPCIONES_INICIALES);
            }
          }
        },

        manejarAccionBoton(accion, textoBoton) {
          // Agregar mensaje del usuario simulando el clic
          this.mensajes.push({
            id: Date.now(),
            sender: 'user',
            texto: textoBoton,
            timestamp: this.obtenerHoraActual()
          });
          this.scrollAlUltimo();

          switch(accion) {
            case 'telefono':
              this.filtroTipo = 'telefono';
              this.filtroMarca = 'todas';
              this.agregarMensajeBot('¡Perfecto! Aquí tienes los **celulares** del catálogo. ¿Prefieres alguna marca en específico?', [
                { id: 'apple', texto: '🍏 Apple', accion: 'marca_apple' },
                { id: 'samsung', texto: '🔹 Samsung', accion: 'marca_samsung' },
                { id: 'xiaomi', texto: '🔸 Xiaomi', accion: 'marca_xiaomi' }
              ]);
              break;
            case 'tablet':
              this.filtroTipo = 'tablet';
              this.filtroMarca = 'todas';
              this.agregarMensajeBot('¡Excelente! Aquí tienes las **tabletas**. ¿Cuál es tu prioridad?', [
                { id: 'estudio', texto: '📚 Estudiar', accion: 'estudio_tab' },
                { id: 'diseno', texto: '🎨 Dibujar / Crear', accion: 'diseno_tab' },
                { id: 'multimedia', texto: '🍿 Ver Videos / Juegos', accion: 'media_tab' }
              ]);
              break;
            case 'presupuesto':
              this.agregarMensajeBot('Selecciona un rango de presupuesto sugerido: 💸', [
                { id: 'p_bajo', texto: 'Menos de $400', accion: 'presupuesto_400' },
                { id: 'p_medio', texto: 'Hasta $800', accion: 'presupuesto_800' },
                { id: 'p_inf', texto: 'Sin Límite', accion: 'presupuesto_inf' }
              ]);
              break;
            case 'ofertas':
              this.filtroTipo = 'todos';
              this.rangoPrecio = 500;
              this.agregarMensajeBot('🔥 ¡Estas son nuestras mejores ofertas por menos de **$500**! Calidad excepcional por tu dinero.');
              break;
            case 'marca_apple':
              this.filtroMarca = 'Apple';
              this.agregarMensajeBot('Filtrado por **Apple** 🍏. Los dispositivos más potentes y fluidos de la industria.');
              break;
            case 'marca_samsung':
              this.filtroMarca = 'Samsung';
              this.agregarMensajeBot('Filtrado por **Samsung** 🔹. Disfruta de la mejor tecnología AMOLED del mercado.');
              break;
            case 'marca_xiaomi':
              this.filtroMarca = 'Xiaomi';
              this.agregarMensajeBot('Filtrado por **Xiaomi** 🔸. Rendimiento asombroso con una gran duración de batería.');
              break;
            case 'precio_bajo_tel':
              this.filtroTipo = 'telefono';
              this.rangoPrecio = 500;
              this.agregarMensajeBot('Mostrando teléfonos inteligentes por menos de **$500**.');
              break;
            case 'precio_alto_tel':
              this.filtroTipo = 'telefono';
              this.rangoPrecio = 1500;
              this.agregarMensajeBot('Mostrando smartphones insignia de **gama alta**.');
              break;
            case 'estudio_tab':
              this.filtroTipo = 'tablet';
              this.busqueda = 'estudio';
              this.agregarMensajeBot('Te recomiendo equipos como la **Lenovo Tab P12** o el **iPad Air M2**, perfectos para apuntes digitales.');
              break;
            case 'diseno_tab':
              this.filtroTipo = 'tablet';
              this.busqueda = 'diseno-grafico';
              this.agregarMensajeBot('Para ilustradores profesionales, el **iPad Pro M4** con pantalla Tandem OLED o la **Galaxy Tab S9 Ultra** son insuperables.');
              break;
            case 'media_tab':
              this.filtroTipo = 'tablet';
              this.busqueda = 'multimedia';
              this.agregarMensajeBot('Para series y juegos, la **Xiaomi Pad 6** con pantalla de 144Hz es la compra más inteligente del año.');
              break;
            case 'presupuesto_400':
              this.rangoPrecio = 400;
              this.agregarMensajeBot('Catálogo filtrado por menos de **$400**.');
              break;
            case 'presupuesto_800':
              this.rangoPrecio = 800;
              this.agregarMensajeBot('Catálogo filtrado por menos de **$800**.');
              break;
            case 'presupuesto_inf':
              this.rangoPrecio = 1500;
              this.agregarMensajeBot('Mostrando toda la colección premium sin límites.');
              break;
            case 'reiniciar':
              this.limpiarFiltros();
              this.agregarMensajeBot('Todos los filtros del catálogo han sido reiniciados.');
              break;
            default:
              this.agregarMensajeBot('¿Hay algo más en lo que pueda asesorarte?');
          }
        },

        reiniciarConversacion() {
          this.init();
        },

        // --- SISTEMA DE CARRITO ---
        agregarAlCarrito(producto) {
          const itemExistente = this.carrito.find(item => item.id === producto.id);
          if (itemExistente) {
            itemExistente.cantidad++;
          } else {
            this.carrito.push({ ...producto, cantidad: 1 });
          }

          // Respuesta interactiva del chatbot
          this.agregarMensajeBot(`🛒 ¡He añadido el **${producto.nombre}** al carrito de compras!\n\n¿Quieres proceder con la orden de pago o seguir viendo más productos?`, [
            { id: 'ver_carro', texto: '🛍️ Ver Carrito y Pagar', accion: 'ver_carrito' },
            { id: 'seguir', texto: '👀 Seguir mirando', accion: 'seguir' }
          ]);
        },

        eliminarDelCarrito(id) {
          this.carrito = this.carrito.filter(item => item.id !== id);
        },

        vaciarCarrito() {
          this.carrito = [];
        },

        calcularTotalItems() {
          return this.carrito.reduce((acc, item) => acc + item.cantidad, 0);
        },

        calcularTotalPrecio() {
          return this.carrito.reduce((acc, item) => acc + (item.precio * item.cantidad), 0);
        },

        // --- PROCESO DE CHECKOUT ---
        completarPagoSimulado() {
          this.checkoutStep = 'confirmado';
          
          this.agregarMensajeBot(`🎉 ¡Compra Completada con Éxito, **${this.checkoutForm.nombre}**!\n\nHemos despachado tu pedido con destino a: **${this.checkoutForm.direccion}**.\n\nEnviamos la factura y el número de seguimiento a tu correo: **${this.checkoutForm.email}**.\n\n🚚 ¡Tu dispositivo llegará en un lapso de 24 a 48 horas! Gracias por confiar en Tecno-Genius.`);
          
          // Limpieza de datos post compra
          this.carrito = [];
        },

        cerrarCheckoutCompleto() {
          this.checkoutStep = null;
          this.mostrarCarrito = false;
          this.checkoutForm = { nombre: '', email: '', direccion: '', tarjeta: '', exp: '', cvc: '' };
        },

        // --- FILTRADOS DE PRODUCTOS EN TIEMPO REAL ---
        productosFiltrados() {
          return this.productos.filter(p => {
            const cumpleTipo = this.filtroTipo === 'todos' ? true : p.tipo === this.filtroTipo;
            const cumpleMarca = this.filtroMarca === 'todas' ? true : p.marca === this.filtroMarca;
            const cumplePrecio = p.precio <= this.rangoPrecio;
            const cumpleBusqueda = this.busqueda === '' ? true : (
              p.nombre.toLowerCase().includes(this.busqueda.toLowerCase()) ||
              p.descripcion.toLowerCase().includes(this.busqueda.toLowerCase()) ||
              p.tags.some(t => t.toLowerCase().includes(this.busqueda.toLowerCase()))
            );

            return cumpleTipo && cumpleMarca && cumplePrecio && cumpleBusqueda;
          });
        },

        filtrosActivos() {
          return this.filtroTipo !== 'todos' || this.filtroMarca !== 'todas' || this.rangoPrecio < 1500 || this.busqueda !== '';
        },

        limpiarFiltros() {
          this.filtroTipo = 'todos';
          this.filtroMarca = 'todas';
          this.rangoPrecio = 1500;
          this.busqueda = '';
        }
      }
    }
  </script>
</body>
</html>