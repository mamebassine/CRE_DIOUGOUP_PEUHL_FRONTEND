<template>
    <div>
        <div class="actu-container">

            <!-- EN-TÊTE -->
            <div class="page-header">
                <div>
                    <h1>Actualités</h1>
                    <p>
                        Écrivez et gérez les articles affichés sur la page
                        publique « Actualités » du site.
                    </p>
                </div>

                <div class="header-actions">
                    <button
                        type="button"
                        class="btn-actualiser"
                        @click="chargerActualites"
                        :disabled="chargement"
                    >
                        {{ chargement ? "Chargement..." : "Actualiser" }}
                    </button>

                    <button
                        type="button"
                        class="btn-nouveau"
                        @click="ouvrirNouveau"
                    >
                        + Nouvelle actualité
                    </button>
                </div>
            </div>

            <!-- STATISTIQUES -->
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Total des articles</span>
                    <strong>{{ actualites.length }}</strong>
                </div>

                <div class="stat-card publie">
                    <span>Publiés</span>
                    <strong>{{ nombrePublies }}</strong>
                </div>

                <div class="stat-card brouillon">
                    <span>Brouillons</span>
                    <strong>{{ actualites.length - nombrePublies }}</strong>
                </div>
            </div>

            <!-- MESSAGES -->
            <p v-if="message" class="alerte succes">{{ message }}</p>
            <p v-if="erreur" class="alerte erreur">{{ erreur }}</p>

            <!-- FILTRES -->
            <div class="filtres">
                <input
                    v-model="filtres.recherche"
                    type="text"
                    placeholder="Rechercher un article..."
                >

                <select v-model="filtres.statut">
                    <option value="">Tous les articles</option>
                    <option value="publie">Publiés</option>
                    <option value="brouillon">Brouillons</option>
                </select>
            </div>

            <!-- LISTE -->
            <div v-if="chargement" class="vide">
                Chargement des articles...
            </div>

            <div v-else-if="actualites.length === 0" class="vide">
                <div class="vide-icone">📰</div>
                <h3>Aucun article pour le moment</h3>
                <p>Cliquez sur « Nouvelle actualité » pour écrire le premier.</p>
            </div>

            <div v-else-if="actualitesFiltrees.length === 0" class="vide">
                Aucun article ne correspond à votre recherche.
            </div>

            <div v-else class="grille">

                <article
                    v-for="actualite in actualitesFiltrees"
                    :key="actualite.id"
                    class="carte"
                    :class="{ 'carte-brouillon': !actualite.is_published }"
                >

                    <div class="carte-image">
                        <img
                            v-if="actualite.image"
                            :src="urlImage(actualite.image)"
                            :alt="actualite.titre"
                        >

                        <div v-else class="carte-sans-image">
                            <i class="fas fa-newspaper"></i>
                        </div>

                        <span
                            :class="[
                                'badge-publication',
                                actualite.is_published ? 'publie' : 'brouillon'
                            ]"
                        >
                            {{ actualite.is_published ? "Publié" : "Brouillon" }}
                        </span>
                    </div>

                    <div class="carte-corps">
                        <small class="carte-date">
                            <i class="fas fa-calendar"></i>
                            {{ formaterDate(actualite.date_publication) }}
                        </small>

                        <h3>{{ actualite.titre }}</h3>

                        <p>{{ actualite.resume }}</p>
                    </div>

                    <div class="carte-actions">
                        <button
                            type="button"
                            class="btn-modifier"
                            @click="ouvrirModification(actualite)"
                        >
                            Modifier
                        </button>

                        <button
                            type="button"
                            class="btn-publication"
                            :disabled="actionEnCours === actualite.id"
                            @click="basculerPublication(actualite)"
                        >
                            {{ actualite.is_published ? "Masquer" : "Publier" }}
                        </button>

                        <button
                            type="button"
                            class="btn-supprimer"
                            :disabled="actionEnCours === actualite.id"
                            @click="supprimerActualite(actualite)"
                        >
                            Supprimer
                        </button>
                    </div>

                </article>

            </div>
        </div>

        <!-- FENÊTRE : NOUVEL ARTICLE / MODIFICATION -->
        <Teleport to="body">

            <div v-if="mode === 'formulaire'" class="adm-overlay">

                <div class="adm-modal">

                    <div class="adm-header">
                        <h2>
                            {{ enEdition ? "Modifier l'actualité" : "Nouvelle actualité" }}
                        </h2>

                        <button
                            type="button"
                            class="adm-croix"
                            aria-label="Fermer"
                            @click="fermerFormulaire"
                        >
                            ×
                        </button>
                    </div>

                    <div class="adm-formulaire">

                        <label>Titre *</label>
                        <input
                            v-model="form.titre"
                            type="text"
                            maxlength="255"
                            placeholder="Titre de l'article"
                        >

                        <label>
                            Résumé * (affiché sur la carte)
                            <span class="compteur">{{ form.resume.length }} / 500</span>
                        </label>
                        <textarea
                            v-model="form.resume"
                            rows="3"
                            maxlength="500"
                            placeholder="Une ou deux phrases qui donnent envie de lire l'article"
                        ></textarea>

                        <label>Contenu complet *</label>
                        <textarea
                            v-model="form.contenu"
                            rows="10"
                            placeholder="Le texte complet de l'article. Laissez une ligne vide pour changer de paragraphe."
                        ></textarea>

                        <label>Date de publication</label>
                        <input v-model="form.date_publication" type="date">

                        <label>Photo (facultatif)</label>

                        <!-- Aperçu -->
                        <div v-if="apercu || imageActuelle" class="apercu">
                            <img :src="apercu || imageActuelle" alt="Aperçu de la photo">
                        </div>

                        <input
                            ref="champImage"
                            type="file"
                            accept="image/png,image/jpeg,image/webp"
                            @change="selectionnerImage"
                        >

                        <small class="aide">
                            Formats : JPG, PNG ou WEBP. Taille maximale : 4 Mo.
                        </small>

                        <button
                            v-if="apercu"
                            type="button"
                            class="lien-action"
                            @click="viderImageChoisie"
                        >
                            Annuler la nouvelle photo
                        </button>

                        <label
                            v-if="enEdition && enEdition.image && !apercu"
                            class="case"
                        >
                            <input v-model="form.supprimer_image" type="checkbox">
                            Supprimer la photo actuelle
                        </label>

                        <label class="case">
                            <input v-model="form.is_published" type="checkbox">
                            Publier sur le site
                        </label>

                        <small class="aide">
                            Décochez cette case pour garder l'article en brouillon :
                            il ne sera pas visible par les visiteurs.
                        </small>

                        <p v-if="erreurModal" class="alerte erreur">
                            {{ erreurModal }}
                        </p>

                    </div>

                    <div class="adm-footer">
                        <button
                            type="button"
                            class="btn-annuler"
                            @click="fermerFormulaire"
                        >
                            Annuler
                        </button>

                        <button
                            type="button"
                            class="btn-enregistrer"
                            :disabled="enregistrement"
                            @click="enregistrer"
                        >
                            {{ enregistrement ? "Enregistrement..." : "Enregistrer" }}
                        </button>
                    </div>

                </div>

            </div>

        </Teleport>
    </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onBeforeUnmount } from "vue";
