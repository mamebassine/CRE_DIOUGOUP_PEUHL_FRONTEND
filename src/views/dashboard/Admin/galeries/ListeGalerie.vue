<template>
<div class="page-galerie">
    <!-- EN-TÊTE -->
    <div class="page-header">
        <div>
            <h1>Gestion de la galerie</h1>
            <p>Gérez les photos, les vidéos et les activités du CRE Diougop Peuhl.</p>
        </div>
        <button type="button" class="btn-ajouter" @click="ouvrirAjout">
            <i class="fa-solid fa-plus"></i> Ajouter un contenu
        </button>
    </div>

    <!-- STATISTIQUES -->
    <div class="stats-grid">
        <div class="stat-card">
            <span>Total des contenus</span>
            <strong>{{ galeries.length }}</strong>
        </div>
        <div class="stat-card visible">
            <span>Visibles sur le site</span>
            <strong>{{ visibles }}</strong>
        </div>
        <div class="stat-card masquee">
            <span>Masqués</span>
            <strong>{{ masquees }}</strong>
        </div>
    </div>

    <p v-if="message" class="alerte succes">{{ message }}</p>
    <p v-if="erreur" class="alerte erreur">{{ erreur }}</p>

    <!-- LISTE -->
    <div class="content-card">
        <div class="section-header">
            <div>
                <h2>Contenus de la galerie</h2>
                <p class="sous-titre">Retrouvez et gérez les publications du centre.</p>
            </div>
            <button type="button" class="btn-actualiser" @click="chargerGalerie" :disabled="chargement">
                <i class="fa-solid fa-rotate"></i>
                {{ chargement ? 'Chargement...' : 'Actualiser' }}
            </button>
        </div>

        <div class="toolbar">
            <div class="recherche">
                <i class="fa-solid fa-magnifying-glass"></i>
                <input v-model="recherche" type="text" placeholder="Rechercher par titre ou description...">
            </div>

            <div class="filtres">
                <button type="button" :class="['filtre', { actif: filtre === 'tous' }]" @click="filtre = 'tous'">
                    Tous <span>{{ galeries.length }}</span>
                </button>
                <button type="button" :class="['filtre', { actif: filtre === 'visibles' }]" @click="filtre = 'visibles'">
                    Visibles <span>{{ visibles }}</span>
                </button>
                <button type="button" :class="['filtre', { actif: filtre === 'masquees' }]" @click="filtre = 'masquees'">
                    Masqués <span>{{ masquees }}</span>
                </button>
            </div>

            <div class="par-page">
                <label>Par page</label>
                <select v-model.number="parPage">
                    <option :value="6">6</option>
                    <option :value="9">9</option>
                    <option :value="12">12</option>
                </select>
            </div>
        </div>

        <div v-if="chargement" class="etat-vide">Chargement de la galerie...</div>
        <div v-else-if="galeries.length === 0" class="etat-vide">
            <div class="vide-icone">🖼️</div>
            <h3>Aucun contenu pour le moment</h3>
            <p>Ajoutez votre première photo, vidéo ou activité.</p>
        </div>
        <div v-else-if="galeriesFiltrees.length === 0" class="etat-vide">
            <div class="vide-icone">🔍</div>
            <h3>Aucun résultat</h3>
            <p>Aucun contenu ne correspond à votre recherche.</p>
        </div>

        <div v-else class="galerie-grid">
            <div v-for="galerie in galeriesAffichees" :key="galerie.id"
                :class="['galerie-item', { masquee: !galerie.is_active }]">
                <div class="galerie-image">
                    <img v-if="galerie.image" :src="urlFichier(galerie.image)" :alt="galerie.titre" @error="imageErreur">
                    <video v-else-if="galerie.video" :src="urlFichier(galerie.video)" controls preload="metadata"></video>
                    <div v-else-if="galerie.video_url" class="galerie-vide">
                        <i class="fa-brands fa-youtube"></i>
                    </div>
                    <div v-else class="galerie-vide">
                        <i :class="iconeType(galerie.type)"></i>
                    </div>

                    <span :class="['badge', galerie.is_active ? 'visible' : 'cache']">
                        <i :class="galerie.is_active ? 'fa-solid fa-eye' : 'fa-solid fa-eye-slash'"></i>
                        {{ galerie.is_active ? 'Visible' : 'Masqué' }}
                    </span>
                    <span class="badge-type">{{ libelleType(galerie.type) }}</span>
                    <span class="badge-ordre">N° {{ galerie.ordre }}</span>
                </div>

                <div class="galerie-infos">
                    <h3>{{ galerie.titre }}</h3>
                    <p>{{ galerie.description || 'Sans description' }}</p>
                    <a v-if="galerie.video_url" class="lien-video" :href="galerie.video_url" target="_blank" rel="noopener noreferrer">
                        <i class="fa-solid fa-arrow-up-right-from-square"></i> Ouvrir la vidéo
                    </a>
                    <div class="galerie-date">
                        <i class="fa-regular fa-calendar"></i>
                        <span>Ajouté le {{ formaterDate(galerie.created_at) }} à {{ formaterHeure(galerie.created_at) }}</span>
                    </div>
                </div>

                <div class="galerie-actions">
                    <button type="button" class="btn-modifier" @click="ouvrirModification(galerie)">
                        <i class="fa-solid fa-pen"></i> Modifier
                    </button>
                    <button type="button" class="btn-visibilite" @click="changerVisibilite(galerie)">
                        <i :class="galerie.is_active ? 'fa-solid fa-eye-slash' : 'fa-solid fa-eye'"></i>
                        {{ galerie.is_active ? 'Masquer' : 'Afficher' }}
                    </button>
                    <button type="button" class="btn-supprimer" @click="supprimer(galerie)">
                        <i class="fa-solid fa-trash-can"></i> Supprimer
                    </button>
                </div>
            </div>
        </div>

        <!-- PAGINATION -->
        <div v-if="!chargement && galeriesFiltrees.length > 0" class="pagination-barre">
            <p class="pagination-info">
                Affichage de <strong>{{ debutAffichage }}</strong> à <strong>{{ finAffichage }}</strong>
                sur <strong>{{ galeriesFiltrees.length }}</strong> contenus
            </p>
            <div class="pagination">
                <button type="button" class="page-btn" :disabled="pageCourante === 1" @click="allerPage(pageCourante - 1)">‹ Précédent</button>
                <button v-for="numero in pagesVisibles" :key="numero" type="button"
                    :class="['page-btn', 'numero', { active: numero === pageCourante }]" @click="allerPage(numero)">
                    {{ numero }}
                </button>
                <button type="button" class="page-btn" :disabled="pageCourante === totalPages" @click="allerPage(pageCourante + 1)">Suivant ›</button>
            </div>
        </div>
    </div>

    <!-- FORMULAIRE AJOUT / MODIFICATION -->
    <Teleport to="body">
        <div v-if="modalOuverte" class="dip-overlay" @click.self="fermerModal">
            <div class="dip-modal">
                <div class="dip-header">
                    <h2>{{ galerieEnCours ? 'Modifier le contenu' : 'Ajouter un contenu' }}</h2>
                    <button type="button" class="btn-fermer" @click="fermerModal">×</button>
                </div>

                <div class="dip-body">
                    <div class="champ">
                        <label>Type de contenu *</label>
                        <select v-model="form.type">
                            <option value="photo">Photo</option>
                            <option value="video">Vidéo</option>
                            <option value="activite">Activité du centre</option>
                        </select>
                    </div>

                    <div class="champ">
                        <label>Titre *</label>
                        <input v-model.trim="form.titre" type="text" maxlength="255" placeholder="Exemple : Atelier de formation">
                    </div>

                    <div class="champ">
                        <label>Description</label>
                        <textarea v-model.trim="form.description" rows="3" placeholder="Présentez brièvement ce contenu..."></textarea>
                    </div>

                    <div class="champ">
                        <label>Ordre d’affichage sur le site</label>
                        <input v-model.number="form.ordre" type="number" min="0">
                    </div>

                    <div v-if="form.type === 'photo' || form.type === 'activite'" class="champ">
                        <label>Photo {{ form.type === 'photo' ? '*' : '(facultatif)' }}</label>
                        <input type="file" accept="image/png,image/jpeg,image/webp" @change="choisirImage">
                        <small>JPG, PNG ou WEBP, 4 Mo maximum.</small>
                    </div>

                    <div v-if="form.type === 'video' || form.type === 'activite'" class="champ">
                        <label>Fichier vidéo {{ form.type === 'video' ? '(si vous ne mettez pas de lien)' : '(facultatif)' }}</label>
                        <input type="file" accept="video/mp4,video/quicktime,video/x-msvideo,video/webm" @change="choisirVideo">
                        <small>MP4, MOV, AVI ou WEBM, 50 Mo maximum.</small>
                    </div>

                    <div v-if="form.type === 'video' || form.type === 'activite'" class="champ">
                        <label>Lien vidéo externe (YouTube, etc.)</label>
                        <input v-model.trim="form.video_url" type="url" placeholder="https://www.youtube.com/...">
                    </div>

                    <div v-if="apercuImage" class="apercu">
                        <img :src="apercuImage" alt="Aperçu de la photo">
                    </div>
                    <div v-if="apercuVideo" class="apercu">
                        <video :src="apercuVideo" controls></video>
                    </div>
                    <p v-if="galerieEnCours && mediaActuel && !fichierImage && !fichierVideo" class="aide-media">
                        Le fichier actuel sera conservé si vous n'en choisissez pas un nouveau.
                    </p>

                    <label class="case">
                        <input v-model="form.is_active" type="checkbox">
                        Publier ce contenu sur le site
                    </label>

                    <p v-if="erreurModal" class="alerte erreur">{{ erreurModal }}</p>
                </div>

                <div class="dip-footer">
                    <button type="button" class="btn-annuler" @click="fermerModal">Annuler</button>
                    <button type="button" class="btn-enregistrer" @click="enregistrer" :disabled="enregistrement">
                        {{ enregistrement ? 'Enregistrement...' : 'Enregistrer' }}
                    </button>
                </div>
            </div>
        </div>
    </Teleport>
