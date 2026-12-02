<template>
    <div class="page-galerie-publique">
        <!-- HERO GALERIE -->
        <section class="gallery-hero">
            <div class="overlay">
                <div class="container text-center text-white">
                    <span class="hero-label">CRE DIOUGOP PEULH</span>
                    <h1>Notre Galerie</h1>
                    <p>Découvrez les moments forts, formations et activités du CRE.</p>
                </div>
            </div>
        </section>

        <!-- GALERIE -->
        <section class="gallery-section">
            <div class="container">
                <div class="gallery-heading text-center">
                    <span class="section-label">NOS SOUVENIRS</span>
                    <h2>Nos activités en images</h2>
                    <p>Revivez les moments importants du Centre de Recherche et d'Essais.</p>
                </div>

                <!-- RECHERCHE -->
                <div v-if="!chargement && !erreur && galeries.length > 0" class="gallery-toolbar">
                    <div class="gallery-search">
                        <i class="fa-solid fa-magnifying-glass"></i>
                        <input
                            v-model.trim="recherche"
                            type="search"
                            placeholder="Rechercher une photo, une vidéo, une activité..."
                            aria-label="Rechercher dans la galerie"
                        >
                        <button
                            v-if="recherche"
                            type="button"
                            class="clear-search"
                            aria-label="Effacer la recherche"
                            @click="recherche = ''"
                        >
                            <i class="fa-solid fa-xmark"></i>
                        </button>
                    </div>
                    <div class="gallery-result-count">
                        {{ totalResultats }} résultat{{ totalResultats > 1 ? "s" : "" }}
                    </div>
                </div>

                <!-- FILTRES -->
                <div v-if="galeries.length > 0 && !chargement && !erreur" class="gallery-filters">
                    <button
                        v-for="option in filtres"
                        :key="option.value"
                        type="button"
                        :class="{ actif: filtreActif === option.value }"
                        @click="filtreActif = option.value"
                    >
                        {{ option.label }}
                    </button>
                </div>

                <!-- CHARGEMENT -->
                <div v-if="chargement" class="galerie-etat">
                    <i class="fa-solid fa-spinner fa-spin"></i>
                    <p>Chargement de la galerie...</p>
                </div>

                <!-- ERREUR -->
                <div v-else-if="erreur" class="galerie-etat erreur">
                    <i class="fa-solid fa-circle-exclamation"></i>
                    <p>{{ erreur }}</p>
                    <button type="button" @click="chargerGalerie">Réessayer</button>
                </div>

                <!-- AUCUN CONTENU -->
                <div v-else-if="galeries.length === 0" class="galerie-etat">
                    <i class="fa-regular fa-images"></i>
                    <h3>Aucun contenu disponible</h3>
                    <p>Les photos, vidéos et activités du centre seront bientôt disponibles.</p>
                </div>

                <!-- AUCUN RÉSULTAT DE RECHERCHE / FILTRE -->
                <div v-else-if="galeriesFiltrees.length === 0" class="galerie-etat empty-search">
                    <i class="fa-solid fa-magnifying-glass"></i>
                    <h3>Aucun résultat trouvé</h3>
                    <p>Essayez un autre mot-clé ou modifiez le filtre sélectionné.</p>
                    <button type="button" @click="reinitialiserRecherche">
                        Réinitialiser la recherche
                    </button>
                </div>

                <!-- CARTES DE LA GALERIE -->
                <div v-else class="row g-4">
                    <div
                        v-for="galerie in galeriesPaginees"
                        :key="galerie.id"
                        class="col-md-6 col-lg-4"
                    >
                        <article class="gallery-card">
                            <!-- PHOTO -->
                            <div
                                v-if="galerie.image"
                                class="gallery-media"
                                @click="ouvrirMedia(galerie)"
                            >
                                <img
                                    :src="urlImage(galerie.image)"
                                    :alt="galerie.titre"
                                    loading="lazy"
                                    @error="imageErreur"
                                >
                                <span class="media-action">
                                    <i class="fa-solid fa-magnifying-glass-plus"></i>
                                    <span>Agrandir</span>
                                </span>
                            </div>

                            <!-- VIDÉO LOCALE -->
                            <div v-else-if="galerie.video" class="gallery-media">
                                <video
                                    :src="urlImage(galerie.video)"
                                    controls
                                    preload="metadata"
                                    playsinline
                                ></video>
                            </div>

                            <!-- LIEN VIDÉO EXTERNE -->
                            <div v-else-if="galerie.video_url" class="gallery-media video-externe">
                                <a
                                    :href="galerie.video_url"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="video-link"
                                    :aria-label="'Regarder ' + galerie.titre"
                                >
                                    <i class="fa-brands fa-youtube"></i>
                                    <span>Regarder la vidéo</span>
                                    <i class="fa-solid fa-arrow-up-right-from-square"></i>
                                </a>
                            </div>

                            <!-- CONTENU SANS MÉDIA -->
                            <div v-else class="gallery-media gallery-placeholder">
                                <i :class="iconeType(galerie.type)"></i>
                            </div>

                            <!-- INFORMATIONS -->
                            <div class="gallery-content">
                                <span :class="['type-badge', 'type-' + galerie.type]">
                                    <i :class="iconeType(galerie.type)"></i>
                                    {{ libelleType(galerie.type) }}
                                </span>
                                <h3>{{ galerie.titre }}</h3>
                                <p v-if="galerie.description">{{ galerie.description }}</p>
                                <div v-if="galerie.created_at" class="gallery-date">
                                    <i class="fa-regular fa-calendar"></i>
                                    {{ formaterDate(galerie.created_at) }}
                                </div>
                            </div>
                        </article>
                    </div>
                </div>

                <!-- PAGINATION -->
                <nav
                    v-if="totalPages > 1"
                    class="gallery-pagination"
                    aria-label="Pagination de la galerie"
                >
                    <button
                        type="button"
                        class="page-btn page-arrow"
                        :disabled="pageActuelle === 1"
                        aria-label="Page précédente"
                        @click="changerPage(pageActuelle - 1)"
                    >
                        <i class="fa-solid fa-chevron-left"></i>
                        <span>Précédent</span>
                    </button>

                    <button
                        v-for="page in pagesVisibles"
                        :key="page"
                        type="button"
                        class="page-btn page-number"
                        :class="{ actif: page === pageActuelle }"
                        :aria-current="page === pageActuelle ? 'page' : undefined"
                        @click="changerPage(page)"
                    >
                        {{ page }}
                    </button>

                    <button
                        type="button"
                        class="page-btn page-arrow"
                        :disabled="pageActuelle === totalPages"
                        aria-label="Page suivante"
                        @click="changerPage(pageActuelle + 1)"
                    >
                        <span>Suivant</span>
                        <i class="fa-solid fa-chevron-right"></i>
                    </button>
                </nav>

                <div v-if="totalResultats > 0 && !chargement && !erreur" class="pagination-info">
                    Affichage de {{ debutResultats }} à {{ finResultats }}
                    sur {{ totalResultats }} contenu{{ totalResultats > 1 ? "s" : "" }}
                </div>
            </div>
        </section>

        <!-- APERÇU PHOTO -->
        <Teleport to="body">
            <div
                v-if="mediaOuvert"
                class="lightbox"
                @click.self="fermerMedia"
                @keydown.esc="fermerMedia"
            >
                <button
                    type="button"
                    class="lightbox-close"
                    aria-label="Fermer"
                    @click="fermerMedia"
                >×</button>

                <div class="lightbox-content">
                    <img
                        v-if="mediaSelectionne?.image"
                        :src="urlImage(mediaSelectionne.image)"
                        :alt="mediaSelectionne.titre"
                    >
                    <h3>{{ mediaSelectionne?.titre }}</h3>
                    <p>{{ mediaSelectionne?.description }}</p>
                </div>
            </div>
        </Teleport>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, onBeforeUnmount } from "vue";