import api from "@/api/api";

const actualites = ref([]);
const chargement = ref(false);
const erreur = ref("");
const message = ref("");
const actionEnCours = ref(null);

const filtres = reactive({
    recherche: "",
    statut: ""
});

// Fenêtre du formulaire
const mode = ref("");
const enEdition = ref(null);
const enregistrement = ref(false);
const erreurModal = ref("");

// Photo choisie
const champImage = ref(null);
const fichierImage = ref(null);
const apercu = ref("");

const form = reactive({
    titre: "",
    resume: "",
    contenu: "",
    date_publication: "",
    is_published: true,
    supprimer_image: false
});

// Adresse du stockage Laravel (photos téléversées)
const URL_STOCKAGE = "http://127.0.0.1:8000/storage/";

const TYPES_IMAGES = ["image/jpeg", "image/png", "image/webp"];

// Récupérer tous les articles (publiés et brouillons)
const chargerActualites = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/gestion-actualites");

        actualites.value = reponse.data.data || [];

    } catch (error) {
        console.error("Erreur chargement des actualités :", error);

        erreur.value =
            error.response?.data?.message ||
            "Impossible de récupérer les actualités.";
    } finally {
        chargement.value = false;
    }
};

const nombrePublies = computed(() => {
    return actualites.value.filter(a => a.is_published).length;
});

// Articles après application des filtres
const actualitesFiltrees = computed(() => {
    const recherche = filtres.recherche.trim().toLowerCase();

    return actualites.value.filter((actualite) => {
        if (filtres.statut === "publie" && !actualite.is_published) {
            return false;
        }

        if (filtres.statut === "brouillon" && actualite.is_published) {
            return false;
        }

        if (recherche) {
            const texte = `${actualite.titre} ${actualite.resume}`.toLowerCase();

            if (!texte.includes(recherche)) return false;
        }

        return true;
    });
});

