<template>

<div class="home-page">

<!-- ================= HERO ================= -->

<section class="hero">

    <!-- Images -->
    <div class="hero-images">

        <div class="image-left">
            <img
                src="@/assets/images/femmes.jpg"
                alt="Formation"
            >
        </div>

   <!-- Courbe blanche -->
    <div class="hero-divider"></div>

    <div class="image-right">
        <img
            src="@/assets/images/recherche.png"
            alt="Recherche"
        >
    </div>

    </div>

    <!-- Texte -->
    <div class="hero-content">

        <h1>
            Centre de Recherche
            <br>
            et d'Essais de
            <br>
            Diougoup Peuhl
        </h1>

        <p>
            Développez vos compétences dans les métiers du numérique,
            de l'informatique et de l'entrepreneuriat grâce à des
            formations adaptées aux besoins du marché.
        </p>

        <RouterLink
            to="/register"
            class="btn-primary"
        >
            S'inscrire maintenant →
        </RouterLink>

    </div>

    <!-- Bas -->
   <div class="hero-wave"></div>

<div class="hero-bottom">

    <i class="fa-solid fa-building-columns"></i>

    <h3>
        Centre de Recherche et d'Essais
        <br>
        de Diougoup Peuhl
    </h3>

</div>

</section>


<!-- ================= Historique ================= -->

<section class="about-home">

    <div class="container">

        <!-- Image -->
        <div class="about-image">

            <img
                src="@/assets/images/centre.png"
                alt="Centre de Recherche et d'Essais de Diougoup Peuhl"
            >

        </div>


        <!-- Texte -->
        <div class="about-content">

            <span class="section-subtitle">
                À propos du Centre
            </span>


            <h2>
                Centre de Recherche et d'Essais
                de Diougoup Peuhl
            </h2>


            <p>
                Le Centre de Recherche et d'Essais de Diougoup Peuhl (CRE)
                est un espace d'apprentissage, d'innovation et
                d'accompagnement dédié au développement des compétences.
                Placé sous la tutelle du Ministère de l’Enseignement
                Supérieur, de la Recherche et de l’Innovation (MESRI)
                du Sénégal, il contribue à la formation des jeunes et à
                la promotion des initiatives porteuses pour le développement
                local.
            </p>


            <RouterLink
                to="/centre"
                class="btn-about"
            >
                Découvrir le Centre →
            </RouterLink>


        </div>


    </div>


</section>








<!-- ================= FORMATIONS ================= -->

<!-- ================= FORMATIONS ================= -->

<section class="home-formations">

    <div class="home-formations-container">

        <!-- EN-TÊTE -->
        <div class="home-formations-header">

            <span>Nos formations</span>

            <h2>
                Des formations adaptées à votre avenir
            </h2>

            <p>
                Le CRE de Diougoup Peuhl propose des formations professionnelles
                dans plusieurs domaines.
            </p>

        </div>


        <!-- ================= CARTES ================= -->

        <div class="home-formations-grid">

            <RouterLink
                v-for="formation in formations"
                :key="formation.id"
                to="/formations"
                class="home-formation-card"
            >

                <!-- IMAGE -->
                <div class="home-formation-image">

                    <img
                        v-if="formation.icone"
                        :src="getFormationImage(formation.icone)"
                        :alt="formation.nom"
                        @error="imageErreur"
                    >

                    <!-- Image par défaut -->
                    <div
                        v-else
                        class="formation-image-placeholder"
                    >
                        <i class="fa-solid fa-graduation-cap"></i>
                    </div>

                </div>


                <!-- CONTENU -->
                <div class="home-formation-content">

                    <h3>
                        {{ formation.nom }}
                    </h3>

                    <p>
                        {{ formation.resume }}
                    </p>

                </div>

            </RouterLink>

        </div>


        <!-- BOUTON -->
        <div class="home-formations-button">

            <RouterLink
                to="/formations"
                class="home-btn-formation"
            >
                Voir toutes les formations →
            </RouterLink>

        </div>

    </div>

</section>