</div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue';
import api from '@/api/api';

const URL_STOCKAGE = 'http://127.0.0.1:8000/storage/';

const galeries = ref([]);
const chargement = ref(false);
const erreur = ref('');
const message = ref('');

// Recherche, filtres et pagination
const recherche = ref('');
const filtre = ref('tous');
const pageCourante = ref(1);
const parPage = ref(6);

// Formulaire et fichiers
const modalOuverte = ref(false);
const galerieEnCours = ref(null);
const enregistrement = ref(false);
const erreurModal = ref('');
const apercuImage = ref('');
const apercuVideo = ref('');
const fichierImage = ref(null);
const fichierVideo = ref(null);

const form = reactive({
    titre: '',
    description: '',
    type: 'photo',
    video_url: '',
    ordre: 0,
    is_active: true,
});

const visibles = computed(() => galeries.value.filter(item => item.is_active).length);
const masquees = computed(() => galeries.value.length - visibles.value);

const galeriesTriees = computed(() => [...galeries.value].sort((a, b) => {
    const dateA = new Date(a.created_at).getTime() || 0;
    const dateB = new Date(b.created_at).getTime() || 0;
    if (dateB !== dateA) return dateB - dateA;
    return b.id - a.id;
}));

const galeriesFiltrees = computed(() => {
    const mot = recherche.value.toLowerCase().trim();
    return galeriesTriees.value.filter(item => {
        if (filtre.value === 'visibles' && !item.is_active) return false;
        if (filtre.value === 'masquees' && item.is_active) return false;
        if (!mot) return true;
        return (item.titre || '').toLowerCase().includes(mot)
            || (item.description || '').toLowerCase().includes(mot)
            || libelleType(item.type).toLowerCase().includes(mot);
    });
});

