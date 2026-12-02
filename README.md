i<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DAWIL SHOP</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    color: #222;
}

header {
    background: #111;
    color: white;
    text-align: center;
    padding: 25px 10px;
}

header h1 {
    font-size: 32px;
    margin: 5px;
}

header p {
    color: #ddd;
}

nav {
    background: #222;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-weight: bold;
}

.accueil {
    background: #edbd22;
    text-align: center;
    padding: 65px 15px;
}

.accueil h2 {
    font-size: 30px;
}

.accueil p {
    font-size: 18px;
}

.bouton {
    display: inline-block;
    background: #111;
    color: white;
    padding: 13px 22px;
    text-decoration: none;
    border-radius: 7px;
    margin-top: 15px;
    border: none;
    cursor: pointer;
}

section {
    padding: 25px 18px;
}

h2.titre {
    text-align: center;
    font-size: 27px;
}

.produits {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.produit {
    background: white;
    padding: 12px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 2px 10px #ddd;
}

.produit img {
    width: 100%;
    height: 165px;
    object-fit: cover;
    border-radius: 8px;
}

.produit h3 {
    font-size: 17px;
}

.prix {
    color: #168343;
    font-size: 20px;
    font-weight: bold;
}

.produit button {
    background: #111;
    color: white;
    border: none;
    padding: 10px;
    border-radius: 6px;
    width: 100%;
    margin-top: 7px;
    cursor: pointer;
}

.produit .whatsapp {
    background: #168b49;
}

#panier {
    background: white;
    border-radius: 12px;
    padding: 18px;
    margin: 20px 0;
}

.panier-ligne {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin: 12px 0;
    border-bottom: 1px solid #ddd;
    padding-bottom: 10px;
}

.panier-ligne button {
    background: #c62828;
    color: white;
    border: none;
    border-radius: 5px;
    padding: 5px 9px;
}

#contact {
    background: #222;
    color: white;
    text-align: center;
    padding: 35px 15px;
}

footer {
    background: #111;
    color: white;
    text-align: center;
    padding: 15px;
}

@media (max-width: 350px) {
    .produits {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<header>
    <h1>DAWIL SHOP</h1>
    <p>La mode à votre portée</p>
</header>

<nav>
    <a href="#accueil">Accueil</a>
    <a href="#produits">Produits</a>
    <a href="#panier">Panier 🛒</a>
    <a href="#contact">Contact</a>
</nav>

<div class="accueil" id="accueil">
    <h2>BIENVENUE CHEZ DAWIL SHOP</h2>
    <p>Découvrez nos articles et commandez facilement !</p>
    <a href="#produits" class="bouton">Découvrir nos produits</a>
</div>

<section id="produits">
    <h2 class="titre">Nos produits</h2>

    <div class="produits">

        <div class="produit">
            <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500" alt="T-shirt">
            <h3>T-shirt homme</h3>
            <p class="prix">10 $</p>
            <button onclick="ajouter('T-shirt homme', 10)">Ajouter au panier</button>
            <button class="whatsapp" onclick="commander('T-shirt homme', 10)">Commander WhatsApp</button>
        </div>

        <div class="produit">
            <img src="https://images.unsplash.com/photo-1542272604-787c3835535d?w=500" alt="Jean">
            <h3>Pantalon homme</h3>
            <p class="prix">15 $</p>
            <button onclick="ajouter('Pantalon homme', 15)">Ajouter au panier</button>
            <button class="whatsapp" onclick="commander('Pantalon homme', 15)">Commander WhatsApp</button>
        </div>

        <div class="produit">
            <img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=500" alt="Veste">
            <h3>Veste moderne</h3>
            <p class="prix">25 $</p>
            <button onclick="ajouter('Veste moderne', 25)">Ajouter au panier</button>
            <button class="whatsapp" onclick="commander('Veste moderne', 25)">Commander WhatsApp</button>
        </div>

        <div class="produit">
            <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?w=500" alt="Tenue mode">
            <h3>Tenue moderne</h3>
            <p class="prix">20 $</p>
            <button onclick="ajouter('Tenue moderne', 20)">Ajouter au panier</button>
            <button class="whatsapp" onclick="commander('Tenue moderne', 20)">Commander WhatsApp</button>
        </div>

    </div>
</section>

<section id="panier">
    <h2>🛒 Mon panier</h2>
    <div id="contenu-panier">
        Votre panier est vide.
    </div>
    <h3 id="total">Total : 0 $</h3>
    <button class="bouton" onclick="validerPanier()">
        Commander tout sur WhatsApp
    </button>
</section>

<section id="contact">
    <h2>Contactez DAWIL SHOP</h2>
    <p>Une question ? Contactez-nous directement.</p>
    <a class="bouton" href="https://wa.me/243986767046">
        Nous contacter sur WhatsApp
    </a>
</section>

<footer>
    <p>© 2026 DAWIL SHOP - Tous droits réservés</p>
</footer>

<script>
let panier = [];

function ajouter(nom, prix) {
    let article = panier.find(p => p.nom === nom);

    if (article) {
        article.quantite++;
    } else {
        panier.push({
            nom: nom,
            prix: prix,
            quantite: 1
        });
    }

    afficherPanier();
    alert(nom + " ajouté au panier !");
}

function afficherPanier() {
    let contenu = document.getElementById("contenu-panier");
    let total = 0;

    contenu.innerHTML = "";

    if (panier.length === 0) {
        contenu.innerHTML = "Votre panier est vide.";
    }

    panier.forEach((article, index) => {
        total += article.prix * article.quantite;

        contenu.innerHTML += `
            <div class="panier-ligne">
                <span>${article.nom} x ${article.quantite}
                <br>${article.prix * article.quantite} $</span>
                <button onclick="supprimer(${index})">Retirer</button>
            </div>
        `;
    });

    document.getElementById("total").innerText =
        "Total : " + total + " $";
}

function supprimer(index) {
    panier.splice(index, 1);
    afficherPanier();
}

function commander(nom, prix) {
    let message = "Bonjour DAWIL SHOP ! Je souhaite commander : "
        + nom + " au prix de " + prix + " $.";

    window.open(
        "https://wa.me/243986767046?text=" +
        encodeURIComponent(message),
        "_blank"
    );
}

function validerPanier() {
    if (panier.length === 0) {
        alert("Votre panier est vide !");
        return;
    }

    let message = "Bonjour DAWIL SHOP ! Voici ma commande :\n";
    let total = 0;

    panier.forEach(article => {
        message += "\n" + article.nom +
        " x " + article.quantite +
        " = " + (article.prix * article.quantite) + " $";

        total += article.prix * article.quantite;
    });

    message += "\n\nTotal : " + total + " $";

    window.open(
        "https://wa.me/243986767046?text=" +
        encodeURIComponent(message),
        "_blank"
    );
}
</script>

</body>
</html>