<!-- ================= PARTENAIRES ================= -->

<section class="section partenaires">

    <div class="content">

        <h2>
            Nos partenaires
        </h2>

        <p class="section-subtitle">
            Le Centre de Recherche et d'Essais de Diougoup Peuhl collabore avec des institutions publiques et des partenaires engagés dans la formation, l'emploi et le développement.
        </p>

        <div class="partner-slider">

            <div class="partner-track">

                <!-- Série 1 -->

                <div class="partner">
                    <img src="@/assets/images/mesriSenegal.jpg" alt="MESRI Sénégal">
                </div>

                <div class="partner">
                    <img src="@/assets/images/force n.png" alt="Force N">
                </div>

                <div class="partner">
                    <img src="@/assets/images/directionEmploiSenegal.png" alt="Direction Emploi Sénégal">
                </div>

                <div class="partner">
                    <img src="@/assets/images/anpej.png" alt="ANPEJ">
                </div>

                <div class="partner">
                    <img src="@/assets/images/ansd.jpg" alt="ANSD">
                </div>

                <div class="partner">
                    <img src="@/assets/images/ugbs.jpg" alt="UGB">
                </div>

                <!-- Série 2 (pour un défilement infini) -->

                <div class="partner">
                    <img src="@/assets/images/mesriSenegal.jpg" alt="MESRI Sénégal">
                </div>

                <div class="partner">
                    <img src="@/assets/images/force n.png" alt="Force N">
                </div>

                <div class="partner">
                    <img src="@/assets/images/directionEmploiSenegal.png" alt="Direction Emploi Sénégal">
                </div>

                <div class="partner">
                    <img src="@/assets/images/anpej.png" alt="ANPEJ">
                </div>

                <div class="partner">
                    <img src="@/assets/images/ansd.jpg" alt="ANSD">
                </div>

                <div class="partner">
                    <img src="@/assets/images/ugbs.jpg" alt="UGB">
                </div>

            </div>

        </div>

    </div>

</section>




 <!-- ================= ACTUALITES ================= -->


<!-- ================= ACTUALITES DYNAMIQUES ================= -->

<section class="section light">

    <div class="content">

        <h2>
            Actualités
        </h2>

        <p class="actualites-intro">
            Découvrez les dernières nouvelles et activités
            du Centre de Recherche et d'Essais de Diougoup Peuhl.
        </p>

        <!-- Chargement -->
        <div v-if="chargementActualites" class="actualites-etat">
            Chargement des actualités...
        </div>

        <!-- Erreur -->
        <div v-else-if="erreurActualites" class="actualites-etat">
            {{ erreurActualites }}
        </div>

        <!-- Aucune actualité -->
        <div
            v-else-if="actualitesAccueil.length === 0"
            class="actualites-etat"
        >
            Aucune actualité disponible pour le moment.
        </div>

        <!-- Cartes dynamiques -->
        <div v-else class="cards three">

            <RouterLink
                v-for="actualite in actualitesAccueil"
                :key="actualite.id"
                to="/actualites"
                class="card news-card"
            >

                <!-- Image -->
                <img
                    v-if="actualite.image"
                    :src="urlImageActualite(actualite.image)"
                    :alt="actualite.titre"
                    @error="imageErreur"
                >

                <div v-else class="news-image-placeholder">
                    <i class="fa-solid fa-newspaper"></i>
                </div>

                <!-- Contenu -->
                <div class="news-content">

                    <span>
                        {{ formaterDateActualite(actualite.date_publication) }}
                    </span>

                    <h4>
                        {{ actualite.titre }}
                    </h4>

                    <p>
                        {{ actualite.resume }}
                    </p>

                    <span class="news-read">
                        Lire plus →
                    </span>

                </div>

            </RouterLink>

        </div>

        <!-- Voir toutes les actualités -->
        <div class="actualites-button">

            <RouterLink
                to="/actualites"
                class="home-btn-formation"
            >
                Voir toutes les actualités →
            </RouterLink>

        </div>

    </div>

</section>