import api from "@/api/api";

const galeries = ref([]);
const chargement = ref(false);
const erreur = ref("");

const URL_STOCKAGE = "http://127.0.0.1:8000/storage/";
const filtreActif = ref("tous");
const recherche = ref("");
const pageActuelle = ref(1);
const elementsParPage = 3;

const filtres = [
    { label: "Tout", value: "tous" },
    { label: "Photos", value: "photo" },
    { label: "Vidéos", value: "video" },
    { label: "Activités", value: "activite" },
];

const mediaOuvert = ref(false);
const mediaSelectionne = ref(null);

const urlImage = (fichier) => {
    if (!fichier) return "";
    return /^https?:\/\//i.test(fichier)
        ? fichier
        : URL_STOCKAGE + fichier.replace(/^\/+/, "");
};

const iconeType = (type) => ({
    photo: "fa-solid fa-image",
    video: "fa-solid fa-video",
    activite: "fa-solid fa-calendar-check",
}[type] || "fa-solid fa-images");

const libelleType = (type) => ({
    photo: "Photo",
    video: "Vidéo",
    activite: "Activité du centre",
}[type] || "Galerie");

const formaterDate = (date) => {
    if (!date) return "";
    const valeur = new Date(date);
    if (isNaN(valeur.getTime())) return "";
    return valeur.toLocaleDateString("fr-FR", {
        day: "numeric",
        month: "long",
        year: "numeric",
    });
};

