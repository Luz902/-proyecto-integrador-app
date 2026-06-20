<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mi App CRUD - Firebase</title>
    
    <!-- ===== SCRIPTS DE FIREBASE ===== -->
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
    
    <style>
        /* ===== ESTILOS DE LA APP ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #f0f2f5;
            padding: 0;
            margin: 0;
            min-height: 100vh;
        }
        
        /* ===== HEADER ===== */
        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px 16px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        
        .header h1 {
            font-size: 22px;
            font-weight: 600;
            letter-spacing: 0.5px;
        }
        
        .header p {
            font-size: 13px;
            opacity: 0.85;
            margin-top: 4px;
        }
        
        /* ===== CONTENEDOR PRINCIPAL ===== */
        .container {
            max-width: 480px;
            margin: 0 auto;
            padding: 16px 16px 100px 16px;
        }
        
        /* ===== TARJETA DE PRODUCTO ===== */
        .product-card {
            background: white;
            border-radius: 14px;
            padding: 16px 18px;
            margin-bottom: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            border-left: 5px solid #667eea;
            transition: all 0.2s ease;
            cursor: pointer;
            position: relative;
        }
        
        .product-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.12);
        }
        
        .product-card.inactivo {
            border-left-color: #e74c3c;
            opacity: 0.7;
        }
        
        .product-card .nombre {
            font-size: 18px;
            font-weight: 600;
            color: #2d3748;
        }
        
        .product-card .descripcion {
            font-size: 14px;
            color: #718096;
            margin-top: 4px;
        }
        
        .product-card .precio {
            font-size: 16px;
            font-weight: 700;
            color: #48bb78;
            margin-top: 6px;
        }
        
        .product-card .fecha {
            font-size: 12px;
            color: #a0aec0;
            margin-top: 4px;
        }
        
        .product-card .estado-badge {
            display: inline-block;
            font-size: 11px;
            padding: 2px 12px;
            border-radius: 20px;
            margin-top: 6px;
            font-weight: 600;
            text-transform: uppercase;
        }
        
        .estado-badge.activo {
            background: #c6f6d5;
            color: #276749;
        }
        
        .estado-badge.inactivo {
            background: #fed7d7;
            color: #9b2c2c;
        }
        
        /* ===== BOTONES DE ACCIÓN EN TARJETA ===== */
        .card-actions {
            display: flex;
            gap: 8px;
            margin-top: 10px;
            justify-content: flex-end;
        }
        
        .btn-edit, .btn-delete {
            padding: 6px 16px;
            border: none;
            border-radius: 8px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .btn-edit {
            background: #ebf8ff;
            color: #2b6cb0;
        }
        
        .btn-edit:hover {
            background: #bee3f8;
        }
        
        .btn-delete {
            background: #fff5f5;
            color: #c53030;
        }
        
        .btn-delete:hover {
            background: #fed7d7;
        }
        
        /* ===== BOTÓN FLOTANTE ===== */
        .fab {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 64px;
            height: 64px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50%;
            font-size: 36px;
            font-weight: 300;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
            transition: all 0.3s ease;
            z-index: 200;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .fab:hover {
            transform: scale(1.1);
            box-shadow: 0 8px 30px rgba(102, 126, 234, 0.6);
        }
        
        /* ===== MODAL ===== */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(4px);
            z-index: 300;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .modal-overlay.active {
            display: flex;
        }
        
        .modal {
            background: white;
            border-radius: 20px;
            padding: 28px 24px;
            max-width: 400px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
        }
        
        @keyframes slideUp {
            from {
                transform: translateY(40px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        .modal h2 {
            font-size: 20px;
            color: #2d3748;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .modal label {
            font-size: 13px;
            font-weight: 600;
            color: #4a5568;
            display: block;
            margin-bottom: 4px;
        }
        
        .modal input, .modal textarea, .modal select {
            width: 100%;
            padding: 10px 14px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 14px;
            margin-bottom: 14px;
            transition: all 0.2s;
            font-family: inherit;
        }
        
        .modal input:focus, .modal textarea:focus, .modal select:focus {
            border-color: #667eea;
            outline: none;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
        }
        
        .modal textarea {
            min-height: 60px;
            resize: vertical;
        }
        
        .modal-actions {
            display: flex;
            gap: 10px;
            margin-top: 8px;
        }
        
        .modal-actions button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .btn-save {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        
        .btn-save:hover {
            opacity: 0.85;
        }
        
        .btn-cancel {
            background: #e2e8f0;
            color: #4a5568;
        }
        
        .btn-cancel:hover {
            background: #cbd5e0;
        }
        
        .btn-save-edit {
            background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
            color: white;
        }
        
        .btn-save-edit:hover {
            opacity: 0.85;
        }
        
        /* ===== MENSAJE VACÍO ===== */
        .empty-message {
            text-align: center;
            padding: 60px 20px;
            color: #a0aec0;
        }
        
        .empty-message .icon {
            font-size: 64px;
            margin-bottom: 16px;
        }
        
        .empty-message p {
            font-size: 16px;
        }
        
        /* ===== CONTADOR ===== */
        .counter {
            text-align: center;
            font-size: 13px;
            color: #a0aec0;
            padding: 12px;
            background: white;
            border-radius: 10px;
            margin-bottom: 16px;
            box-shadow: 0 1px 4px rgba(0,0,0,0.04);
        }
        
        .counter span {
            font-weight: 700;
            color: #667eea;
        }
        
        /* ===== SCROLLBAR ===== */
        ::-webkit-scrollbar {
            width: 4px;
        }
        
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        
        ::-webkit-scrollbar-thumb {
            background: #cbd5e0;
            border-radius: 10px;
        }
        
        /* ===== RESPONSIVE ===== */
        @media (max-width: 480px) {
            .header h1 {
                font-size: 18px;
            }
            .modal {
                padding: 20px 16px;
            }
            .fab {
                width: 56px;
                height: 56px;
                font-size: 30px;
                bottom: 20px;
                right: 20px;
            }
        }
    </style>
</head>
<body>

<!-- ===== HEADER ===== -->
<header class="header">
    <h1>📦 Mi App CRUD</h1>
    <p>Gestión de productos con Firebase</p>
</header>

<!-- ===== CONTENEDOR ===== -->
<div class="container" id="appContainer">
    
    <!-- Contador -->
    <div class="counter" id="counter">
        📊 Total de productos: <span id="totalCount">0</span>
    </div>
    
    <!-- Lista de productos -->
    <div id="productList">
        <!-- Los productos se cargan aquí -->
    </div>
</div>

<!-- ===== BOTÓN FLOTANTE ===== -->
<button class="fab" id="btnAdd" title="Agregar producto">+</button>

<!-- ===== MODAL ===== -->
<div class="modal-overlay" id="modalOverlay">
    <div class="modal">
        <h2 id="modalTitle">Agregar Producto</h2>
        
        <label for="inputNombre">Nombre</label>
        <input type="text" id="inputNombre" placeholder="Ej: Producto A">
        
        <label for="inputDescripcion">Descripción</label>
        <textarea id="inputDescripcion" placeholder="Descripción del producto"></textarea>
        
        <label for="inputPrecio">Precio</label>
        <input type="number" id="inputPrecio" placeholder="0.00" step="0.01">
        
        <label for="inputFecha">Fecha</label>
        <input type="date" id="inputFecha">
        
        <label for="inputEstado">Estado</label>
        <select id="inputEstado">
            <option value="activo">Activo</option>
            <option value="inactivo">Inactivo</option>
        </select>
        
        <div class="modal-actions">
            <button class="btn-cancel" id="btnCancel">Cancelar</button>
            <button class="btn-save" id="btnSave">Guardar</button>
        </div>
        
        <!-- Este botón es para edición (se oculta por defecto) -->
        <button class="btn-save-edit" id="btnUpdate" style="display:none; width:100%; margin-top:10px;">Actualizar</button>
    </div>
</div>

<!-- ===== JAVASCRIPT ===== -->
<script>
    // ============================================================
    // ===== CONFIGURACIÓN DE FIREBASE =====
    // ============================================================
    // 🔴 ¡¡¡REEMPLAZA ESTOS DATOS CON LOS TUYOS!!!
    // Ve a Firebase Console → Configuración del proyecto → Tus apps
    // Copia el firebaseConfig y pégalo aquí
    // ============================================================
    
    const firebaseConfig = {
        apiKey: "TU_API_KEY",
        authDomain: "TU_PROYECTO.firebaseapp.com",
        databaseURL: "https://TU_PROYECTO-default-rtdb.firebaseio.com",
        projectId: "TU_PROYECTO",
        storageBucket: "TU_PROYECTO.appspot.com",
        messagingSenderId: "TU_MESSAGING_SENDER_ID",
        appId: "TU_APP_ID"
    };
    
    // ===== INICIALIZAR FIREBASE =====
    firebase.initializeApp(firebaseConfig);
    const database = firebase.database();
    const dbRef = database.ref('registros');
    
    // ============================================================
    // ===== VARIABLES GLOBALES =====
    // ============================================================
    let editingKey = null;  // ID del producto que se está editando
    
    // ============================================================
    // ===== REFERENCIAS A ELEMENTOS DEL DOM =====
    // ============================================================
    const productList = document.getElementById('productList');
    const totalCount = document.getElementById('totalCount');
    const modalOverlay = document.getElementById('modalOverlay');
    const modalTitle = document.getElementById('modalTitle');
    const inputNombre = document.getElementById('inputNombre');
    const inputDescripcion = document.getElementById('inputDescripcion');
    const inputPrecio = document.getElementById('inputPrecio');
    const inputFecha = document.getElementById('inputFecha');
    const inputEstado = document.getElementById('inputEstado');
    const btnAdd = document.getElementById('btnAdd');
    const btnSave = document.getElementById('btnSave');
    const btnUpdate = document.getElementById('btnUpdate');
    const btnCancel = document.getElementById('btnCancel');
    
    // ============================================================
    // ===== FUNCIÓN: LEER PRODUCTOS (READ) =====
    // ============================================================
    function loadProducts() {
        dbRef.on('value', (snapshot) => {
            const data = snapshot.val();
            productList.innerHTML = '';
            
            if (!data) {
                productList.innerHTML = `
                    <div class="empty-message">
                        <div class="icon">📭</div>
                        <p>No hay productos registrados</p>
                        <p style="font-size:13px; margin-top:8px;">Presiona el botón + para agregar</p>
                    </div>
                `;
                totalCount.textContent = '0';
                return;
            }
            
            // Convertir objeto a array y ordenar
            const keys = Object.keys(data);
            totalCount.textContent = keys.length;
            
            // Mostrar cada producto
            keys.forEach((key) => {
                const product = data[key];
                const card = document.createElement('div');
                card.className = `product-card ${product.estado || 'activo'}`;
                
                card.innerHTML = `
                    <div class="nombre">${product.nombre || 'Sin nombre'}</div>
                    <div class="descripcion">${product.descripcion || 'Sin descripción'}</div>
                    <div class="precio">$${product.precio ? product.precio.toFixed(2) : '0.00'}</div>
                    <div class="fecha">📅 ${product.fecha || 'Sin fecha'}</div>
                    <span class="estado-badge ${product.estado || 'activo'}">${product.estado || 'activo'}</span>
                    <div class="card-actions">
                        <button class="btn-edit" onclick="editProduct('${key}')">✏️ Editar</button>
                        <button class="btn-delete" onclick="deleteProduct('${key}')">🗑️ Eliminar</button>
                    </div>
                `;
                
                productList.appendChild(card);
            });
        });
    }
    
    // ============================================================
    // ===== FUNCIÓN: CREAR PRODUCTO (CREATE) =====
    // ============================================================
    function addProduct() {
        const nombre = inputNombre.value.trim();
        const descripcion = inputDescripcion.value.trim();
        const precio = parseFloat(inputPrecio.value);
        const fecha = inputFecha.value;
        const estado = inputEstado.value;
        
        // Validaciones
        if (!nombre) {
            alert('⚠️ El nombre es obligatorio');
            return;
        }
        if (!descripcion) {
            alert('⚠️ La descripción es obligatoria');
            return;
        }
        if (isNaN(precio) || precio < 0) {
            alert('⚠️ Ingresa un precio válido');
            return;
        }
        if (!fecha) {
            alert('⚠️ Selecciona una fecha');
            return;
        }
        
        // Crear nuevo producto
        const newProduct = {
            nombre: nombre,
            descripcion: descripcion,
            precio: precio,
            fecha: fecha,
            estado: estado
        };
        
        // Guardar en Firebase
        dbRef.push(newProduct)
            .then(() => {
                clearForm();
                closeModal();
                alert('✅ Producto agregado correctamente');
            })
            .catch((error) => {
                alert('❌ Error al agregar: ' + error.message);
            });
    }
    
    // ============================================================
    // ===== FUNCIÓN: ACTUALIZAR PRODUCTO (UPDATE) =====
    // ============================================================
    function updateProduct() {
        if (!editingKey) {
            alert('⚠️ No hay producto seleccionado para editar');
            return;
        }
        
        const nombre = inputNombre.value.trim();
        const descripcion = inputDescripcion.value.trim();
        const precio = parseFloat(inputPrecio.value);
        const fecha = inputFecha.value;
        const estado = inputEstado.value;
        
        // Validaciones
        if (!nombre) {
            alert('⚠️ El nombre es obligatorio');
            return;
        }
        if (!descripcion) {
            alert('⚠️ La descripción es obligatoria');
            return;
        }
        if (isNaN(precio) || precio < 0) {
            alert('⚠️ Ingresa un precio válido');
            return;
        }
        if (!fecha) {
            alert('⚠️ Selecciona una fecha');
            return;
        }
        
        // Actualizar en Firebase
        const updates = {
            nombre: nombre,
            descripcion: descripcion,
            precio: precio,
            fecha: fecha,
            estado: estado
        };
        
        dbRef.child(editingKey).update(updates)
            .then(() => {
                clearForm();
                closeModal();
                editingKey = null;
                alert('✅ Producto actualizado correctamente');
            })
            .catch((error) => {
                alert('❌ Error al actualizar: ' + error.message);
            });
    }
    
    // ============================================================
    // ===== FUNCIÓN: ELIMINAR PRODUCTO (DELETE) =====
    // ============================================================
    function deleteProduct(key) {
        if (confirm('⚠️ ¿Estás seguro de eliminar este producto?')) {
            dbRef.child(key).remove()
                .then(() => {
                    alert('🗑️ Producto eliminado');
                })
                .catch((error) => {
                    alert('❌ Error al eliminar: ' + error.message);
                });
        }
    }
    
    // ============================================================
    // ===== FUNCIÓN: EDITAR (carga datos en el modal) =====
    // ============================================================
    function editProduct(key) {
        dbRef.child(key).once('value', (snapshot) => {
            const product = snapshot.val();
            if (product) {
                editingKey = key;
                inputNombre.value = product.nombre || '';
                inputDescripcion.value = product.descripcion || '';
                inputPrecio.value = product.precio || '';
                inputFecha.value = product.fecha || '';
                inputEstado.value = product.estado || 'activo';
                
                modalTitle.textContent = '✏️ Editar Producto';
                btnSave.style.display = 'none';
                btnUpdate.style.display = 'block';
                openModal();
            }
        });
    }
    
    // ============================================================
    // ===== FUNCIONES: MODAL =====
    // ============================================================
    function openModal() {
        modalOverlay.classList.add('active');
    }
    
    function closeModal() {
        modalOverlay.classList.remove('active');
        clearForm();
        editingKey = null;
        modalTitle.textContent = 'Agregar Producto';
        btnSave.style.display = 'block';
        btnUpdate.style.display = 'none';
    }
    
    function clearForm() {
        inputNombre.value = '';
        inputDescripcion.value = '';
        inputPrecio.value = '';
        inputFecha.value = '';
        inputEstado.value = 'activo';
    }
    
    // ============================================================
    // ===== EVENTOS =====
    // ============================================================
    
    // Abrir modal para agregar
    btnAdd.addEventListener('click', () => {
        clearForm();
        modalTitle.textContent = '➕ Agregar Producto';
        btnSave.style.display = 'block';
        btnUpdate.style.display = 'none';
        openModal();
    });
    
    // Guardar (CREATE)
    btnSave.addEventListener('click', addProduct);
    
    // Actualizar (UPDATE)
    btnUpdate.addEventListener('click', updateProduct);
    
    // Cancelar
    btnCancel.addEventListener('click', closeModal);
    
    // Cerrar modal al hacer clic en el fondo
    modalOverlay.addEventListener('click', (e) => {
        if (e.target === modalOverlay) {
            closeModal();
        }
    });
    
    // ============================================================
    // ===== INICIAR LA APP =====
    // ============================================================
    loadProducts();
    
    console.log('🚀 App CRUD con Firebase iniciada correctamente');
    console.log('📦 Conectado a:', firebaseConfig.databaseURL);
</script>

</body>
</html># 📱 Proyecto Integrador - App Móvil CRUD

## 📝 Descripción
Aplicación móvil que implementa un **CRUD** (Crear, Leer, Actualizar, Borrar) conectada a **Firebase Realtime Database** como servicio en la nube.

---

## 🛠️ Tecnologías Utilizadas
| Tecnología | Descripción |
|------------|-------------|
| **Firebase Realtime Database** | Base de datos en la nube para almacenar los registros |
| **HTML5** | Estructura de la aplicación |
| **CSS3** | Estilos y diseño responsive (como app móvil) |
| **JavaScript** | Lógica de la aplicación y conexión a Firebase |
| **StackBlitz** | Entorno de desarrollo en línea |
| **GitHub** | Control de versiones y repositorio |

---

## ✨ Características (CRUD)

| Operación | Descripción | Función en el código |
|-----------|-------------|---------------------|
| **CREATE** | Agregar nuevos productos a la base de datos | `addProduct()` |
| **READ** | Mostrar lista de productos desde Firebase | `loadProducts()` |
| **UPDATE** | Editar productos existentes | `updateProduct()` |
| **DELETE** | Eliminar productos de la base de datos | `deleteProduct()` |

---

## 🗂️ Estructura de la Base de Datos

```json
{
  "registros": {
    "registro1": {
      "nombre": "Producto A",
      "descripcion": "Primer producto de prueba",
      "precio": 150.50,
      "fecha": "2026-06-20",
      "estado": "activo"
    },
    "registro2": {
      "nombre": "Producto B",
      "descripcion": "Segundo producto de prueba",
      "precio": 200.00,
      "fecha": "2026-06-21",
      "estado": "inactivo"
    },
    "registro3": {
      "nombre": "Producto C",
      "descripcion": "Tercer producto de prueba",
      "precio": 75.25,
      "fecha": "2026-06-22",
      "estado": "activo"
    }
  }
}