const totalPages = computed(() => Math.max(1, Math.ceil(galeriesFiltrees.value.length / parPage.value)));
const galeriesAffichees = computed(() => {
    const debut = (pageCourante.value - 1) * parPage.value;
    return galeriesFiltrees.value.slice(debut, debut + parPage.value);
});
const debutAffichage = computed(() => galeriesFiltrees.value.length ? (pageCourante.value - 1) * parPage.value + 1 : 0);
const finAffichage = computed(() => Math.min(pageCourante.value * parPage.value, galeriesFiltrees.value.length));

const pagesVisibles = computed(() => {
    const total = totalPages.value;
    let debut = Math.max(1, pageCourante.value - 2);
    const fin = Math.min(total, debut + 4);
    debut = Math.max(1, fin - 4);
    const pages = [];
    for (let numero = debut; numero <= fin; numero++) pages.push(numero);
    return pages;
});

const allerPage = numero => {
    if (numero >= 1 && numero <= totalPages.value) pageCourante.value = numero;
};

watch([recherche, filtre, parPage], () => { pageCourante.value = 1; });
watch(totalPages, total => {
    if (pageCourante.value > total) pageCourante.value = total;
});

const libelleType = type => ({ photo: 'Photo', video: 'Vidéo', activite: 'Activité' }[type] || 'Contenu');
const iconeType = type => ({ photo: 'fa-solid fa-image', video: 'fa-solid fa-video', activite: 'fa-solid fa-calendar-check' }[type] || 'fa-solid fa-photo-film');

