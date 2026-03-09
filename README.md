!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pastel & Seda | Boutique de Repostería</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --rosa-claro: #fff0f3;
            --rosa-medio: #ffccd5;
            --rosa-fuerte: #ff4d6d;
            --menta: #e8f5e9;
            --crema: #faf9f6;
            --cafe: #4a4e69;
            --blanco: #ffffff;
            --azul-pastel: #e3f2fd;
            --lavanda: #f3e5f5;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--crema);
            color: var(--cafe);
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* Navbar */
        nav {
            background: var(--blanco);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            color: var(--rosa-fuerte);
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            gap: 1.2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--cafe);
            font-weight: 500;
            transition: color 0.3s;
            font-size: 0.85rem;
        }

        .nav-links a:hover {
            color: var(--rosa-fuerte);
        }

        /* Hero Section */
        .hero {
            background-color: var(--rosa-claro);
            padding: 5rem 5%;
            text-align: center;
            background-image: radial-gradient(var(--rosa-medio) 1px, transparent 1px);
            background-size: 40px 40px;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            margin-bottom: 1rem;
            color: var(--cafe);
        }

        /* Contenedores */
        .shop-container {
            max-width: 1250px;
            margin: 4rem auto;
            padding: 0 1.5rem;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3.5rem;
            position: relative;
            color: var(--cafe);
        }

        .section-title::after {
            content: '';
            width: 80px;
            height: 3px;
            background: var(--rosa-fuerte);
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2.5rem;
            margin-bottom: 7rem;
        }

        /* Tarjetas */
        .product-card {
            background: var(--blanco);
            border-radius: 25px;
            overflow: hidden;
            border: 1px solid var(--rosa-claro);
            transition: all 0.4s ease;
            display: flex;
            flex-direction: column;
            box-shadow: 0 5px 15px rgba(0,0,0,0.02);
        }

        .product-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 20px 40px rgba(255, 77, 109, 0.12);
        }

        .img-wrapper {
            position: relative;
            height: 240px;
            overflow: hidden;
        }

        .product-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .product-card:hover .product-img {
            transform: scale(1.1);
        }

        .product-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--menta);
            color: #2e7d32;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            z-index: 10;
        }

        .product-content {
            padding: 1.5rem;
            flex-grow: 1;
        }

        .product-title {
            font-family: 'Playfair Display', serif;
            font-size: 1.35rem;
            margin-bottom: 0.5rem;
            color: var(--cafe);
        }

        .specs-table {
            width: 100%;
            background: var(--crema);
            padding: 0.8rem;
            border-radius: 12px;
            margin: 1rem 0;
            font-size: 0.75rem;
        }

        .spec-row {
            display: flex;
            justify-content: space-between;
            padding: 5px 0;
            border-bottom: 1px solid rgba(0,0,0,0.04);
        }

        .spec-label { font-weight: 600; color: var(--rosa-fuerte); }

        .price-tag {
            font-size: 1.4rem;
            font-weight: 600;
            color: var(--cafe);
            margin-bottom: 1.2rem;
            display: block;
        }

        .btn-buy {
            width: 100%;
            padding: 0.9rem;
            background: var(--rosa-fuerte);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 0.9rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-buy:hover { background: #ff1a4a; letter-spacing: 1px; }

        footer {
            background: var(--cafe);
            color: var(--crema);
            padding: 4rem 5% 2rem;
            text-align: center;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            .nav-links { display: none; }
            .products-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#" class="logo">Pastel & Seda</a>
        <div class="nav-links">
            <a href="#entremets">Alta Pastelería</a>
            <a href="#pan-dulce">Pan Dulce</a>
            <a href="#pays">Pays & Tartas</a>
            <a href="#galletas">Galletas</a>
            <a href="#bebidas">Bebidas</a>
        </div>
        <div style="cursor: pointer;">🛒 <span id="cart-count">0</span></div>
    </nav>

    <section class="hero">
        <h1>Boutique Gourmet</h1>
        <p>Hemos surtido nuestra vitrina con las creaciones más finas de la temporada. Calidad artesanal en cada detalle.</p>
    </section>

    <div class="shop-container">
        
        <!-- ALTA PASTELERÍA -->
        <h2 class="section-title" id="entremets">Alta Pastelería (Entremets)</h2>
        <div class="products-grid">
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&fit=crop&q=80&w=800" alt="Entremet de fresa" class="product-img">
                    <span class="product-badge">Favorito</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Entremet d'Ete</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Sabor:</span><span>Pistacho e Frambuesa</span></div>
                        <div class="spec-row"><span class="spec-label">Técnica:</span><span>Glaseado Espejo</span></div>
                    </div>
                    <span class="price-tag">$42.00</span>
                    <button class="btn-buy">Reservar</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&q=80&w=800" alt="Pastel de chocolate" class="product-img">
                    <span class="product-badge">Intenso</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Noir Intenso</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Cacao:</span><span>70% Madagascar</span></div>
                        <div class="spec-row"><span class="spec-label">Textura:</span><span>Ganache Aireada</span></div>
                    </div>
                    <span class="price-tag">$45.50</span>
                    <button class="btn-buy">Reservar</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&q=80&w=800" alt="Vainilla Nube" class="product-img">
                    <span class="product-badge">Elegante</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Nube de Vainilla</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Vainilla:</span><span>Bourbon de Tahití</span></div>
                        <div class="spec-row"><span class="spec-label">Base:</span><span>Sablée de Almendra</span></div>
                    </div>
                    <span class="price-tag">$38.00</span>
                    <button class="btn-buy">Reservar</button>
                </div>
            </article>

            <!-- NUEVO -->
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1516685018646-527ad744f50d?auto=format&fit=crop&q=80&w=800" alt="Pastel Red Velvet" class="product-img">
                    <span class="product-badge">NUEVO</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Red Velvet Royal</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Crema:</span><span>Queso Mascarpone</span></div>
                        <div class="spec-row"><span class="spec-label">Acabado:</span><span>Terciopelo Rojo</span></div>
                    </div>
                    <span class="price-tag">$40.00</span>
                    <button class="btn-buy">Reservar</button>
                </div>
            </article>
        </div>

        <!-- PAN DULCE -->
        <h2 class="section-title" id="pan-dulce">Pan Dulce & Bollería</h2>
        <div class="products-grid">
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&q=80&w=800" alt="Brioche" class="product-img">
                    <span class="product-badge">Artesanal</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Brioche de Nube</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Mantequilla:</span><span>Extra Dry 84%</span></div>
                        <div class="spec-row"><span class="spec-label">Levado:</span><span>24 Horas</span></div>
                    </div>
                    <span class="price-tag">$12.00</span>
                    <button class="btn-buy">Comprar</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&q=80&w=800" alt="Croissants" class="product-img">
                    <span class="product-badge">Clásico</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Croissant Francés</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Capas:</span><span>Laminado Perfecto</span></div>
                        <div class="spec-row"><span class="spec-label">Textura:</span><span>Honeycombed</span></div>
                    </div>
                    <span class="price-tag">$4.50</span>
                    <button class="btn-buy">Comprar</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&q=80&w=800" alt="Roll de canela" class="product-img">
                    <span class="product-badge">Top</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Roll de Canela XL</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Especia:</span><span>Canela de Ceylán</span></div>
                        <div class="spec-row"><span class="spec-label">Nueces:</span><span>Pecanas Tostadas</span></div>
                    </div>
                    <span class="price-tag">$6.50</span>
                    <button class="btn-buy">Comprar</button>
                </div>
            </article>

            <!-- NUEVO -->
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1541110228867-034dc8f9640b?auto=format&fit=crop&q=80&w=800" alt="Pain au Chocolat" class="product-img">
                    <span class="product-badge">NUEVO</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Pain au Chocolat</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Chocolate:</span><span>Batones 55%</span></div>
                        <div class="spec-row"><span class="spec-label">Horneado:</span><span>Diario (07:00 AM)</span></div>
                    </div>
                    <span class="price-tag">$5.00</span>
                    <button class="btn-buy">Comprar</button>
                </div>
            </article>
        </div>

        <!-- PAYS Y TARTAS -->
        <h2 class="section-title" id="pays">Pays & Tartas</h2>
        <div class="products-grid">
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1519915028121-7d3463d20b13?auto=format&fit=crop&q=80&w=800" alt="Lemon Pie" class="product-img">
                    <span class="product-badge">Cítrico</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Lemon Curd Pie</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Crema:</span><span>Limón Eureka</span></div>
                        <div class="spec-row"><span class="spec-label">Merengue:</span><span>Suizo Sedoso</span></div>
                    </div>
                    <span class="price-tag">$28.00</span>
                    <button class="btn-buy">Pedir Entero</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&q=80&w=800" alt="Cheesecake" class="product-img">
                    <span class="product-badge">Tradicional</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">NY Cheesecake</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Base:</span><span>Galleta Graham</span></div>
                        <div class="spec-row"><span class="spec-label">Queso:</span><span>Doble Crema</span></div>
                    </div>
                    <span class="price-tag">$34.00</span>
                    <button class="btn-buy">Pedir Entero</button>
                </div>
            </article>

            <!-- NUEVO -->
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1464305795204-6f5bdf7f8241?auto=format&fit=crop&q=80&w=800" alt="Tarta de Manzana" class="product-img">
                    <span class="product-badge">Clásico</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Tarta de Manzana Real</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Fruta:</span><span>Granny Smith</span></div>
                        <div class="spec-row"><span class="spec-label">Masa:</span><span>Pâte Brisée</span></div>
                    </div>
                    <span class="price-tag">$30.00</span>
                    <button class="btn-buy">Pedir Entero</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1501963263303-999330959062?auto=format&fit=crop&q=80&w=800" alt="Pay de Calabaza" class="product-img">
                    <span class="product-badge">Temporada</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Pay de Calabaza & Especias</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Mezcla:</span><span>Pumpkin Spice</span></div>
                        <div class="spec-row"><span class="spec-label">Textura:</span><span>Crema Horneada</span></div>
                    </div>
                    <span class="price-tag">$27.00</span>
                    <button class="btn-buy">Pedir Entero</button>
                </div>
            </article>
        </div>

        <!-- GALLETAS -->
        <h2 class="section-title" id="galletas">Galletas de Autor</h2>
        <div class="products-grid">
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&q=80&w=800" alt="Cookies" class="product-img">
                    <span class="product-badge">Best Seller</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Choco-Chunk XL</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Peso:</span><span>120g por Unidad</span></div>
                        <div class="spec-row"><span class="spec-label">Sal:</span><span>Flor de Sal</span></div>
                    </div>
                    <span class="price-tag">$15.00</span>
                    <button class="btn-buy">Pedir Caja</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1558961363-fa8fdf82db35?auto=format&fit=crop&q=80&w=800" alt="Macarons" class="product-img">
                    <span class="product-badge">París</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Set Macarons Luxe</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Harina:</span><span>Almendra Extra Fina</span></div>
                        <div class="spec-row"><span class="spec-label">Cantidad:</span><span>12 Unidades</span></div>
                    </div>
                    <span class="price-tag">$24.00</span>
                    <button class="btn-buy">Pedir Caja</button>
                </div>
            </article>

            <!-- NUEVO -->
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1481391243133-f96216d5542f?auto=format&fit=crop&q=80&w=800" alt="Galletas de Jengibre" class="product-img">
                    <span class="product-badge">NUEVO</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Speculoos & Jengibre</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Sabor:</span><span>Especias Holandesas</span></div>
                        <div class="spec-row"><span class="spec-label">Dureza:</span><span>Crujiente Media</span></div>
                    </div>
                    <span class="price-tag">$18.00</span>
                    <button class="btn-buy">Pedir Caja</button>
                </div>
            </article>
        </div>

        <!-- BEBIDAS -->
        <h2 class="section-title" id="bebidas">Bebidas & Elixires</h2>
        <div class="products-grid">
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1541167760496-162955ed8a9f?auto=format&fit=crop&q=80&w=800" alt="Latte" class="product-img">
                    <span class="product-badge">Salado</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Salted Caramel Latte</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Café:</span><span>Tostado Medio</span></div>
                        <div class="spec-row"><span class="spec-label">Contraste:</span><span>Caramelo Salado</span></div>
                    </div>
                    <span class="price-tag">$6.50</span>
                    <button class="btn-buy">Añadir</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1517701604599-bb29b565090c?auto=format&fit=crop&q=80&w=800" alt="Chocolate" class="product-img">
                    <span class="product-badge">Cremoso</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Chocolate Suizo Real</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Cacao:</span><span>65% Caliente</span></div>
                        <div class="spec-row"><span class="spec-label">Topping:</span><span>Marshmallow</span></div>
                    </div>
                    <span class="price-tag">$7.00</span>
                    <button class="btn-buy">Añadir</button>
                </div>
            </article>

            <!-- NUEVOS SALADOS / ESPECIALES -->
            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1559496417-e7f25cb247f3?auto=format&fit=crop&q=80&w=800" alt="Affogato" class="product-img">
                    <span class="product-badge">Postre-Bebida</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Affogato al Pistacho</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Gelato:</span><span>Artesanal de Pistacho</span></div>
                        <div class="spec-row"><span class="spec-label">Base:</span><span>Espresso Doble</span></div>
                    </div>
                    <span class="price-tag">$8.50</span>
                    <button class="btn-buy">Añadir</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80&w=800" alt="Matcha" class="product-img">
                    <span class="product-badge">Equilibrio</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Ceremonial Matcha Latte</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Matcha:</span><span>Grado Ceremonial</span></div>
                        <div class="spec-row"><span class="spec-label">Leche:</span><span>Vaporizada al Punto</span></div>
                    </div>
                    <span class="price-tag">$7.50</span>
                    <button class="btn-buy">Añadir</button>
                </div>
            </article>

            <article class="product-card">
                <div class="img-wrapper">
                    <img src="https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd?auto=format&fit=crop&q=80&w=800" alt="Pink Lemonade" class="product-img">
                    <span class="product-badge">Refrescante</span>
                </div>
                <div class="product-content">
                    <h3 class="product-title">Pink Rose Lemonade</h3>
                    <div class="specs-table">
                        <div class="spec-row"><span class="spec-label">Base:</span><span>Agua de Rosas</span></div>
                        <div class="spec-row"><span class="spec-label">Fruta:</span><span>Frambuesa Ácida</span></div>
                    </div>
                    <span class="price-tag">$6.00</span>
                    <button class="btn-buy">Añadir</button>
                </div>
            </article>
        </div>

    </div>

    <footer>
        <p class="logo" style="color: white; margin-bottom: 1rem;">Pastel & Seda</p>
        <p>Expertos en Precision Dulce • Ingredientes de Origen Único</p>
        <p style="margin-top: 10px;">Calle del Azúcar 123, Distrito Gourmet.</p>
        <div style="margin-top: 2rem; font-size: 0.8rem; opacity: 0.7;">
            © 2026 Boutique de Repostería. Imágenes seleccionadas vía Unsplash.
        </div>
    </footer>

    <script>
        // Pequeña lógica para el contador del carrito (simulada)
        let count = 0;
        const btns = document.querySelectorAll('.btn-buy');
        const cartDisplay = document.getElementById('cart-count');

        btns.forEach(btn => {
            btn.addEventListener('click', () => {
                count++;
                cartDisplay.innerText = count;
                btn.innerText = "¡Añadido!";
                setTimeout(() => {
                    btn.innerText = btn.parentElement.querySelector('h3').innerText.includes('Reservar') ? "Reservar" : (btn.parentElement.querySelector('h3').innerText.includes('Pedir') ? "Pedir Caja" : "Añadir");
                    if(btn.parentElement.querySelector('.price-tag').nextElementSibling === btn) {
                        // Reajuste manual del texto del botón basado en contexto
                    }
                }, 1000);
            });
        });
    </script>
</body>
</html>