<!-- ================= STATISTIQUES ================= -->

<section class="section stats-section">

    <div class="content">

        <h2>
            Le centre en chiffres
        </h2>

        <div class="cards four">

            <div
                v-for="stat in statistiques"
                :key="stat.cle"
                class="card stat-card"
            >

                <h3 class="counter">
                    {{ valeursAffichees[stat.cle] ?? 0 }}
                </h3>

                <p>{{ stat.libelle }}</p>

            </div>

        </div>

    </div>

</section>





    <!-- ================= INSCRIPTION ================= -->

    <section class="join">

        <div class="join-content">

            <h2>
                Rejoignez le CRE Diougoup Peuhl
            </h2>

            <p>
                Développez vos compétences avec nos formations.
            </p>

            <RouterLink
                to="/register"
                class="btn-primary"
            >
                Créer un compte
            </RouterLink>

        </div>

    </section>

</div>

</template>




<script setup>

import { ref, onMounted } from "vue";
import { RouterLink } from "vue-router";
import { getFormations } from "@/services/formationService";
import api from "@/api/api";


// ================= FORMATIONS =================

const formations = ref([]);


// ================= IMAGE FORMATION =================

const getFormationImage = (icone) => {

    if (!icone) {
        return null;
    }

    // Si Laravel retourne une URL complète
    if (
        icone.startsWith("http://") ||
        icone.startsWith("https://")
    ) {
        return icone;
    }

    // Si l'image est enregistrée dans storage/app/public
    return `http://127.0.0.1:8000/storage/${icone}`;
};


// ================= ERREUR IMAGE =================

const imageErreur = (event) => {

    event.target.style.display = "none";

};


// ================= CHARGER FORMATIONS =================

const chargerFormations = async () => {

    try {

        const response = await getFormations();

        formations.value =
            response.data.data ?? response.data;

        console.log("Formations accueil :", formations.value);

    } catch (error) {

        console.error(
            "Erreur chargement formations :",
            error
        );

    }

};



  // ================= STATISTIQUES =================

const statistiques = ref([]);
const valeursAffichees = ref({});

// Animation : le chiffre monte jusqu'à sa valeur
const animerCompteurs = () => {

    statistiques.value.forEach((stat) => {

        const cible = Number(stat.valeur) || 0;

        let valeur = 0;

        const pas = Math.max(1, Math.ceil(cible / 60));

        const avancer = () => {

            valeur += pas;

            if (valeur >= cible) {

                valeursAffichees.value[stat.cle] = cible;

            } else {

                valeursAffichees.value[stat.cle] = valeur;

                requestAnimationFrame(avancer);

            }

        };

        avancer();

    });

};

const chargerStatistiques = async () => {

    try {

        const reponse = await api.get("/auth/statistiques-site");

        statistiques.value = reponse.data;

        animerCompteurs();

    } catch (error) {

        console.error("Erreur chargement statistiques :", error);

    }

};

// ================= INITIALISATION =================
onMounted(() => {

    chargerFormations();

    chargerStatistiques();

    chargerActualitesAccueil();

});


// ================= ACTUALITES =================

const actualitesAccueil = ref([]);

const chargementActualites = ref(false);

const erreurActualites = ref("");

const URL_STOCKAGE = "http://127.0.0.1:8000/storage/";

const MOIS_ACTUALITES = [
    "Janvier", "Février", "Mars", "Avril",
    "Mai", "Juin", "Juillet", "Août",
    "Septembre", "Octobre", "Novembre", "Décembre"
];

// Charger les actualités publiées
const chargerActualitesAccueil = async () => {

    chargementActualites.value = true;
    erreurActualites.value = "";

    try {

        const reponse = await api.get("/auth/actualites");

        const donnees = reponse.data.data || [];

        // Trier les actualités de la plus récente à la plus ancienne
        const actualitesTriees = [...donnees].sort((a, b) => {

            return new Date(b.date_publication) -
                   new Date(a.date_publication);

        });

        // Afficher seulement les 3 dernières
        actualitesAccueil.value = actualitesTriees.slice(0, 3);

    } catch (error) {

        console.error("Erreur chargement actualités :", error);

        erreurActualites.value =
            "Impossible de charger les actualités.";

    } finally {

        chargementActualites.value = false;

    }

};