// Photo : adresse complète ou fichier du stockage
const urlImage = (image) => {
    if (!image) return "";

    return /^https?:\/\//.test(image)
        ? image
        : URL_STOCKAGE + image.replace(/^\/+/, "");
};

// Photo actuelle de l'article en cours de modification
const imageActuelle = computed(() => {
    if (
        !enEdition.value?.image ||
        form.supprimer_image ||
        apercu.value
    ) {
        return "";
    }

    return urlImage(enEdition.value.image);
});

// Date AAAA-MM-JJ → JJ/MM/AAAA
const formaterDate = (date) => {
    if (!date) return "";

    const [annee, mois, jour] = String(date).slice(0, 10).split("-");

    return `${jour}/${mois}/${annee}`;
};

// Date du jour au format AAAA-MM-JJ
const dateDuJour = () => {
    const maintenant = new Date();
    const mois = String(maintenant.getMonth() + 1).padStart(2, "0");
    const jour = String(maintenant.getDate()).padStart(2, "0");

    return `${maintenant.getFullYear()}-${mois}-${jour}`;
};

// Oublier la photo choisie (pas encore envoyée)
const viderImageChoisie = () => {
    if (apercu.value) {
        URL.revokeObjectURL(apercu.value);
    }

    apercu.value = "";
    fichierImage.value = null;

    if (champImage.value) {
        champImage.value.value = "";
    }
};

// Choisir une photo
const selectionnerImage = (event) => {
    const fichier = event.target.files[0];

    if (!fichier) return;

    if (!TYPES_IMAGES.includes(fichier.type)) {
        erreurModal.value = "La photo doit être au format JPG, PNG ou WEBP.";
        viderImageChoisie();
        return;
    }

    if (fichier.size > 4 * 1024 * 1024) {
        erreurModal.value = "La photo ne doit pas dépasser 4 Mo.";
        viderImageChoisie();
        return;
    }

    erreurModal.value = "";

    if (apercu.value) {
        URL.revokeObjectURL(apercu.value);
    }

    fichierImage.value = fichier;
    apercu.value = URL.createObjectURL(fichier);
    form.supprimer_image = false;
};

// Ouvrir le formulaire vide
const ouvrirNouveau = () => {
    viderImageChoisie();

    enEdition.value = null;
    erreurModal.value = "";

    form.titre = "";
    form.resume = "";
    form.contenu = "";
    form.date_publication = dateDuJour();
    form.is_published = true;
    form.supprimer_image = false;

    mode.value = "formulaire";
};

// Ouvrir le formulaire rempli
const ouvrirModification = (actualite) => {
    viderImageChoisie();

    enEdition.value = actualite;
    erreurModal.value = "";

    form.titre = actualite.titre || "";
    form.resume = actualite.resume || "";
    form.contenu = actualite.contenu || "";
    form.date_publication = actualite.date_publication
        ? String(actualite.date_publication).slice(0, 10)
        : dateDuJour();
    form.is_published = !!actualite.is_published;
    form.supprimer_image = false;

    mode.value = "formulaire";
};

const fermerFormulaire = () => {
    viderImageChoisie();

    mode.value = "";
    enEdition.value = null;
    erreurModal.value = "";
};

// Enregistrer (création ou modification)
const enregistrer = async () => {
    erreurModal.value = "";

    if (
        !form.titre.trim() ||
        !form.resume.trim() ||
        !form.contenu.trim()
    ) {
        erreurModal.value =
            "Veuillez remplir le titre, le résumé et le contenu.";
        return;
    }

    if (form.resume.length > 500) {
        erreurModal.value = "Le résumé ne doit pas dépasser 500 caractères.";
        return;
    }

    enregistrement.value = true;

    try {
        const donnees = new FormData();

        donnees.append("titre", form.titre.trim());
        donnees.append("resume", form.resume.trim());
        donnees.append("contenu", form.contenu.trim());

        if (form.date_publication) {
            donnees.append("date_publication", form.date_publication);
        }

        donnees.append("is_published", form.is_published ? "1" : "0");

        if (fichierImage.value) {
            donnees.append("image", fichierImage.value);
        } else if (enEdition.value && form.supprimer_image) {
            donnees.append("supprimer_image", "1");
        }

        let reponse;

        if (enEdition.value) {
            // Laravel reçoit ce POST comme une requête PUT
            donnees.append("_method", "PUT");

            reponse = await api.post(
                `/auth/actualites/${enEdition.value.id}`,
                donnees
            );
        } else {
            reponse = await api.post("/auth/actualites", donnees);
        }

        message.value =
            reponse.data.message || "L'actualité a été enregistrée.";

        fermerFormulaire();
        await chargerActualites();

    } catch (error) {
        console.error("Erreur enregistrement actualité :", error);

        const erreursValidation = error.response?.data?.errors;

        if (erreursValidation) {
            erreurModal.value = Object.values(erreursValidation)
                .flat()
                .join(" ");
        } else {
            erreurModal.value =
                error.response?.data?.message ||
                "Impossible d'enregistrer l'actualité.";
        }
    } finally {
        enregistrement.value = false;
    }
};

