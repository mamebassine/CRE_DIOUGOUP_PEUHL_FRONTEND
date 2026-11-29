<template>

<div>


<!-- ================= HERO ================= -->

<section class="actualite-hero">

<div class="overlay">

<div class="container text-center text-white">

<h1>
Nos Actualités
</h1>

<p>
Découvrez les dernières nouvelles, formations,
événements et activités du Centre de Recherche et d'Essais.
</p>

</div>

</div>

</section>



<!-- ================= ACTUALITES ================= -->

<section class="container py-5">

<div class="text-center mb-5">

<h2>
Dernières actualités
</h2>

<p>
Suivez les activités et les moments importants du CRE.
</p>

</div>


<!-- Chargement -->
<div v-if="chargement" class="etat-message">
Chargement des actualités...
</div>


<!-- Erreur -->
<div v-else-if="erreur" class="etat-message etat-erreur">

<p>{{ erreur }}</p>

<button type="button" class="btn-reessayer" @click="chargerActualites">
Réessayer
</button>

</div>


<!-- Aucun article -->
<div v-else-if="actualites.length === 0" class="etat-message">
Aucune actualité pour le moment. Revenez bientôt !
</div>


<!-- Liste des articles -->
<div v-else class="row g-4">

<div
v-for="actualite in actualites"
:key="actualite.id"
class="col-md-4"
>

<div class="article-card">

<img
v-if="actualite.image"
:src="urlImage(actualite.image)"
:alt="actualite.titre"
>

<div v-else class="article-sans-image">
<i class="bi bi-newspaper"></i>
</div>

<div class="article-content">

<span>
<i class="bi bi-calendar"></i>
{{ formaterDate(actualite.date_publication) }}
</span>

<h4>
{{ actualite.titre }}
</h4>

<p>
{{ actualite.resume }}
</p>

<button
type="button"
class="read-btn"
@click="ouvrirArticle(actualite)"
>
Lire plus
<i class="bi bi-arrow-right"></i>
</button>

</div>

</div>

</div>

</div>

</section>



<!-- ================= DOMAINES ================= -->

<section class="domain-section">

<div class="container">

<h2 class="text-center mb-5">
Nos domaines d'activités
</h2>

<div class="row g-4">

<div class="col-md-3">
<div class="domain-card">
<i class="bi bi-code-slash"></i>
<h5>Développement Web</h5>
</div>
</div>

<div class="col-md-3">
<div class="domain-card">
<i class="bi bi-phone"></i>
<h5>Technologies mobiles</h5>
</div>
</div>

<div class="col-md-3">
<div class="domain-card">
<i class="bi bi-lightbulb"></i>
<h5>Innovation</h5>
</div>
</div>

<div class="col-md-3">
<div class="domain-card">
<i class="bi bi-rocket"></i>
<h5>Entrepreneuriat</h5>
</div>
</div>

</div>

</div>

</section>



<!-- ================= EVENEMENTS ================= -->

<section class="container py-5">

<div class="event-box">

<div>
<i class="bi bi-megaphone-fill"></i>
</div>

<div>

<h3>
Événements à venir
</h3>

<p>
Retrouvez prochainement nos formations,
ateliers, conférences et rencontres professionnelles.
</p>

</div>

</div>

</section>



<!-- ================= NEWSLETTER ================= -->

<section class="newsletter">

<div class="container text-center">

<h2>
Restez informé
</h2>

<p>
Recevez nos dernières actualités.
</p>

<div class="newsletter-form">

<input
type="email"
placeholder="Votre adresse email"
>

<button>
S'inscrire
</button>

</div>

</div>

</section>


<!-- ================= FENETRE DE L'ARTICLE ================= -->

<Teleport to="body">

<div
v-if="articleOuvert"
class="act-overlay"
@click.self="fermerArticle"
>

<div
class="act-modal"
role="dialog"
aria-modal="true"
:aria-label="articleOuvert.titre"
>

<button
type="button"
class="act-croix"
aria-label="Fermer"
@click="fermerArticle"
>
×
</button>

<img
v-if="articleOuvert.image"
:src="urlImage(articleOuvert.image)"
:alt="articleOuvert.titre"
class="act-image"
>

<div class="act-corps">

<span class="act-date">
<i class="bi bi-calendar"></i>
{{ formaterDate(articleOuvert.date_publication) }}
</span>

<h3 class="act-titre">
{{ articleOuvert.titre }}
</h3>

<!-- Chargement du texte complet -->
<div v-if="chargementArticle" class="act-etat">
Chargement de l'article...
</div>

<!-- Erreur : on garde le résumé -->
<template v-else-if="erreurArticle">

<p class="act-resume">
{{ articleOuvert.resume }}
</p>

<p class="act-erreur">
{{ erreurArticle }}
</p>

<button
type="button"
class="act-reessayer"
@click="chargerContenu(articleOuvert.id)"
>
Réessayer
</button>

</template>

<!-- Texte complet -->
<div v-else class="act-contenu">{{ contenuComplet }}</div>