// Construire l'URL de l'image
const urlImageActualite = (image) => {

    if (!image) return "";

    return /^https?:\/\//.test(image)
        ? image
        : URL_STOCKAGE + image.replace(/^\/+/, "");

};


// Formater la date
const formaterDateActualite = (date) => {

    if (!date) return "";

    const [annee, mois, jour] = String(date)
        .slice(0, 10)
        .split("-");

    return `${Number(jour)} ${MOIS_ACTUALITES[Number(mois) - 1]} ${annee}`;

};

</script>



<style scoped>

/****************************************
 VARIABLES
****************************************/

:root{

    --primary:#3B5998;
    --secondary:#2E7D32;
    --background:#F8FAFC;
    --surface:#FFFFFF;
    --text:#1F2937;

}

/****************************************
 RESET
****************************************/

*{

    margin:0;
    padding:0;
    box-sizing:border-box;

}

.home-page{

    width:100%;
    background:var(--background);

}

/****************************************
 CONTENEUR
****************************************/

.content{

    width:100%;
    max-width:1400px;
    margin:0 auto;
    padding:0 40px;

}





/****************************************
HERO tu m'a fatiguuer heeeeeeeee
****************************************/
.hero{

    position:relative;

    width:100%;

    height:520px;

    overflow:hidden;

    background:#fff;

    margin-top:105px;

}
.hero-images{

    position:absolute;

    inset:0;

}
.image-left{

    position:absolute;

    top:0;

    left:0;

    width:68%;

    height:100%;

}

.image-left img{

    width:100%;

    height:100%;

    object-fit:cover;

}
.image-right{

    position:absolute;

    top:0;

    right:0;

    width:43%;

    height:100%;

    overflow:hidden;

    z-index:2;

}

.image-right img{

    width:100%;
    height:100%;
    object-fit:cover;

}

.image-right img{

    width:100%;

    height:100%;

    object-fit:cover;

}

.hero-divider{

    position:absolute;

    top:0%;

    right:44%;

    width:20px;

    height:120%;

    background:#fff;

    border-radius:200px;

    transform:rotate(5deg);

    z-index:3;

}

.hero::before{

    content:"";

    position:absolute;

    inset:0;

    background:linear-gradient(
        90deg,
        rgba(0,0,0,.55),
        rgba(0,0,0,.15)
    );

    z-index:1;

}
.hero-content{

    position:relative;

    z-index:3;

    width:650px;

   padding-top:55px;
    padding-left:100px;


}

.hero-content h1{

    color:white;

    font-size:40px;

    line-height:1.2;

    font-weight:1000;

    margin-bottom:15px;

}
.hero-content p{

    color:white;

    font-size:17px;

    line-height:1.7;

    max-width:650px;
    font-weight:500;


}
.hero-bottom{

    position:absolute;

    bottom:43px;   /* Avant : 35px */
    left:50%;

    transform: translateX(calc(-51% + 70px));

    z-index:5;

    text-align:center;

    width:100%;
}

.hero-bottom i{

    font-size:23px;   /* Avant : 38px */

    color:#173d88;

    margin-bottom:2px;
}

.hero-bottom h3{

    color:#173d88;

    font-size:15px;   /* Avant : 34px */

    line-height:1.5;

    font-weight:1000;

    margin:0;
}


.btn-primary{

    margin-top:45px;

    position:relative;

    z-index:5;

}

.btn-primary{

    display:inline-block;

    margin-top:18px;

    padding:14px 10px;

    background:#3B5998
;

    color:white;

    border-radius:15px;

    text-decoration:none;

    font-weight:900;

    transition:.3s;

}

.btn-primary:hover{

    background:#2E7D32;

}