// Publier ou masquer un article
const basculerPublication = async (actualite) => {
    if (actionEnCours.value !== null) return;

    actionEnCours.value = actualite.id;
    erreur.value = "";
    message.value = "";

    const etaitPublie = actualite.is_published;

    try {
        await api.put(`/auth/actualites/${actualite.id}`, {
            titre: actualite.titre,
            resume: actualite.resume,
            contenu: actualite.contenu,
            date_publication: String(actualite.date_publication).slice(0, 10),
            is_published: !etaitPublie
        });

        message.value = etaitPublie
            ? "L'article est maintenant masqué (brouillon)."
            : "L'article est maintenant publié sur le site.";

        await chargerActualites();

    } catch (error) {
        console.error("Erreur publication :", error);

        erreur.value =
            error.response?.data?.message ||
            "Impossible de modifier la publication.";
    } finally {
        actionEnCours.value = null;
    }
};

// Supprimer un article
const supprimerActualite = async (actualite) => {
    if (actionEnCours.value !== null) return;

    const confirmation = window.confirm(
        `Voulez-vous vraiment supprimer l'article « ${actualite.titre} » ? Cette action est définitive.`
    );

    if (!confirmation) return;

    actionEnCours.value = actualite.id;
    erreur.value = "";
    message.value = "";

    try {
        await api.delete(`/auth/actualites/${actualite.id}`);

        message.value = "L'article a été supprimé.";

        await chargerActualites();

    } catch (error) {
        console.error("Erreur suppression :", error);

        erreur.value =
            error.response?.data?.message ||
            "Impossible de supprimer l'article.";
    } finally {
        actionEnCours.value = null;
    }
};

onMounted(() => {
    chargerActualites();
});

onBeforeUnmount(() => {
    viderImageChoisie();
});
</script>

<style scoped>

/* =========================
   PAGE
========================= */

.actu-container {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    padding: 25px;
    box-sizing: border-box;
}

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.page-header h1 {
    color: #3B5998;
    margin-bottom: 8px;
}

.page-header p {
    color: #777;
}