// Recherche + filtre par catégorie
const galeriesFiltrees = computed(() => {
    const motCle = recherche.value
        .toLocaleLowerCase("fr-FR")
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "");

    return galeries.value.filter((galerie) => {
        const correspondType =
            filtreActif.value === "tous" || galerie.type === filtreActif.value;

        const contenu = [
            galerie.titre,
            galerie.description,
            libelleType(galerie.type),
        ]
            .filter(Boolean)
            .join(" ")
            .toLocaleLowerCase("fr-FR")
            .normalize("NFD")
            .replace(/[\u0300-\u036f]/g, "");

        return correspondType && (!motCle || contenu.includes(motCle));
    });
});

// Nombre total de pages
const totalResultats = computed(() => galeriesFiltrees.value.length);
const totalPages = computed(() =>
    Math.ceil(totalResultats.value / elementsParPage)
);

// Contenus de la page actuelle
const galeriesPaginees = computed(() => {
    const debut = (pageActuelle.value - 1) * elementsParPage;
    return galeriesFiltrees.value.slice(debut, debut + elementsParPage);
});

// Numéros de pages affichés
const pagesVisibles = computed(() => {
    const total = totalPages.value;
    const actuelle = pageActuelle.value;
    const debut = Math.max(1, Math.min(actuelle - 2, total - 4));
    const fin = Math.min(total, debut + 4);
    return Array.from({ length: fin - debut + 1 }, (_, index) => debut + index);
});

const debutResultats = computed(() =>
    totalResultats.value === 0 ? 0 : (pageActuelle.value - 1) * elementsParPage + 1
);
const finResultats = computed(() =>
    Math.min(pageActuelle.value * elementsParPage, totalResultats.value)
);

// Revenir à la première page après une recherche ou un changement de filtre
watch([recherche, filtreActif], () => {
    pageActuelle.value = 1;
});

// Si le nombre de résultats diminue, revenir sur une page valide
watch(totalPages, (total) => {
    if (pageActuelle.value > total) {
        pageActuelle.value = Math.max(1, total);
    }
});

const changerPage = (page) => {
    if (page < 1 || page > totalPages.value) return;
    pageActuelle.value = page;
    const section = document.querySelector(".gallery-section");
    section?.scrollIntoView({ behavior: "smooth", block: "start" });
};