.hero-wave{

    position:absolute;

    bottom:-140px;

    left:50%;

    transform:translateX(-50%);

    width:140%;

    height:260px;

    background:#fff;

    border-top-left-radius:100%;

    border-top-right-radius:100%;

    z-index:2;

}
.hero-wave i{

    font-size:40px;

    color:#183c84;

}
.hero-wave h3{

    margin-top:15px;

    color:#183c84;

    text-align:center;

    line-height:1.5;

}










 /*************
 Historique
 *****************/

.about-home{

    padding:90px 0;

    background:#fff;

}

.container{

    width:90%;

    max-width:1200px;

    margin:auto;

    display:flex;

    align-items:center;

    justify-content:space-between;

    gap:60px;

}

.about-image{

    flex:1;

}

.about-image img{

    width:100%;

    border-radius:18px;

    box-shadow:0 15px 40px rgba(0,0,0,.15);

}

.about-content{

    flex:1;

}

.section-subtitle{

    color: #2E7D32;

    font-weight:700;

    text-transform:uppercase;

    letter-spacing:1px;

}

.about-content h2{

    margin:15px 0 20px;

    font-size:38px;

    color: #3B5998;

    line-height:1.3;

}

.about-content p{

    font-size:17px;

    color: #000;

    line-height:1.8;

    text-align:justify;

}

.btn-about{

    display:inline-block;

    margin-top:30px;

    padding:14px 10px;

    background: #3B5998;

    color:#fff;

    text-decoration:none;

    border-radius:15px;

    font-weight:700;

    transition:.3s;

}

.btn-about:hover{

    background:#2E7D32;

}

@media(max-width:991px){

    .container{

        flex-direction:column;

        text-align:center;

    }

    .about-content h2{

        font-size:30px;

    }

}















/****************************************
 FORMATIONS
****************************************/

/****************************************
 SECTION
****************************************/

.home-formations {

    padding: 90px 0;

    background: #f8fbff;

}


/****************************************
 CONTENEUR
****************************************/

.home-formations-container {

    width: 86%;

    max-width: 1120px;

    margin: auto;

}


/****************************************
 EN-TÊTE
 NE PAS MODIFIER
****************************************/

.home-formations-header {

    text-align: center;

    margin-bottom: 55px;

}


.home-formations-header span {

    display: block;

    color: var(--primary);

    font-size: 25px;

    font-weight: 700;

    text-transform: uppercase;

    letter-spacing: 2px;

    margin-bottom: 12px;

}


.home-formations-header h2 {

    font-size: 2.5rem;

    color: #0b1f3a;

    font-weight: 700;

    margin: 0;

}


.home-formations-header p {

    max-width: 700px;

    margin: auto;

    color: #666;

    line-height: 1.8;

}


/****************************************
 GRILLE DES CARTES
 3 CARTES PAR LIGNE
****************************************/

.home-formations-grid {

    display: grid;

    grid-template-columns:
        repeat(3, minmax(0, 1fr));

    column-gap: 35px;

    row-gap: 35px;

    width: 100%;

}


/****************************************
 CARTE
****************************************/

.home-formation-card {

    width: 100%;

    display: flex;

    flex-direction: column;

    background: #ffffff;

    border: 1px solid #e1e6ed;

    border-radius: 14px;

    overflow: hidden;

    text-decoration: none;

    color: inherit;

    box-shadow:
        0 4px 14px rgba(15, 23, 42, 0.06);

    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease,
        border-color 0.3s ease;

}


/****************************************
 HOVER CARTE
****************************************/

.home-formation-card:hover {

    transform: translateY(-6px);

    border-color:
        rgba(59, 89, 152, 0.25);

    box-shadow:
        0 12px 28px rgba(15, 23, 42, 0.12);

}


/****************************************
 IMAGE DE LA FORMATION
****************************************/

.home-formation-image {

    width: 100%;

    height: 130px;

    overflow: hidden;

    background: #edf3fc;

}


/****************************************
 IMAGE
****************************************/

.home-formation-image img {

    width: 100%;

    height: 100%;

    display: block;

    object-fit: cover;

    transition:
        transform 0.45s ease;

}