const formaterDate = date => {
    if (!date) return '—';
    const valeur = new Date(date);
    if (isNaN(valeur.getTime())) return '—';
    return valeur.toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' });
};

const formaterHeure = date => {
    if (!date) return '';
    const valeur = new Date(date);
    if (isNaN(valeur.getTime())) return '';
    return valeur.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
};

const urlFichier = fichier => {
    if (!fichier) return '';
    return /^https?:\/\//.test(fichier) ? fichier : URL_STOCKAGE + fichier.replace(/^\/+/, '');
};

const imageErreur = event => { event.target.style.display = 'none'; };

const chargerGalerie = async () => {
    chargement.value = true;
    erreur.value = '';
    try {
        const reponse = await api.get('/auth/gestion-galeries');
        galeries.value = reponse.data.data || [];
    } catch (error) {
        console.error('Erreur chargement galerie :', error);
        erreur.value = error.response?.data?.message || 'Impossible de charger la galerie.';
    } finally {
        chargement.value = false;
    }
};

const reinitialiserFichiers = () => {
    fichierImage.value = null;
    fichierVideo.value = null;
    apercuImage.value = '';
    apercuVideo.value = '';
};

const ouvrirAjout = () => {
    galerieEnCours.value = null;
    erreurModal.value = '';
    reinitialiserFichiers();
    form.titre = '';
    form.description = '';
    form.type = 'photo';
    form.video_url = '';
    form.ordre = galeries.value.length + 1;
    form.is_active = true;
    modalOuverte.value = true;
};

const ouvrirModification = galerie => {
    galerieEnCours.value = galerie;
    erreurModal.value = '';
    reinitialiserFichiers();
    form.titre = galerie.titre || '';
    form.description = galerie.description || '';
    form.type = galerie.type || 'photo';
    form.video_url = galerie.video_url || '';
    form.ordre = galerie.ordre ?? 0;
    form.is_active = !!galerie.is_active;
    apercuImage.value = galerie.image ? urlFichier(galerie.image) : '';
    apercuVideo.value = galerie.video ? urlFichier(galerie.video) : '';
    modalOuverte.value = true;
};

const fermerModal = () => {
    modalOuverte.value = false;
    galerieEnCours.value = null;
    erreurModal.value = '';
    reinitialiserFichiers();
};

const choisirImage = event => {
    const fichier = event.target.files?.[0];
    if (!fichier) return;
    const typesAutorises = ['image/jpeg', 'image/png', 'image/webp'];
    if (!typesAutorises.includes(fichier.type)) {
        erreurModal.value = 'Choisissez une image JPG, PNG ou WEBP.';
        event.target.value = '';
        return;
    }
    if (fichier.size > 4 * 1024 * 1024) {
        erreurModal.value = 'L’image ne doit pas dépasser 4 Mo.';
        event.target.value = '';
        return;
    }
    erreurModal.value = '';
    fichierImage.value = fichier;
    apercuImage.value = URL.createObjectURL(fichier);
};