.header-actions {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

button {
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 13px;
    font-family: inherit;
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.btn-actualiser {
    background: #f0f3f8;
    color: #3B5998;
    padding: 11px 18px;
    font-weight: 600;
}

.btn-nouveau {
    background: #2E7D32;
    color: white;
    padding: 11px 18px;
    font-weight: 600;
}

.btn-nouveau:hover {
    background: #256529;
}

/* =========================
   STATISTIQUES
========================= */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 15px;
    margin-bottom: 25px;
}

.stat-card {
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #0000000d;
    border-left: 4px solid #3B5998;
    display: flex;
    flex-direction: column;
    gap: 10px;
    min-width: 0;
}

.stat-card span {
    color: #777;
    font-size: 14px;
}

.stat-card strong {
    font-size: 26px;
    color: #3B5998;
}

.stat-card.publie {
    border-color: #2E7D32;
}

.stat-card.publie strong {
    color: #2E7D32;
}

.stat-card.brouillon {
    border-color: #e69b19;
}

.stat-card.brouillon strong {
    color: #e69b19;
}

/* =========================
   MESSAGES ET FILTRES
========================= */

.alerte {
    padding: 12px 14px;
    border-radius: 8px;
    margin-bottom: 16px;
}

.alerte.succes {
    background: #e8f5e9;
    color: #2E7D32;
}

.alerte.erreur {
    background: #ffebee;
    color: #c62828;
}

.filtres {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 20px;
}

.filtres input,
.filtres select {
    padding: 11px 12px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 14px;
    font-family: inherit;
    background: white;
}

.filtres input {
    flex: 1;
    min-width: 220px;
}

.vide {
    background: white;
    border-radius: 10px;
    text-align: center;
    padding: 45px 15px;
    color: #777;
}

.vide-icone {
    font-size: 45px;
    margin-bottom: 10px;
}

.vide h3 {
    color: #333;
    margin-bottom: 8px;
}

/* =========================
   CARTES DES ARTICLES
========================= */

.grille {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
}

.carte {
    background: white;
    border-radius: 14px;
    overflow: hidden;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.07);
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.carte-brouillon {
    opacity: 0.85;
}

.carte-image {
    position: relative;
    height: 170px;
}

.carte-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.carte-sans-image {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #3B5998, #2E7D32);
    color: white;
    font-size: 44px;
}

.badge-publication {
    position: absolute;
    top: 12px;
    left: 12px;
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
}

.badge-publication.publie {
    background: #d4edda;
    color: #155724;
}

.badge-publication.brouillon {
    background: #fff3cd;
    color: #856404;
}

.carte-corps {
    padding: 16px 18px 8px;
    flex: 1;
    min-width: 0;
}

.carte-date {
    color: #2E7D32;
    font-weight: 600;
}

.carte-corps h3 {
    color: #3B5998;
    font-size: 17px;
    margin: 8px 0;
    overflow-wrap: anywhere;
}

.carte-corps p {
    color: #555;
    font-size: 14px;
    line-height: 1.6;
    overflow-wrap: anywhere;
    display: -webkit-box;
    /* -webkit-line-clamp: 3; */
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.carte-actions {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 8px;
    padding: 12px 18px 18px;
}

.carte-actions button {
    padding: 9px 6px;
    font-weight: 600;
}

.btn-modifier {
    background: #e8eef8;
    color: #3B5998;
}

.btn-publication {
    background: #fff3cd;
    color: #856404;
}

.btn-supprimer {
    background: #fdecea;
    color: #c62828;
}

/* =========================
   FENÊTRE DU FORMULAIRE
   (préfixe adm- pour éviter les conflits CSS)
========================= */

.adm-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.65);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    box-sizing: border-box;
    z-index: 9999;
}

.adm-modal {
    background: white;
    width: 100%;
    max-width: 720px;
    max-height: 92vh;
    overflow-y: auto;
    padding: 25px;
    border-radius: 14px;
    box-shadow: 0 10px 40px #00000040;
    box-sizing: border-box;
}

.adm-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 18px;
}

.adm-header h2 {
    color: #3B5998;
    font-size: 20px;
}

.adm-croix {
    background: #f1f1f1;
    font-size: 22px;
    padding: 3px 12px;
}

.adm-formulaire {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.adm-formulaire label {
    font-weight: 600;
    color: #333;
    font-size: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
}

.compteur {
    color: #888;
    font-weight: 400;
    font-size: 12px;
}

.adm-formulaire input[type="text"],
.adm-formulaire input[type="date"],
.adm-formulaire textarea {
    width: 100%;
    padding: 11px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-family: inherit;
    font-size: 14px;
    box-sizing: border-box;
}

.adm-formulaire textarea {
    resize: vertical;
    line-height: 1.6;
}

.adm-formulaire input[type="file"] {
    font-size: 13px;
}

.adm-formulaire .case {
    justify-content: flex-start;
    font-weight: 500;
    cursor: pointer;
}

.aide {
    color: #888;
    font-size: 12px;
}

.apercu {
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid #eee;
    max-height: 200px;
}

.apercu img {
    display: block;
    width: 100%;
    max-height: 200px;
    object-fit: cover;
}

.lien-action {
    align-self: flex-start;
    background: transparent;
    color: #c62828;
    font-weight: 600;
    padding: 2px 0;
}

.lien-action:hover {
    text-decoration: underline;
}

.adm-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 20px;
}

.adm-footer button {
    padding: 11px 20px;
    font-weight: 600;
}

.btn-annuler {
    background: #eee;
    color: #333;
}

.btn-enregistrer {
    background: #2E7D32;
    color: white;
}

/* =========================
   RESPONSIVE
========================= */

@media (max-width: 768px) {
    .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .page-header {
        align-items: flex-start;
        flex-direction: column;
    }
}

@media (max-width: 500px) {
    .actu-container {
        padding: 12px;
    }

    .stats-grid {
        grid-template-columns: 1fr;
    }

    .adm-modal {
        padding: 16px;
    }

    .header-actions {
        width: 100%;
    }

    .header-actions button {
        flex: 1;
    }
}

</style>
