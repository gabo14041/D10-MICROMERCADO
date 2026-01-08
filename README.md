# D10-MICROMERCADO

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>D10 MICROMERCADO</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #4CAF50;
            color: white;
            text-align: center;
            padding: 20px;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        .product {
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 5px;
            padding: 15px;
            margin: 10px;
            display: inline-block;
            width: 300px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .product img {
            max-width: 100%;
            height: auto;
        }
        .edit-section {
            margin-top: 20px;
            background-color: #fff;
            padding: 20px;
            border-radius: 5px;
        }
        button {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 10px;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <header>
        <h1>D10 MICROMERCADO</h1>
        <p>Tu micromercado de confianza - ¡Productos frescos y a buen precio!</p>
    </header>
    
    <div class="container">
        <h2>Productos Disponibles</h2>
        <div id="products">
            <!-- Aquí puedes agregar productos manualmente editando el HTML -->
            <div class="product">
                <img src="https://via.placeholder.com/300x200?text=Producto+1" alt="Producto 1">
                <h3>Leche</h3>
                <p>Precio: $2.50</p>
                <p>Descripción: Leche fresca de vaca.</p>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/300x200?text=Producto+2" alt="Producto 2">
                <h3>Pan</h3>
                <p>Precio: $1.00</p>
                <p>Descripción: Pan integral recién horneado.</p>
            </div>
            <!-- Agrega más productos copiando y pegando este bloque -->
        </div>
        
        <div class="edit-section">
            <h2>Editar Productos (Acceso Básico)</h2>
            <p>Para editar, abre este archivo en un editor de texto y modifica el HTML. Para algo más avanzado, usa una plataforma como Shopify.</p>
            <form id="add-product-form">
                <label for="name">Nombre del Producto:</label><br>
                <input type="text" id="name" required><br><br>
                <label for="price">Precio:</label><br>
                <input type="text" id="price" required><br><br>
                <label for="description">Descripción:</label><br>
                <textarea id="description" required></textarea><br><br>
                <button type="submit">Agregar Producto</button>
            </form>
        </div>
    </div>

    <script>
        // JavaScript básico para agregar productos dinámicamente (se guarda solo en la sesión del navegador)
        document.getElementById('add-product-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('name').value;
            const price = document.getElementById('price').value;
            const description = document.getElementById('description').value;
            
            const productDiv = document.createElement('div');
            productDiv.className = 'product';
            productDiv.innerHTML = `
                <img src="https://via.placeholder.com/300x200?text=${encodeURIComponent(name)}" alt="${name}">
                <h3>${name}</h3>
                <p>Precio: $${price}</p>
                <p>Descripción: ${description}</p>
            `;
            
            document.getElementById('products').appendChild(productDiv);
            
            // Limpiar formulario
            document.getElementById('add-product-form').reset();
        });
    </script>
</body>
</html>