</div>

<div class="act-pied">

<button
type="button"
class="act-btn-fermer"
@click="fermerArticle"
>
Fermer
</button>

</div>

</div>

</div>

</Teleport>


</div>

</template>



<script setup>

import { ref, onMounted, onBeforeUnmount } from "vue";
import api from "@/api/api";

const actualites = ref([]);
const chargement = ref(false);
const erreur = ref("");

// Fenêtre de l'article
const articleOuvert = ref(null);
const contenuComplet = ref("");
const chargementArticle = ref(false);
const erreurArticle = ref("");

// Contenus déjà chargés (pour rouvrir un article instantanément)
const contenusCharges = {};

// Adresse du stockage Laravel (photos téléversées)
const URL_STOCKAGE = "http://127.0.0.1:8000/storage/";

const MOIS = [
    "Janvier", "Février", "Mars", "Avril", "Mai", "Juin",
    "Juillet", "Août", "Septembre", "Octobre", "Novembre", "Décembre"
];

// Récupérer les articles publiés
const chargerActualites = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/actualites");

        actualites.value = reponse.data.data || [];

    } catch (error) {
        console.error("Erreur chargement des actualités :", error);

        erreur.value =
            "Impossible de charger les actualités pour le moment.";
    } finally {
        chargement.value = false;
    }
};

// Date AAAA-MM-JJ → "12 Juillet 2026"
const formaterDate = (date) => {
    if (!date) return "";

    const [annee, mois, jour] = String(date).slice(0, 10).split("-");

    return `${Number(jour)} ${MOIS[Number(mois) - 1]} ${annee}`;
};

// Photo : adresse complète ou fichier du stockage
const urlImage = (image) => {
    if (!image) return "";

    return /^https?:\/\//.test(image)
        ? image
        : URL_STOCKAGE + image.replace(/^\/+/, "");
};

// Charger le texte complet d'un article
const chargerContenu = async (id) => {
    erreurArticle.value = "";

    // Déjà chargé : affichage immédiat
    if (contenusCharges[id] !== undefined) {
        contenuComplet.value = contenusCharges[id];
        return;
    }

    chargementArticle.value = true;

    try {
        const reponse = await api.get(`/auth/actualites/${id}`);

        const contenu = reponse.data.data?.contenu || "";

        contenusCharges[id] = contenu;

        // On n'affiche que si l'article est toujours celui qui est ouvert
        if (articleOuvert.value?.id === id) {
            contenuComplet.value = contenu;
        }

    } catch (error) {
        console.error("Erreur chargement de l'article :", error);

        if (articleOuvert.value?.id === id) {
            erreurArticle.value =
                "Impossible de charger le texte complet de l'article.";
        }

    } finally {
        if (articleOuvert.value?.id === id) {
            chargementArticle.value = false;
        }
    }
};

// Ouvrir la fenêtre (sans changer de page)
const ouvrirArticle = async (actualite) => {
    articleOuvert.value = actualite;
    contenuComplet.value = "";

    // La page derrière ne défile plus
    document.body.style.overflow = "hidden";

    await chargerContenu(actualite.id);
};

// Fermer la fenêtre
const fermerArticle = () => {
    articleOuvert.value = null;
    contenuComplet.value = "";
    erreurArticle.value = "";
    chargementArticle.value = false;

    document.body.style.overflow = "";
};

// Touche Échap pour fermer
const surTouche = (evenement) => {
    if (evenement.key === "Escape" && articleOuvert.value) {
        fermerArticle();
    }
};

onMounted(() => {
    chargerActualites();

    window.addEventListener("keydown", surTouche);
});

onBeforeUnmount(() => {
    window.removeEventListener("keydown", surTouche);

    document.body.style.overflow = "";
});

</script>



<style scoped>

/* HERO */

.actualite-hero{

height:350px;

background:url("https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1800")

center/cover;

}

.overlay{

height:100%;

display:flex;

align-items:center;

justify-content:center;

background:linear-gradient(

135deg,

rgba(59,89,152,.90),

rgba(46,125,50,.85)

);

}

.actualite-hero h1{

font-size:55px;

font-weight:900;

}

.actualite-hero p{

font-size:20px;

max-width:700px;

margin:auto;

}


/* ARTICLES */

h2{

color:#3B5998;

font-weight:900;

}

.etat-message{

text-align:center;

padding:50px 15px;

color:#6B7280;

font-size:17px;

}

.etat-erreur{

color:#B91C1C;

}

.btn-reessayer{

margin-top:10px;

background:#3B5998;

color:white;

border:none;

padding:10px 20px;

border-radius:10px;

cursor:pointer;

}

.article-card{

background:white;

border-radius:22px;

overflow:hidden;

box-shadow:

0 15px 35px rgba(59,89,152,.15);

transition:.4s;

height:100%;

display:flex;

flex-direction:column;

}

.article-card:hover{

transform:translateY(-12px);

}

.article-card img{

width:100%;

height:220px;

object-fit:cover;

}

