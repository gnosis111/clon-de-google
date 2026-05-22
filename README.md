<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Buscador a Google</title>
</head>
<body>

    <h2>Mi Buscador Personalizado</h2>
    
    <input type="text" id="busqueda" placeholder="Escribe aquí...">
    <button id="btnBuscar">Buscar en Google</button>

    <script>
        // 1. Obtener los elementos del HTML
        const inputBusqueda = document.getElementById('busqueda');
        const botonBuscar = document.getElementById('btnBuscar');

        // 2. Función que realiza la redirección
        function redireccionarAGoogle() {
            const textoUsuario = inputBusqueda.value.trim(); // .trim() elimina espacios vacíos al inicio y final

            // Validamos que el usuario haya escrito algo
            if (textoUsuario !== "") {
                // Usamos Template Literals (``) para armar la URL dinámicamente
                window.location.href = `https://www.google.com/search?q=${encodeURIComponent(textoUsuario)}`;
            } else {
                alert("Por favor, escribe algo antes de buscar.");
            }
        }

        // 3. Evento para el Click del Botón
        botonBuscar.addEventListener('click', redireccionarAGoogle);

        // 4. Evento para la tecla Enter en el Input
        inputBusqueda.addEventListener('keydown', function(event) {
            if (event.key === 'Enter') {
                redireccionarAGoogle();
            }
        });
    </script>

</body>
</html>