const choisirVideo = event => {
    const fichier = event.target.files?.[0];
    if (!fichier) return;
    const typesAutorises = ['video/mp4', 'video/quicktime', 'video/x-msvideo', 'video/webm'];
    if (!typesAutorises.includes(fichier.type)) {
        erreurModal.value = 'Choisissez une vidéo MP4, MOV, AVI ou WEBM.';
        event.target.value = '';
        return;
    }
    if (fichier.size > 50 * 1024 * 1024) {
        erreurModal.value = 'La vidéo ne doit pas dépasser 50 Mo.';
        event.target.value = '';
        return;
    }
    erreurModal.value = '';
    fichierVideo.value = fichier;
    apercuVideo.value = URL.createObjectURL(fichier);
};

const lireErreur = (error, parDefaut) => {
    const erreursValidation = error.response?.data?.errors;
    if (erreursValidation) return Object.values(erreursValidation).flat().join(' ');
    return error.response?.data?.message || parDefaut;
};

const enregistrer = async () => {
    erreurModal.value = '';
    if (!form.titre.trim()) {
        erreurModal.value = 'Le titre est obligatoire.';
        return;
    }
    if (form.type === 'photo' && !fichierImage.value && !galerieEnCours.value?.image) {
        erreurModal.value = 'Veuillez choisir une photo.';
        return;
    }
    if (form.type === 'video' && !fichierVideo.value && !form.video_url && !galerieEnCours.value?.video && !galerieEnCours.value?.video_url) {
        erreurModal.value = 'Veuillez choisir un fichier vidéo ou saisir un lien vidéo.';
        return;
    }
    if (form.video_url && !/^https?:\/\//i.test(form.video_url)) {
        erreurModal.value = 'Le lien vidéo doit commencer par http:// ou https://.';
        return;
    }

    enregistrement.value = true;
    const estUneCreation = !galerieEnCours.value;
    try {
        const donnees = new FormData();
        donnees.append('titre', form.titre);
        donnees.append('description', form.description || '');
        donnees.append('type', form.type);
        donnees.append('video_url', form.video_url || '');
        donnees.append('ordre', String(Number(form.ordre) || 0));
        donnees.append('is_active', form.is_active ? '1' : '0');
        if (fichierImage.value) donnees.append('image', fichierImage.value);
        if (fichierVideo.value) donnees.append('video', fichierVideo.value);

        let reponse;
        if (galerieEnCours.value) {
            donnees.append('_method', 'PUT');
            reponse = await api.post(`/auth/galeries/${galerieEnCours.value.id}`, donnees);
        } else {
            reponse = await api.post('/auth/galeries', donnees);
        }

        message.value = reponse.data.message || 'Contenu enregistré avec succès.';
        fermerModal();
        await chargerGalerie();
        if (estUneCreation) pageCourante.value = 1;
    } catch (error) {
        console.error('Erreur enregistrement galerie :', error);
        erreurModal.value = lireErreur(error, 'Impossible d’enregistrer ce contenu.');
    } finally {
        enregistrement.value = false;
    }
};

const changerVisibilite = async galerie => {
    message.value = '';
    erreur.value = '';
    try {
        const donnees = new FormData();
        donnees.append('is_active', galerie.is_active ? '0' : '1');
        donnees.append('_method', 'PUT');
        await api.post(`/auth/galeries/${galerie.id}`, donnees);
        message.value = galerie.is_active ? 'Le contenu est maintenant masqué.' : 'Le contenu est maintenant visible.';
        await chargerGalerie();
    } catch (error) {
        console.error('Erreur visibilité :', error);
        erreur.value = lireErreur(error, 'Impossible de modifier la visibilité.');
    }
};

const supprimer = async galerie => {
    if (!confirm(`Supprimer le contenu « ${galerie.titre} » ?`)) return;
    message.value = '';
    erreur.value = '';
    try {
        await api.delete(`/auth/galeries/${galerie.id}`);
        message.value = 'Contenu supprimé de la galerie.';
        await chargerGalerie();
    } catch (error) {
        console.error('Erreur suppression :', error);
        erreur.value = lireErreur(error, 'Impossible de supprimer ce contenu.');
    }
};

onMounted(chargerGalerie);
</script>