.article-sans-image{

height:220px;

display:flex;

align-items:center;

justify-content:center;

background:linear-gradient(

135deg,

rgba(59,89,152,.90),

rgba(46,125,50,.85)

);

color:white;

font-size:60px;

}

.article-content{

padding:25px;

flex:1;

display:flex;

flex-direction:column;

}

.article-content span{

color:#2E7D32;

font-weight:600;

}

.article-content h4{

color:#3B5998;

font-weight:800;

margin-top:15px;

}

.article-content p{

color:#1F2937;

line-height:1.7;

display:-webkit-box;

/* -webkit-line-clamp:4; */

-webkit-box-orient:vertical;

overflow:hidden;

}

.read-btn{

display:inline-flex;

align-items:center;

gap:8px;

align-self:flex-start;

margin-top:auto;

background:#3B5998;

color:white;

border:none;

cursor:pointer;

font-family:inherit;

font-size:inherit;

padding:14px 18px;

border-radius:15px;

}

.read-btn:hover{

background:#2E7D32;

}


/* DOMAINES */

.domain-section{

background:#F8FAFC;

padding:80px 0;

}

.domain-card{

background:white;

padding:30px;

border-radius:20px;

text-align:center;

box-shadow:0 10px 25px rgba(0,0,0,.08);

transition:.3s;

}

.domain-card:hover{

transform:translateY(-10px);

}

.domain-card i{

font-size:40px;

color:#3B5998;

}


/* EVENEMENT */

.event-box{

background:#3B5998;

color:white;

padding:35px;

border-radius:25px;

display:flex;

gap:25px;

align-items:center;

}

.event-box i{

font-size:45px;

color:#FFFFFF;

}


/* NEWSLETTER */

.newsletter{

background:#F8FAFC;

padding:70px 0;

}

.newsletter-form{

display:flex;

justify-content:center;

gap:10px;

margin-top:30px;

}

.newsletter-form input{

padding:13px;

width:350px;

border-radius:10px;

border:1px solid #ddd;

}

.newsletter-form button{

background: #2E7D32;

color:white;

border:none;

padding:14px 10px;

border-radius:15px;

}


/* =========================
   FENETRE DE L'ARTICLE
   (préfixe act- pour éviter les conflits avec Bootstrap)
========================= */

.act-overlay{

position:fixed;

top:0;

left:0;

width:100%;

height:100%;

background:rgba(0,0,0,.65);

display:flex;

align-items:center;

justify-content:center;

padding:20px;

box-sizing:border-box;

z-index:9999;

}

.act-modal{

position:relative;

background:white;

width:100%;

max-width:780px;

max-height:90vh;

overflow-y:auto;

border-radius:22px;

box-shadow:0 20px 60px rgba(0,0,0,.35);

animation:act-apparition .25s ease;

}

@keyframes act-apparition{

from{

opacity:0;

transform:translateY(20px);

}

to{

opacity:1;

transform:translateY(0);

}

}

.act-croix{

position:absolute;

top:14px;

right:14px;

width:40px;

height:40px;

border:none;

border-radius:50%;

background:rgba(255,255,255,.95);

color:#3B5998;

font-size:26px;

line-height:1;

cursor:pointer;

box-shadow:0 4px 12px rgba(0,0,0,.2);

z-index:2;

}

.act-croix:hover{

background:#3B5998;

color:white;

}

.act-image{

display:block;

width:100%;

max-height:340px;

object-fit:cover;

}

.act-corps{

padding:28px 30px 10px;

}

.act-date{

color:#2E7D32;

font-weight:600;

}

.act-titre{

color:#3B5998;

font-weight:800;

margin:12px 0 20px;

line-height:1.3;

overflow-wrap:anywhere;

}

.act-contenu{

color:#1F2937;

font-size:17px;

line-height:1.85;

white-space:pre-line;

overflow-wrap:anywhere;

}

.act-resume{

color:#1F2937;

font-size:17px;

line-height:1.8;

}

.act-etat{

color:#6B7280;

padding:20px 0;

}

.act-erreur{

color:#B91C1C;

}

.act-reessayer{

background:#3B5998;

color:white;

border:none;

padding:10px 20px;

border-radius:10px;

cursor:pointer;

}

.act-pied{

display:flex;

justify-content:flex-end;

padding:15px 30px 25px;

}

.act-btn-fermer{

background:#EEF2F8;

color:#3B5998;

border:none;

padding:12px 24px;

border-radius:12px;

font-weight:600;

cursor:pointer;

}

.act-btn-fermer:hover{

background:#3B5998;

color:white;

}


@media(max-width:768px){

.actualite-hero h1{

font-size:35px;

}

.newsletter-form{

flex-direction:column;

}

.newsletter-form input{

width:100%;

}

.act-overlay{

padding:12px;

}

.act-corps{

padding:22px 20px 8px;

}

.act-pied{

padding:12px 20px 20px;

}

.act-image{

max-height:240px;

}

}

</style>