/****************************************
 PETIT ZOOM AU SURVOL
****************************************/

.home-formation-card:hover
.home-formation-image img {

    transform: scale(1.04);

}


/****************************************
 CONTENU DE LA CARTE
****************************************/

.home-formation-content {

    padding: 17px 18px 18px;

    text-align: left;

}


/****************************************
 TITRE DE LA FORMATION
****************************************/

.home-formation-content h3 {

    margin: 0 0 8px;

    color: #0b1f3a;

    font-size: 17px;

    font-weight: 800;

    line-height: 1.35;

    transition:
        color 0.25s ease;

}


/****************************************
 TITRE AU SURVOL
****************************************/

.home-formation-card:hover
.home-formation-content h3 {

    color: #3B5998;

}


/****************************************
 DESCRIPTION
****************************************/

.home-formation-content p {

    margin: 0;

    color: #64748b;

    font-size: 13px;

    line-height: 1.6;

    display: -webkit-box;

    /* -webkit-line-clamp: 2; */

    -webkit-box-orient: vertical;

    overflow: hidden;

}


/****************************************
 IMAGE PAR DÉFAUT
****************************************/

.formation-image-placeholder {

    width: 100%;

    height: 100%;

    display: flex;

    align-items: center;

    justify-content: center;

    background:
        linear-gradient(
            135deg,
            #eef4ff,
            #e5edfb
        );

}


/****************************************
 ICÔNE PAR DÉFAUT
****************************************/

.formation-image-placeholder i {

    font-size: 40px;

    color: #3B5998;

    opacity: 0.55;

}


/****************************************
 BOUTON
****************************************/

.home-formations-button {

    text-align: center;

    margin-top: 45px;

}


.home-btn-formation {

    display: inline-flex;

    align-items: center;

    justify-content: center;

    padding: 12px 20px;

    background: #3B5998;

    color: #ffffff;

    border-radius: 9px;

    text-decoration: none;

    font-size: 13px;

    font-weight: 700;

    transition:
        background 0.3s ease,
        transform 0.3s ease;

}


.home-btn-formation:hover {

    background: #2E7D32;

    color: #ffffff;

    transform: translateY(-2px);

}


/****************************************
 TABLETTE
****************************************/

@media (max-width: 992px) {

    .home-formations-container {

        width: 88%;

    }


    .home-formations-grid {

        grid-template-columns:
            repeat(2, minmax(0, 1fr));

        column-gap: 30px;

        row-gap: 30px;

    }

}


/****************************************
 MOBILE
****************************************/

@media (max-width: 650px) {

    .home-formations {

        padding: 65px 0;

    }


    .home-formations-container {

        width: 88%;

    }


    .home-formations-grid {

        grid-template-columns: 1fr;

        gap: 25px;

    }


    .home-formation-image {

        height: 160px;

    }


    .home-formations-header h2 {

        font-size: 2rem;

    }

}



/****************************************
  SECTIONS hero bocoutes fiiiiii
  ****************************************/

  .section{

      padding:80px 0;

  }

  .light{

      background:#F5F8FC;

  }

  /****************************************
  TITRES ET PARAGRAPHES
  ****************************************/

  .section h2{

    text-align:center;

    color:var(--primary);

    font-size:36px;

    margin-bottom:45px;

}


  h3{

      color:var(--primary);

      font-size:38px;

  }

  h4{

      color:var(--primary);

      font-size:24px;

      margin-bottom:18px;

  }

  .section p{

    color:var(--text);

    line-height:1.8;

    font-size:16px;

}

  /****************************************
  PRESENTATION
  ****************************************/

  .presentation{

      display:flex;

      justify-content:space-between;

      align-items:center;

      gap:60px;

  }

  .presentation-text{

      flex:1;

  }

  .presentation-text p{

      margin-bottom:20px;

      text-align:justify;

  }

  .presentation-image{

      flex:1;

  }

  .presentation-image img{

      width:100%;

      display:block;

      border-radius:20px;

      box-shadow:0 10px 30px rgba(0,0,0,.15);

  }

  /********

  les cartes sont pour actu et  stati
  ********/