<style scoped>

*,
*::before,
*::after {
    box-sizing: border-box;
}

.page-galerie {
    width: 100%;
    padding: 25px;
}

/* ================= EN-TÊTE ================= */

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-bottom: 25px;
}

.page-header h1 {
    margin: 0 0 8px;
    color: #3B5998;
    font-size: 25px;
}

.page-header p {
    margin: 0;
    color: #666;
    line-height: 1.5;
}

button {
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 13px;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.btn-ajouter {
    padding: 12px 20px;
    background: #2E7D32;
    color: #ffffff;
    font-weight: 600;
    transition: 0.25s;
}

.btn-ajouter:hover {
    background: #256529;
    transform: translateY(-2px);
    box-shadow: 0 5px 14px rgba(46, 125, 50, 0.25);
}

/* ================= STATISTIQUES ================= */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
    margin-bottom: 25px;
}

.stat-card {
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 20px;
    background: #ffffff;
    border-left: 4px solid #3B5998;
    border-radius: 12px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05);
}

.stat-card span {
    color: #666;
    font-size: 14px;
}

.stat-card strong {
    color: #3B5998;
    font-size: 27px;
}

.stat-card.visible {
    border-color: #2E7D32;
}

.stat-card.visible strong {
    color: #2E7D32;
}

.stat-card.masquee {
    border-color: #ed9c28;
}

.stat-card.masquee strong {
    color: #ed9c28;
}

/* ================= ALERTES ================= */

.alerte {
    margin: 0 0 18px;
    padding: 14px;
    border-radius: 8px;
}

.alerte.succes {
    background: #e8f5e9;
    color: #2E7D32;
}

.alerte.erreur {
    background: #ffebee;
    color: #c62828;
}

/* ================= CARTE PRINCIPALE ================= */

.content-card {
    padding: 25px;
    background: #ffffff;
    border: 1px solid #e8edf3;
    border-radius: 14px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
}

.section-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 20px;
}

.section-header h2 {
    margin: 0;
    color: #173b63;
    font-size: 19px;
}

.sous-titre {
    margin: 4px 0 0;
    color: #94a3b8;
    font-size: 13px;
}

.btn-actualiser {
    padding: 9px 14px;
    background: #f0f3f8;
    color: #3B5998;
    font-weight: 600;
}

/* ================= BARRE D'OUTILS ================= */

.toolbar {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 14px;
    margin-bottom: 24px;
    padding: 14px;
    background: #f8fafc;
    border: 1px solid #edf1f7;
    border-radius: 12px;
}

.recherche {
    position: relative;
    flex: 1 1 260px;
    min-width: 0;
}

.recherche i {
    position: absolute;
    top: 50%;
    left: 13px;
    transform: translateY(-50%);
    color: #94a3b8;
    font-size: 13px;
}

.recherche input {
    width: 100%;
    padding: 10px 13px 10px 36px;
    background: #ffffff;
    color: #1e293b;
    border: 1px solid #d6dde8;
    border-radius: 9px;
    font-family: inherit;
    font-size: 13.5px;
    outline: none;
}

.recherche input:focus {
    border-color: #3B5998;
    box-shadow: 0 0 0 3px rgba(59, 89, 152, 0.14);
}

.filtres {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
}

.filtre {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 8px 13px;
    background: #ffffff;
    color: #475569;
    border: 1px solid #d6dde8;
    font-weight: 600;
    transition: 0.2s;
}

.filtre span {
    padding: 1px 8px;
    background: #eef2f8;
    color: #3B5998;
    border-radius: 20px;
    font-size: 11.5px;
}

.filtre:hover {
    border-color: #3B5998;
}

.filtre.actif {
    background: #3B5998;
    color: #ffffff;
    border-color: #3B5998;
}

.filtre.actif span {
    background: rgba(255, 255, 255, 0.22);
    color: #ffffff;
}

.par-page {
    display: flex;
    align-items: center;
    gap: 8px;
}

.par-page label {
    color: #64748b;
    font-size: 13px;
    font-weight: 600;
}

.par-page select {
    padding: 8px 10px;
    background: #ffffff;
    color: #1e293b;
    border: 1px solid #d6dde8;
    border-radius: 8px;
    font-size: 13px;
    outline: none;
}

