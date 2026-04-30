# Jasa-Transkip-Notasi-Angka-dan-Balok-<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garis Lima | Jasa Transkrip Not Balok Profesional</title>
    <!-- Font Google -->
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        :root {
            --primary-color: #1a1a1a;
            --accent-color: #c5a059;
            --text-light: #ffffff;
            --text-dark: #333333;
            --bg-light: #f4f4f4;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--bg-light);
        }

        /* Navigation */
        nav {
            background: var(--primary-color);
            padding: 1.5rem 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            color: var(--accent-color);
            text-decoration: none;
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 2rem;
        }

        .nav-links a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 400;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent-color);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                        url('https://images.unsplash.com/photo-1507838596016-a946f08a0fd3?auto=format&fit=crop&q=80&w=1500');
            background-size: cover;
            background-position: center;
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: var(--text-light);
            padding: 0 20px;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin-bottom: 2rem;
        }

        .btn {
            background: var(--accent-color);
            color: white;
            padding: 1rem 2.5rem;
            text-decoration: none;
            border-radius: 5px;
            font-weight: 600;
            transition: 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background: #b08d4a;
            transform: translateY(-3px);
        }

        /* Services Section */
        .services {
            padding: 5rem 10%;
            text-align: center;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            margin-bottom: 3rem;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: white;
            padding: 2.5rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .service-card:hover {
            transform: translateY(-10px);
        }

        .service-card i {
            font-size: 3rem;
            color: var(--accent-color);
            margin-bottom: 1.5rem;
        }

        /* Pricing Section */
        .pricing {
            background: var(--primary-color);
            color: var(--text-light);
            padding: 5rem 10%;
            text-align: center;
        }

        .pricing-grid {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
            margin-top: 3rem;
        }

        .price-card {
            border: 1px solid var(--accent-color);
            padding: 2rem;
            width: 300px;
            border-radius: 10px;
        }

        .price-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .price-card .cost {
            font-size: 2.5rem;
            color: var(--accent-color);
            margin-bottom: 1.5rem;
        }

        /* Footer */
        footer {
            background: #111;
            color: #888;
            padding: 3rem 10%;
            text-align: center;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            nav {
                flex-direction: column;
                padding: 1rem;
            }
            .nav-links {
                margin-top: 1rem;
            }
            .nav-links li {
                margin: 0 10px;
            }
            .hero h1 {
                font-size: 2.2rem;
            }
            .hero p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#" class="logo">GARIS LIMA</a>
        <ul class="nav-links">
            <li><a href="#layanan">Layanan</a></li>
            <li><a href="#harga">Harga</a></li>
            <li><a href="#kontak">Kontak</a></li>
        </ul>
    </nav>

    <section class="hero">
        <h1>Ubah Audio Menjadi Partitur Presisi</h1>
        <p>Jasa transkripsi not balok profesional untuk komposer, arranger, dan musisi. Akurasi tinggi dengan format digital yang rapi.</p>
        <a href="#kontak" class="btn">Mulai Proyek Sekarang</a>
    </section>

    <section class="services" id="layanan">
        <h2 class="section-title">Layanan Kami</h2>
        <div class="services-grid">
            <div class="service-card">
                <i class="fas fa-music"></i>
                <h3>Transkripsi Audio</h3>
                <p>Mengubah rekaman suara atau file audio menjadi not balok yang akurat.</p>
            </div>
            <div class="service-card">
                <i class="fas fa-file-signature"></i>
                <h3>Aransemen Ulang</h3>
                <p>Menata ulang komposisi musik Anda untuk berbagai instrumen atau ansambel.</p>
            </div>
            <div class="service-card">
                <i class="fas fa-print"></i>
                <h3>Digitalisasi Notasi</h3>
                <p>Mengubah tulisan tangan notasi musik menjadi format Sibelius atau PDF yang rapi.</p>
            </div>
        </div>
    </section>

    <section class="pricing" id="harga">
        <h2 class="section-title" style="color: white;">Pilihan Paket</h2>
        <div class="pricing-grid">
            <div class="price-card">
                <h3>Single Instrument</h3>
                <div class="cost">Mulai 50rb</div>
                <p>Cocok untuk vokal, piano solo, atau instrumen tunggal lainnya.</p>
            </div>
            <div class="price-card" style="background: rgba(197, 160, 89, 0.1);">
                <h3>Full Band/Ensemble</h3>
                <div class="cost">Mulai 250rb</div>
                <p>Transkripsi lengkap untuk grup musik, orkestra kecil, atau band.</p>
            </div>
        </div>
    </section>

    <footer id="kontak">
        <p>&copy; 2026 Garis Lima Music Services. Yogyakarta, Indonesia.</p>
        <div style="margin-top: 1rem;">
            <a href="#" style="color: var(--accent-color); margin: 0 10px;"><i class="fab fa-whatsapp"></i></a>
            <a href="#" style="color: var(--accent-color); margin: 0 10px;"><i class="fab fa-instagram"></i></a>
        </div>
    </footer>

</body>
</html>