/****************************************
  CARDS
  ****************************************/

  .cards{

      display:flex;

      justify-content:space-between;

      gap:30px;

      flex-wrap:wrap;

  }

  .cards.four .card{

      flex:1 1 calc(25% - 25px);

  }

  .cards.three .card{

      flex:1 1 calc(33.333% - 20px);

  }

  .card{

      background:white;

      border-radius:18px;

      padding:30px;

      text-align:center;

      box-shadow:0 8px 25px rgba(0,0,0,.08);

      transition:.3s;

  }

  .card:hover{

      transform:translateY(-8px);

      box-shadow:0 15px 35px rgba(0,0,0,.15);

  }

  .card p{

      margin-top:15px;

  }




/****************************************
              ACTUALITÉS
****************************************/

/* Introduction */
.actualites-intro {
    text-align: center;
    color: #64748b;
    margin: -25px auto 40px;
    max-width: 750px;
    line-height: 1.8;
    font-size: 15px;
}

/* États : chargement, erreur et absence de données */
.actualites-etat {
    text-align: center;
    padding: 45px 15px;
    color: #64748b;
    font-size: 16px;
}

/* Carte actualité */
.news-card {
    position: relative;
    overflow: hidden;
    padding: 0;
    text-decoration: none;
    color: inherit;
    cursor: pointer;
    border-radius: 16px;
    background: #ffffff;
    transition: transform 0.35s ease, box-shadow 0.35s ease;
}

/* Image */
.news-card img {
    display: block;
    width: 100%;
    height: 220px;
    object-fit: cover;
    transition: transform 0.5s ease;
}

/* Image de remplacement si aucune image */
.news-image-placeholder {
    width: 100%;
    height: 220px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #edf3fc;
    color: #3B5998;
    font-size: 55px;
}

/* Contenu de la carte */
.news-content {
    padding: 22px 25px 25px;
}

/* Date de publication */
.news-content span {
    display: inline-block;
    background: rgba(46, 125, 50, 0.10);
    color: #2E7D32;
    padding: 7px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 14px;
}

/* Titre */
.news-content h4 {
    color: #3B5998;
    font-size: 18px;
    font-weight: 800;
    line-height: 1.5;
    margin: 0;
}

/* Résumé */
.news-content p {
    margin-top: 12px;
    margin-bottom: 0;
    color: #555;
    font-size: 14px;
    line-height: 1.7;
}

/* Lien lire la suite */
.news-read {
    display: inline-block;
    margin-top: 18px;
    color: #3B5998 !important;
    font-size: 14px;
    font-weight: 800;
    text-decoration: none;
    transition: color 0.3s ease;
}

.news-read:hover {
    color: #2E7D32 !important;
}

/* Effet au survol */
.news-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 15px 35px rgba(59, 89, 152, 0.18);
}

.news-card:hover img {
    transform: scale(1.06);
}

/* Bouton toutes les actualités */
.actualites-button {
    text-align: center;
    margin-top: 40px;
}

/* Animation lumineuse discrète */
.news-card::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 45%;
    height: 100%;
    background: linear-gradient(
        110deg,
        transparent,
        rgba(255, 255, 255, 0.25),
        transparent
    );
    transform: skewX(-20deg);
    transition: left 0.7s ease;
    pointer-events: none;
    z-index: 2;
}

.news-card:hover::before {
    left: 150%;
}

/****************************************
          RESPONSIVE MOBILE
****************************************/

@media (max-width: 768px) {
    .actualites-intro {
        margin: -10px auto 30px;
        padding: 0 15px;
        font-size: 14px;
    }

    .news-card img,
    .news-image-placeholder {
        height: 200px;
    }

    .news-content {
        padding: 18px;
    }

    .news-content h4 {
        font-size: 16px;
    }

    .news-content p {
        font-size: 13px;
    }

    .actualites-button {
        margin-top: 30px;
    }
}