/* ================= ÉTATS ================= */

.etat-vide {
    padding: 45px 15px;
    text-align: center;
    color: #777;
}

.vide-icone {
    margin-bottom: 12px;
    font-size: 45px;
}

.etat-vide h3 {
    margin: 0 0 8px;
    color: #333;
}

.etat-vide p {
    margin: 0;
}

/* ================= GRILLE DES IMAGES ================= */

.galerie-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 24px;
}

.galerie-item {
    display: flex;
    flex-direction: column;
    overflow: hidden;
    background: #ffffff;
    border: 1px solid #e8edf3;
    border-radius: 16px;
    box-shadow: 0 4px 14px rgba(15, 23, 42, 0.06);
    transition: 0.25s;
}

.galerie-item:hover {
    transform: translateY(-5px);
    box-shadow: 0 14px 30px rgba(15, 23, 42, 0.13);
}

.galerie-item.masquee .galerie-image img {
    filter: grayscale(0.6);
    opacity: 0.75;
}

.galerie-image {
    position: relative;
    height: 185px;
    background: #edf3fc;
}

.galerie-image img {
    width: 100%;
    height: 100%;
    display: block;
    object-fit: cover;
}

.galerie-vide {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #3B5998;
    font-size: 45px;
    opacity: 0.55;
}

.badge {
    position: absolute;
    top: 12px;
    left: 12px;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.12);
}

.badge.visible {
    background: #d4edda;
    color: #155724;
}

.badge.cache {
    background: #fff3cd;
    color: #856404;
}

.badge-ordre {
    position: absolute;
    top: 12px;
    right: 12px;
    padding: 6px 11px;
    background: rgba(15, 23, 42, 0.7);
    color: #ffffff;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    backdrop-filter: blur(3px);
}

.galerie-infos {
    flex: 1;
    padding: 18px 20px 12px;
}

.galerie-infos h3 {
    margin: 0 0 6px;
    color: #0b1f3a;
    font-size: 16.5px;
    font-weight: 800;
    line-height: 1.3;
}

.galerie-infos p {
    margin: 0 0 14px;
    color: #64748b;
    font-size: 13px;
    line-height: 1.55;
}

.galerie-date {
    display: flex;
    align-items: center;
    gap: 8px;
    padding-top: 12px;
    border-top: 1px dashed #e2e8f0;
    color: #8a94a6;
    font-size: 12px;
}

.galerie-date i {
    color: #3B5998;
}

.galerie-actions {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 7px;
    padding: 12px 20px 18px;
}

.galerie-actions button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 9px 4px;
    font-size: 12px;
    font-weight: 600;
    transition: 0.2s;
}

.btn-modifier {
    background: #e8eef8;
    color: #3B5998;
}

.btn-visibilite {
    background: #fff3cd;
    color: #856404;
}

.btn-supprimer {
    background: #fdecec;
    color: #d32f2f;
}

.galerie-actions button:hover {
    transform: translateY(-1px);
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1);
}

/* ================= PAGINATION ================= */

.pagination-barre {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 14px;
    margin-top: 28px;
    padding-top: 20px;
    border-top: 1px solid #edf1f7;
}

.pagination-info {
    margin: 0;
    color: #64748b;
    font-size: 13px;
}

.pagination-info strong {
    color: #173b63;
}

.pagination {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
}

.page-btn {
    min-width: 38px;
    padding: 9px 13px;
    background: #ffffff;
    color: #475569;
    border: 1px solid #d6dde8;
    font-weight: 600;
    transition: 0.2s;
}

.page-btn:hover:not(:disabled) {
    border-color: #3B5998;
    color: #3B5998;
}

.page-btn.active {
    background: #3B5998;
    color: #ffffff;
    border-color: #3B5998;
    box-shadow: 0 4px 10px rgba(59, 89, 152, 0.3);
}

/* ================= FENÊTRE ================= */

.dip-overlay {
    position: fixed !important;
    inset: 0 !important;
    z-index: 2147483647 !important;
    display: flex !important;
    align-items: center;
    justify-content: center;
    padding: 20px;
    overflow-y: auto;
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(3px);
}

