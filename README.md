<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Institución Educativa Virtual</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background:#f4f6f9;
}

/* HEADER */
header{
    background:linear-gradient(135deg,#00416A,#007991);
    color:white;
    padding:20px;
    text-align:center;
}

header img{
    width:80px;
}

nav{
    background:#00334d;
    padding:10px;
    text-align:center;
}

nav a{
    color:white;
    margin:15px;
    text-decoration:none;
    font-weight:bold;
}

nav a:hover{
    color:#00d4ff;
}

/* HERO */
.hero{
    padding:60px 20px;
    text-align:center;
    background:white;
    animation:fade 1.5s ease-in-out;
}

.hero h1{
    font-size:40px;
    color:#00334d;
}

.hero p{
    font-size:18px;
    color:#555;
}

.btn{
    padding:12px 25px;
    background:#007991;
    color:white;
    border:none;
    border-radius:8px;
    cursor:pointer;
    margin-top:20px;
    transition:0.3s;
}

.btn:hover{
    background:#005f73;
    transform:scale(1.05);
}

/* SECCIONES */
.section{
    padding:50px 20px;
    text-align:center;
}

.cards{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
}

.card{
    background:white;
    width:250px;
    padding:20px;
    border-radius:10px;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

footer{
    background:#00334d;
    color:white;
    text-align:center;
    padding:15px;
}

/* Animación */
@keyframes fade{
    from{opacity:0; transform:translateY(-20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<header>
    <img src="https://cdn-icons-png.flaticon.com/512/3135/3135755.png">
    <h2>Institución Educativa Virtual</h2>
    <p>Educación con excelencia</p>
</header>

<nav>
    <a href="#">Inicio</a>
    <a href="#">Guías</a>
    <a href="#">Noticias</a>
    <a href="#">Contacto</a>
</nav>

<section class="hero">
    <h1>Bienvenidos a Nuestra Plataforma</h1>
    <p>Aquí podrás encontrar todas las guías escolares actualizadas.</p>
    <button class="btn" onclick="alert('Próximamente sección de guías')">
        Ver Guías
    </button>
</section>

<section class="section">
    <h2>Nuestros Servicios</h2>
    <div class="cards">
        <div class="card">
            <h3>Guías PDF</h3>
            <p>Descarga las guías organizadas por grado y materia.</p>
        </div>
        <div class="card">
            <h3>Comunicados</h3>
            <p>Mantente informado con noticias escolares.</p>
        </div>
        <div class="card">
            <h3>Soporte</h3>
            <p>Contacta con administración académica.</p>
        </div>
    </div>
</section>

<footer>
    © 2026 Institución Educativa Virtual | Todos los derechos reservados
</footer>

</body>
</html>