const reinitialiserRecherche = () => {
    recherche.value = "";
    filtreActif.value = "tous";
    pageActuelle.value = 1;
};

const imageErreur = (event) => {
    event.target.style.display = "none";
};

const ouvrirMedia = (galerie) => {
    if (!galerie.image) return;
    mediaSelectionne.value = galerie;
    mediaOuvert.value = true;
    document.body.style.overflow = "hidden";
};

const fermerMedia = () => {
    mediaOuvert.value = false;
    mediaSelectionne.value = null;
    document.body.style.overflow = "";
};

const chargerGalerie = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/galeries");
        const donnees = reponse.data.data;

        galeries.value = Array.isArray(donnees)
            ? donnees.filter((galerie) =>
                galerie.is_active === true ||
                galerie.is_active === 1 ||
                galerie.is_active === "1"
            ).sort((a, b) => {
                // Le contenu le plus récemment ajouté apparaît en premier.
                const dateA = new Date(a.created_at || 0).getTime();
                const dateB = new Date(b.created_at || 0).getTime();
                return dateB - dateA || Number(b.id || 0) - Number(a.id || 0);
            })
            : [];

        pageActuelle.value = 1;
    } catch (error) {
        console.error("Erreur chargement galerie :", error);
        erreur.value =
            error.response?.data?.message ||
            "Impossible de charger la galerie. Veuillez réessayer.";
    } finally {
        chargement.value = false;
    }
};

const gererEchap = (event) => {
    if (event.key === "Escape" && mediaOuvert.value) fermerMedia();
};

onMounted(() => {
    chargerGalerie();
    window.addEventListener("keydown", gererEchap);
});

onBeforeUnmount(() => {
    window.removeEventListener("keydown", gererEchap);
    document.body.style.overflow = "";
});
</script>

<style scoped>
.page-galerie-publique {
    width: 100%;
}

/* HERO */
.gallery-hero {
    min-height: 350px;
    background: url("@/assets/images/formation.jpg") center/cover no-repeat;
}

.overlay {
    min-height: 350px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 40px 20px;
    background: linear-gradient(135deg, rgba(59, 89, 152, .91), rgba(46, 125, 50, .86));
}

.hero-label,
.section-label {
    display: inline-block;
    margin-bottom: 12px;
    color: #bfe8c1;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 2px;
}

.gallery-hero h1 {
    margin-bottom: 15px;
    color: #fff;
    font-size: 55px;
    font-weight: 900;
}

.gallery-hero p {
    margin: 0;
    color: #fff;
    font-size: 19px;
}

/* SECTION */
.gallery-section {
    padding: 80px 0;
    background: var(--color-background, #f8fafc);
}

.gallery-heading {
    margin-bottom: 35px;
}

.section-label {
    color: #2e7d32;
}

.gallery-section h2 {
    margin-bottom: 12px;
    color: var(--color-primary, #3b5998);
    font-size: 40px;
    font-weight: 900;
}

.gallery-heading p {
    color: #64748b;
    font-size: 16px;
}

/* RECHERCHE */
.gallery-toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
    margin: 0 auto 22px;
    max-width: 850px;
}

.gallery-search {
    position: relative;
    display: flex;
    align-items: center;
    flex: 1;
    min-width: 0;
    height: 52px;
    padding: 0 16px;
    border: 1px solid #e1e8f1;
    border-radius: 13px;
    background: #fff;
    box-shadow: 0 5px 18px rgba(59, 89, 152, .06);
    transition: .25s ease;
}

.gallery-search:focus-within {
    border-color: #3b5998;
    box-shadow: 0 0 0 4px rgba(59, 89, 152, .10);
}

.gallery-search > i {
    margin-right: 11px;
    color: #3b5998;
}

.gallery-search input {
    width: 100%;
    height: 100%;
    border: 0;
    outline: 0;
    background: transparent;
    color: #173b63;
    font-size: 14px;
}

.gallery-search input::placeholder {
    color: #9aa8b8;
}

.clear-search {
    display: grid;
    place-items: center;
    width: 30px;
    height: 30px;
    flex: 0 0 30px;
    border: 0;
    border-radius: 50%;
    background: #edf2f8;
    color: #52647a;
}

.gallery-result-count {
    color: #64748b;
    font-size: 13px;
    font-weight: 700;
    white-space: nowrap;
}

/* FILTRES */
.gallery-filters {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 35px;
}

.gallery-filters button {
    padding: 10px 20px;
    border: 1px solid #dce4ef;
    border-radius: 25px;
    background: #fff;
    color: #3b5998;
    font-size: 13px;
    font-weight: 700;
    transition: .25s;
    cursor: pointer;
}

.gallery-filters button:hover,
.gallery-filters button.actif {
    border-color: #3b5998;
    background: #3b5998;
    color: #fff;
}

/* CARTES */
.gallery-card {
    height: 100%;
    overflow: hidden;
    border: 1px solid rgba(226, 232, 240, .8);
    border-radius: 18px;
    background: #fff;
    box-shadow: 0 8px 25px rgba(59, 89, 152, .08);
    transition: .3s ease;
}

.gallery-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 16px 35px rgba(59, 89, 152, .15);
}