@media (max-width: 480px) {
    .news-card img,
    .news-image-placeholder {
        height: 180px;
    }

    .news-content {
        padding: 15px;
    }

    .news-content h4 {
        font-size: 15px;
    }
}




/****************************************
 PARTENAIRES
****************************************/

.partenaires{

    overflow:hidden;

}

.section-subtitle{

    max-width:700px;

    margin:15px auto 40px;

    text-align:center;

    color: #2E7D32;

    line-height:1.8;

}

.partner-slider{

    overflow:hidden;

    width:100%;

    position:relative;

}

.partner-track{

    display:flex;

    width:max-content;

    animation:defilement 30s linear infinite;

}

.partner-track:hover{

    animation-play-state:paused;

}

.partner{

    width:220px;

    height:160px;

    margin:0 15px;

    display:flex;

    justify-content:center;

    align-items:center;

    background:#fff;

    border-radius:20px;

    box-shadow:0 8px 20px rgba(0,0,0,.08);

    flex-shrink:0;

    transition:.3s;

}

.partner:hover{

    transform:translateY(-8px);

}

.partner img{

    max-width:150px;

    max-height:90px;

    object-fit:contain;

}

@keyframes defilement{

    0%{

        transform:translateX(0);

    }

    100%{

        transform:translateX(-50%);

    }

}




/****************************************
STATISTIQUES
****************************************/

.stats-section{

    background:linear-gradient(135deg,#f8fbff,#eef6ff);

}

.stat-card{

    text-align:center;

    padding:35px 20px;

    border-radius:20px;

    background:#fff;

    box-shadow:0 15px 35px rgba(0,0,0,.08);

    transition:.4s;

    animation:pulse 3s infinite;

}

.stat-card:hover{

    transform:translateY(-12px) scale(1.05);

    box-shadow:0 25px 50px rgba(59,89,152,.25);

}

.stat-card h3{

    font-size:55px;

    color:var(--primary);

    font-weight:900;

    margin-bottom:10px;

    text-shadow:0 0 12px rgba(59,89,152,.25);

}

.stat-card p{

    font-size:18px;

    font-weight:600;

    color:#555;

}

@keyframes pulse{

    0%{

        transform:scale(1);

    }

    50%{

        transform:scale(1.03);

    }

    100%{

        transform:scale(1);

    }

}



/****************************************
 SECTION INSCRIPTION
****************************************/

.join{

    width:100%;

    background: linear-gradient(
    120deg,
    #3B5998 0%,
    #1F2937 45%,
    #2E7D32 100%
);

    /*
    background: linear-gradient(
    135deg,
    #3B5998,
    #2E7D32
);
    */


    padding:80px 20px;

}

.join-content{

    max-width:900px;

    margin:auto;

    text-align:center;

}

.join h2{

    color:white;

}

.join p{

    color:white;

    margin:25px 0 35px;

}

/****************************************
 RESPONSIVE TABLETTE
****************************************/

@media (max-width:992px){

.content{

    padding:0 25px;

}

.hero{

    min-height:auto;

}

.overlay{

    min-height:auto;
    padding:80px 0;

}

.hero-content{

    flex-direction:column-reverse;
    text-align:center;

}

.hero-text h2{

    text-align:center;
    font-size:34px;

}

.presentation{

    flex-direction:column;

}

.cards.four .card,
.cards.three .card{

    flex:1 1 calc(50% - 15px);

}

}

/****************************************
 RESPONSIVE MOBILE
****************************************/

@media (max-width:768px){

.content{

    padding:0 18px;

}

.hero{

    margin-top:90px;

}

.hero-text h2{

    font-size:28px;

}

.hero-text p{

    font-size:16px;

}

.hero-image img{

    max-width:320px;

}

.section{

    padding:60px 0;

}

.cards{

    flex-direction:column;

}

.cards.four .card,
.cards.three .card{

    flex:1 1 100%;

}

.btn-primary,
.btn-secondary{

    width:100%;
    text-align:center;

}

}

</style>