.dip-modal {
    display: flex;
    flex-direction: column;
    width: 100%;
    max-width: 560px;
    max-height: calc(100dvh - 40px);
    overflow: hidden;
    background: #ffffff;
    border-radius: 16px;
    box-shadow: 0 25px 60px rgba(15, 23, 42, 0.35);
}

.dip-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 18px 24px;
    background: linear-gradient(135deg, #3B5998, #2d4579);
    color: #ffffff;
}

.dip-header h2 {
    margin: 0;
    color: #ffffff;
    font-size: 18px;
}

.btn-fermer {
    width: 34px;
    height: 34px;
    padding: 0;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.16);
    color: #ffffff;
    font-size: 22px;
    line-height: 1;
}

.dip-body {
    display: flex;
    flex-direction: column;
    gap: 14px;
    padding: 22px 24px;
    overflow-y: auto;
}

.champ {
    display: flex;
    flex-direction: column;
    gap: 7px;
}

.champ label {
    color: #334155;
    font-size: 13px;
    font-weight: 600;
}

.champ input {
    width: 100%;
    padding: 11px 13px;
    background: #ffffff;
    color: #1e293b;
    border: 1px solid #d6dde8;
    border-radius: 9px;
    font-family: inherit;
    font-size: 14px;
    outline: none;
}

.champ input:focus {
    border-color: #3B5998;
    box-shadow: 0 0 0 3px rgba(59, 89, 152, 0.14);
}

.champ small {
    color: #94a3b8;
    font-size: 12px;
}

.apercu img {
    width: 100%;
    max-height: 200px;
    display: block;
    object-fit: cover;
    border-radius: 12px;
    border: 1px solid #e8edf3;
}

.case {
    display: flex;
    align-items: center;
    gap: 9px;
    color: #334155;
    font-size: 14px;
    cursor: pointer;
}

.dip-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    padding: 15px 24px;
    background: #f8fafc;
    border-top: 1px solid #e8edf4;
}

.dip-footer button {
    padding: 10px 24px;
    font-weight: 600;
}

.btn-annuler {
    background: #ffffff;
    color: #475569;
    border: 1px solid #d6dde8;
}

.btn-enregistrer {
    background: #2E7D32;
    color: #ffffff;
}

.btn-enregistrer:hover:not(:disabled) {
    background: #256529;
}

/* ================= RESPONSIVE ================= */

@media (max-width: 700px) {
    .stats-grid {
        grid-template-columns: 1fr;
    }

    .page-galerie {
        padding: 14px;
    }

    .btn-ajouter {
        width: 100%;
    }

    .pagination-barre {
        justify-content: center;
        text-align: center;
    }

    .galerie-grid {
        grid-template-columns: 1fr;
    }
}



/* ================= NOUVEAUX CONTENUS : PHOTOS / VIDÉOS / ACTIVITÉS ================= */
.badge-type {
    position: absolute;
    left: 12px;
    bottom: 12px;
    padding: 6px 11px;
    border-radius: 20px;
    background: rgba(23, 59, 99, 0.88);
    color: #ffffff;
    font-size: 11px;
    font-weight: 700;
}

.galerie-image video {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    background: #0f172a;
}

.lien-video {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    margin: -4px 0 12px;
    color: #3B5998;
    font-size: 12px;
    font-weight: 700;
    text-decoration: none;
}

.lien-video:hover { text-decoration: underline; }

.champ select,
.champ textarea {
    width: 100%;
    padding: 11px 13px;
    background: #ffffff;
    color: #1e293b;
    border: 1px solid #d6dde8;
    border-radius: 9px;
    font-family: inherit;
    font-size: 14px;
    outline: none;
}

.champ select:focus,
.champ textarea:focus {
    border-color: #3B5998;
    box-shadow: 0 0 0 3px rgba(59, 89, 152, 0.14);
}

.champ textarea { resize: vertical; min-height: 82px; }
.apercu video {
    display: block;
    width: 100%;
    max-height: 220px;
    border-radius: 12px;
    background: #0f172a;
}
.aide-media { margin: 0; color: #64748b; font-size: 12px; }

</style>