.gallery-media {
    position: relative;
    height: 245px;
    overflow: hidden;
    background: #edf3fc;
}

.gallery-media img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform .5s ease;
}

.gallery-card:hover .gallery-media img {
    transform: scale(1.05);
}

.gallery-media video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    background: #101827;
}

.media-action {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 8px;
    background: rgba(13, 32, 57, .45);
    color: #fff;
    font-size: 24px;
    font-weight: 700;
    opacity: 0;
    cursor: pointer;
    transition: .25s;
}

.media-action span {
    font-size: 12px;
}

.gallery-media:hover .media-action {
    opacity: 1;
}

/* VIDÉO EXTERNE */
.video-externe {
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #3b5998, #2e7d32);
}

.video-link {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    color: #fff;
    font-weight: 700;
    text-decoration: none;
}

.video-link i:first-child {
    font-size: 65px;
}

.video-link span {
    font-size: 16px;
}

.video-link:hover {
    color: #e6f4e7;
}

/* PLACEHOLDER */
.gallery-placeholder {
    display: flex;
    align-items: center;
    justify-content: center;
    color: #3b5998;
    font-size: 60px;
}

/* CONTENU */
.gallery-content {
    padding: 20px;
}

.type-badge {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    margin-bottom: 12px;
    padding: 6px 11px;
    border-radius: 20px;
    background: #e8eef8;
    color: #3b5998;
    font-size: 11px;
    font-weight: 800;
}

.type-video {
    background: #ffebee;
    color: #c62828;
}

.type-activite {
    background: #e8f5e9;
    color: #2e7d32;
}

.gallery-content h3 {
    margin-bottom: 9px;
    color: #173b63;
    font-size: 19px;
    font-weight: 800;
}

.gallery-content p {
    margin-bottom: 15px;
    color: #64748b;
    font-size: 14px;
    line-height: 1.7;
}

.gallery-date {
    display: flex;
    align-items: center;
    gap: 8px;
    padding-top: 12px;
    border-top: 1px solid #edf1f7;
    color: #94a3b8;
    font-size: 12px;
}

.gallery-date i {
    color: #2e7d32;
}

/* PAGINATION - PLUS VISIBLE */
.gallery-pagination {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    width: fit-content;
    max-width: 100%;
    margin: 48px auto 0;
    padding: 16px 20px;
    border: 1px solid #dbe5f1;
    border-radius: 18px;
    background: #ffffff;
    box-shadow: 0 10px 28px rgba(37, 64, 105, .12);
}

.page-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    min-width: 48px;
    height: 48px;
    padding: 0 16px;
    border: 2px solid #cbd8e8;
    border-radius: 12px;
    background: #f5f8fc;
    color: #294d83;
    font-size: 15px;
    font-weight: 800;
    transition: .2s ease;
    cursor: pointer;
}

.page-number {
    min-width: 48px;
    padding: 0;
    font-size: 16px;
}

.page-btn:hover:not(:disabled) {
    border-color: #2e7d32;
    background: #eaf5eb;
    color: #25652a;
    transform: translateY(-2px);
}

.page-btn.page-number.actif {
    border-color: #3b5998;
    background: #3b5998;
    color: #ffffff;
    box-shadow: 0 5px 13px rgba(59, 89, 152, .3);
}

.page-btn:disabled {
    border-color: #e5eaf1;
    background: #f3f5f8;
    color: #aab4c1;
    opacity: 1;
    cursor: not-allowed;
}

.pagination-info {
    margin-top: 16px;
    color: #52647a;
    font-size: 13px;
    font-weight: 700;
    text-align: center;
}

/* CHARGEMENT ET ÉTATS */
.galerie-etat {
    padding: 55px 15px;
    color: #64748b;
    text-align: center;
    font-size: 16px;
}

.galerie-etat > i {
    display: block;
    margin-bottom: 15px;
    color: #3b5998;
    font-size: 40px;
}

.galerie-etat h3 {
    color: #173b63;
    font-weight: 800;
}

.galerie-etat p {
    margin-bottom: 0;
}

.galerie-etat.erreur {
    color: #c62828;
}

.galerie-etat.erreur > i {
    color: #c62828;
}

.galerie-etat button {
    margin-top: 15px;
    padding: 10px 18px;
    border: 0;
    border-radius: 8px;
    background: #3b5998;
    color: #fff;
    font-weight: 700;
    cursor: pointer;
}

/* APERÇU PHOTO */
.lightbox {
    position: fixed;
    inset: 0;
    z-index: 99999;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 25px;
    background: rgba(0, 0, 0, .92);
}

.lightbox-content {
    max-width: 950px;
    max-height: 90vh;
    text-align: center;
}

.lightbox-content img {
    display: block;
    max-width: 100%;
    max-height: 75vh;
    margin: 0 auto 15px;
    border-radius: 8px;
    object-fit: contain;
}

.lightbox-content h3 {
    color: #fff;
}

.lightbox-content p {
    color: #d1d5db;
}

.lightbox-close {
    position: absolute;
    top: 20px;
    right: 25px;
    width: 42px;
    height: 42px;
    border: 0;
    border-radius: 50%;
    background: #fff;
    color: #173b63;
    font-size: 28px;
    cursor: pointer;
}

/* RESPONSIVE */
@media (max-width: 768px) {
    .gallery-hero,
    .overlay {
        min-height: 270px;
    }

    .gallery-hero h1 {
        font-size: 35px;
    }

    .gallery-hero p {
        font-size: 15px;
    }

    .gallery-section {
        padding: 55px 0;
    }

    .gallery-section h2 {
        font-size: 29px;
    }

    .gallery-media {
        height: 230px;
    }

    .gallery-toolbar {
        align-items: stretch;
        flex-direction: column;
    }

    .gallery-result-count {
        text-align: right;
    }
}

@media (max-width: 480px) {
    .gallery-hero h1 {
        font-size: 30px;
    }

    .gallery-filters {
        gap: 7px;
    }

    .gallery-filters button {
        padding: 9px 13px;
        font-size: 12px;
    }

    .gallery-content {
        padding: 16px;
    }

    .gallery-pagination {
        gap: 7px;
        padding: 12px;
        margin-top: 35px;
        border-radius: 14px;
    }

    .page-btn {
        min-width: 42px;
        height: 44px;
        padding: 0 11px;
        font-size: 13px;
    }

    .page-btn.page-number {
        min-width: 42px;
        padding: 0;
    }

    .page-arrow span {
        display: none;
    }
}
</style>
