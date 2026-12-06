
<template>
    <div class="dashboard-page">

        <!-- EN-TÊTE DE BIENVENUE -->
        <section class="welcome-card">
            <div class="welcome-content">
                <div class="welcome-top">
                    <span class="welcome-label">
                        <i class="fas fa-shield-alt"></i>
                        ESPACE ADMINISTRATEUR
                    </span>

                    <span class="system-status">
                        <span class="status-dot"></span>
                        Tableau de bord actif
                    </span>
                </div>

                <h1>
                    Bonjour {{ auth.user?.prenom || auth.user?.nom || "Administrateur" }}
                    <span class="wave">👋</span>
                </h1>

                <p>
                    Bienvenue dans votre espace de gestion du
                    <strong>Centre de Recherche et d'Essais de Diougoup Peuhl.</strong>
                </p>

                <div class="welcome-bottom">
                    <span>
                        <i class="far fa-calendar-alt"></i>
                        {{ currentDate }}
                    </span>

                    <span>
                        <i class="far fa-clock"></i>
                        {{ currentTime }}
                    </span>
                </div>
            </div>

            <div class="welcome-illustration">
                <div class="illustration-circle">
                    <i class="fas fa-chart-line"></i>
                </div>
                <div class="illustration-small one">
                    <i class="fas fa-users"></i>
                </div>
                <div class="illustration-small two">
                    <i class="fas fa-graduation-cap"></i>
                </div>
            </div>
        </section>

        <!-- TITRE DES STATISTIQUES -->
        <div class="section-heading">
            <div>
                <span class="section-eyebrow">VUE D'ENSEMBLE</span>
                <h2>Indicateurs du CRE</h2>
                <p>Suivez les principales activités de votre établissement.</p>
            </div>

            <button
                class="refresh-button"
                @click="chargerDashboard"
                :disabled="chargement"
            >
                <i class="fas fa-sync-alt" :class="{ 'fa-spin': chargement }"></i>
                Actualiser
            </button>
        </div>

        <!-- CHARGEMENT -->
        <div v-if="chargement && !dejaCharge" class="loading-card">
            <i class="fas fa-spinner fa-spin"></i>
            <span>Chargement des données du tableau de bord...</span>
        </div>

        <!-- CARTES STATISTIQUES -->
        <section class="stats-grid">

            <div class="stat-card blue-card">
                <div class="stat-top">
                    <div class="stat-icon blue">
                        <i class="fas fa-user-graduate"></i>
                    </div>
                    <span class="stat-caption">APPRENANTS</span>
                </div>

                <h3>{{ afficherNombre(statistiques.apprenants) }}</h3>
                <p>Total des apprenants enregistrés</p>

                <div class="stat-footer">
                    <i class="fas fa-users"></i>
                    <span>Effectif des apprenants</span>
                </div>
            </div>

            <div class="stat-card green-card">
                <div class="stat-top">
                    <div class="stat-icon green">
                        <i class="fas fa-award"></i>
                    </div>
                    <span class="stat-caption">DOCUMENTS</span>
                </div>

                <h3>{{ afficherNombre(statistiques.diplomes) }}</h3>
                <p>Diplômes et attestations</p>

                <div class="stat-footer">
                    <i class="fas fa-certificate"></i>
                    <span>Documents enregistrés</span>
                </div>
            </div>

            <div class="stat-card orange-card">
                <div class="stat-top">
                    <div class="stat-icon orange">
                        <i class="fas fa-lightbulb"></i>
                    </div>
                    <span class="stat-caption">BOÎTE À IDÉES</span>
                </div>

                <h3>{{ afficherNombre(statistiques.idees) }}</h3>
                <p>Messages et contributions</p>

                <div class="stat-footer">
                    <i class="fas fa-comments"></i>
                    <span>Contributions reçues</span>
                </div>
            </div>

            <div class="stat-card purple-card">
                <div class="stat-top">
                    <div class="stat-icon purple">
                        <i class="fas fa-users-cog"></i>
                    </div>
                    <span class="stat-caption">UTILISATEURS</span>
                </div>

                <h3>{{ afficherNombre(statistiques.utilisateurs) }}</h3>
                <p>Comptes utilisateurs</p>

                <div class="stat-footer">
                    <i class="fas fa-user-check"></i>
                    <span>Comptes enregistrés</span>
                </div>
            </div>

        </section>

        <!-- CONTENU PRINCIPAL -->
        <section class="main-grid">

            <!-- ACTIVITÉS RÉCENTES -->
            <div class="panel activity-panel">

                <div class="panel-header">
                    <div>
                        <span class="panel-eyebrow">SUIVI DES ACTIVITÉS</span>
                        <h3>Activités récentes</h3>
                        <p>Les derniers éléments enregistrés dans le système.</p>
                    </div>

                    <div class="panel-icon">
                        <i class="fas fa-history"></i>
                    </div>
                </div>

                <div v-if="activites.length" class="activity-list">

                    <div
                        v-for="activite in activites"
                        :key="activite.id"
                        class="activity-item"
                    >
                        <div class="activity-icon" :class="activite.couleur">
                            <i :class="activite.icone"></i>
                        </div>

                        <div class="activity-content">
                            <strong>{{ activite.titre }}</strong>
                            <p>{{ activite.description }}</p>
                            <span class="activity-date">
                                <i class="far fa-clock"></i>
                                {{ formaterDate(activite.date) }}
                            </span>
                        </div>

                        <span class="activity-type">
                            {{ activite.type }}
                        </span>
                    </div>

                </div>

                <div v-else class="empty-activities">
                    <div class="empty-icon">
                        <i class="fas fa-inbox"></i>
                    </div>
                    <strong>Aucune activité récente</strong>
                    <p>Les nouvelles activités apparaîtront ici automatiquement.</p>
                </div>

            </div>

            <!-- INFORMATIONS -->
            <div class="panel info-panel">

                <div class="panel-header">
                    <div>
                        <span class="panel-eyebrow">VOTRE ESPACE</span>
                        <h3>Informations</h3>
                        <p>État de votre session et du système.</p>
                    </div>

                    <div class="panel-icon">
                        <i class="fas fa-circle-info"></i>
                    </div>
                </div>

                <div class="profile-box">
                    <div class="profile-avatar">
                        <img
                            v-if="auth.user?.photo"
                            :src="auth.user.photo"
                            alt="Photo de profil"
                        >
                        <i v-else class="fas fa-user"></i>
                    </div>

                    <div>
                        <strong>
                            {{ auth.user?.prenom || "" }}
                            {{ auth.user?.nom || "Administrateur" }}
                        </strong>
                        <span>Administrateur du CRE</span>
                    </div>
                </div>

                <div class="info-list">

                    <div class="info-row">
                        <div class="info-label">
                            <i class="far fa-calendar"></i>
                            Date
                        </div>
                        <strong>{{ currentDate }}</strong>
                    </div>

                    <div class="info-row">
                        <div class="info-label">
                            <i class="far fa-envelope"></i>
                            Adresse e-mail
                        </div>
                        <strong class="email-value">
                            {{ auth.user?.email || "Non renseignée" }}
                        </strong>
                    </div>

                    <div class="info-row">
                        <div class="info-label">
                            <i class="fas fa-user-tag"></i>
                            Rôle
                        </div>
                        <strong>Administrateur</strong>
                    </div>

                </div>

                <div class="system-box">
                    <div class="system-icon">
                        <i class="fas fa-check"></i>
                    </div>

                    <div>
                        <strong>
                            {{ erreursChargement.length ? "Synchronisation partielle" : "Système opérationnel" }}
                        </strong>
                        <p>
                            {{ erreursChargement.length
                                ? "Certaines données n'ont pas pu être chargées."
                                : "Les données du tableau de bord sont synchronisées."
                            }}
                        </p>
                    </div>
                </div>

            </div>

        </section>

        <!-- AVERTISSEMENT -->
        <div v-if="erreursChargement.length" class="warning-message">
            <i class="fas fa-exclamation-triangle"></i>
            Certaines statistiques n'ont pas pu être chargées.
            Vérifiez les routes API et votre connexion au serveur.
        </div>

        <!-- PIED DE PAGE -->
        <footer class="dashboard-footer">
            <span>
                <i class="fas fa-landmark"></i>
                CRE Diougoup Peuhl
            </span>

            <span>
                Dernière actualisation : {{ derniereActualisation || "En attente" }}
            </span>
        </footer>

    </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import { useAuthStore } from "../../stores/auth";
import api from "@/api/api";

const auth = useAuthStore();

const chargement = ref(false);
const dejaCharge = ref(false);
const erreursChargement = ref([]);
const derniereActualisation = ref("");

const maintenant = ref(new Date());
let intervalle = null;

const statistiques = ref({
    apprenants: null,
    diplomes: null,
    idees: null,
    utilisateurs: null,
});

const activites = ref([]);

const currentDate = computed(() =>
    maintenant.value.toLocaleDateString("fr-FR", {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric",
    })
);

const currentTime = computed(() =>
    maintenant.value.toLocaleTimeString("fr-FR", {
        hour: "2-digit",
        minute: "2-digit",
    })
);

/* EXTRAIRE LES DONNÉES D'UNE RÉPONSE LARAVEL */

function extraireListe(response) {
    const donnees = response.data;

    if (Array.isArray(donnees)) {
        return donnees;
    }

    if (Array.isArray(donnees?.data)) {
        return donnees.data;
    }

    if (Array.isArray(donnees?.data?.data)) {
        return donnees.data.data;
    }

    return [];
}

/* EXTRAIRE LE TOTAL, Y COMPRIS EN CAS DE PAGINATION */

function extraireTotal(response, liste) {
    const donnees = response.data;

    if (typeof donnees?.total === "number") {
        return donnees.total;
    }

    if (typeof donnees?.data?.total === "number") {
        return donnees.data.total;
    }

    if (typeof donnees?.meta?.total === "number") {
        return donnees.meta.total;
    }

    return liste.length;
}

/* FORMATTER LES NOMBRES */

function afficherNombre(valeur) {
    if (valeur === null || valeur === undefined) {
        return "—";
    }

    return Number(valeur).toLocaleString("fr-FR");
}

/* FORMATTER LES DATES */

function formaterDate(date) {
    if (!date) return "Date non disponible";

    const valeur = new Date(date);

    if (Number.isNaN(valeur.getTime())) {
        return "Date non disponible";
    }

    return valeur.toLocaleString("fr-FR", {
        day: "2-digit",
        month: "short",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
    });
}

/* CONSTRUIRE LES ACTIVITÉS RÉCENTES */

function creerActivites(apprenants, diplomes, idees, utilisateurs) {
    const liste = [];

    const sources = [
        {
            donnees: apprenants,
            type: "Apprenant",
            titre: "Nouvel apprenant enregistré",
            icone: "fas fa-user-graduate",
            couleur: "blue",
            description: item =>
                `${item.prenom || ""} ${item.nom || ""}`.trim() ||
                "Un nouvel apprenant a été enregistré.",
        },
        {
            donnees: diplomes,
            type: "Document",
            titre: "Document enregistré",
            icone: "fas fa-award",
            couleur: "green",
            description: item =>
                item.numero_document ||
                item.type_document ||
                "Un diplôme ou une attestation a été enregistré.",
        },
        {
            donnees: idees,
            type: "Boîte à idées",
            titre: "Nouvelle contribution reçue",
            icone: "fas fa-lightbulb",
            couleur: "orange",
            description: item =>
                item.objet ||
                item.type ||
                "Une nouvelle contribution a été enregistrée.",
        },
        {
            donnees: utilisateurs,
            type: "Utilisateur",
            titre: "Nouveau compte utilisateur",
            icone: "fas fa-user-plus",
            couleur: "purple",
            description: item =>
                `${item.prenom || ""} ${item.nom || ""}`.trim() ||
                item.email ||
                "Un compte utilisateur a été créé.",
        },
    ];

    sources.forEach(source => {
        source.donnees.forEach(item => {
            if (!item.created_at) return;

            liste.push({
                id: `${source.type}-${item.id}`,
                type: source.type,
                titre: source.titre,
                description: source.description(item),
                date: item.created_at,
                icone: source.icone,
                couleur: source.couleur,
            });
        });
    });

    return liste
        .sort((a, b) => new Date(b.date) - new Date(a.date))
        .slice(0, 8);
}

/* CHARGER AUTOMATIQUEMENT LE TABLEAU DE BORD */

async function chargerDashboard() {
    if (chargement.value) return;

    chargement.value = true;
    erreursChargement.value = [];

    const requetes = [
        { nom: "apprenants", url: "/auth/apprenants" },
        { nom: "diplomes", url: "/auth/diplomes" },
        { nom: "idees", url: "/auth/boite-idees" },
        { nom: "utilisateurs", url: "/auth/users" },
    ];

    try {
        const resultats = await Promise.allSettled(
            requetes.map(requete => api.get(requete.url))
        );

        const donneesChargees = {
            apprenants: [],
            diplomes: [],
            idees: [],
            utilisateurs: [],
        };

        resultats.forEach((resultat, index) => {
            const nom = requetes[index].nom;

            if (resultat.status === "fulfilled") {
                donneesChargees[nom] = extraireListe(resultat.value);

                statistiques.value[nom] = extraireTotal(
                    resultat.value,
                    donneesChargees[nom]
                );
            } else {
                erreursChargement.value.push(nom);
                console.error(
                    `Erreur de chargement ${nom} :`,
                    resultat.reason
                );
            }
        });

        activites.value = creerActivites(
            donneesChargees.apprenants,
            donneesChargees.diplomes,
            donneesChargees.idees,
            donneesChargees.utilisateurs
        );

        derniereActualisation.value = new Date().toLocaleTimeString(
            "fr-FR",
            {
                hour: "2-digit",
                minute: "2-digit",
            }
        );

        dejaCharge.value = true;

    } catch (error) {
        console.error("Erreur du tableau de bord :", error);
    } finally {
        chargement.value = false;
    }
}

/* ACTUALISATION AUTOMATIQUE */

onMounted(() => {
    chargerDashboard();

    intervalle = setInterval(() => {
        maintenant.value = new Date();
        chargerDashboard();
    }, 60000);
});

onUnmounted(() => {
    if (intervalle) {
        clearInterval(intervalle);
    }
});
</script>

<style scoped>
* {
    box-sizing: border-box;
}

.dashboard-page {
    width: 100%;
    min-height: 100vh;
    padding: 28px;
    background: #f5f7fb;
    color: #253247;
    font-family: Arial, Helvetica, sans-serif;
}

/* ==================== BIENVENUE ==================== */

.welcome-card {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
    min-height: 235px;
    padding: 35px 42px;
    margin-bottom: 35px;
    overflow: hidden;
    border-radius: 20px;
    color: white;
    background: linear-gradient(115deg, #263f75 0%, #3b5998 58%, #2e7d65 100%);
    box-shadow: 0 12px 30px rgba(43, 73, 128, 0.16);
}

.welcome-card::before,
.welcome-card::after {
    position: absolute;
    content: "";
    border: 1px solid rgba(255,255,255,.10);
    border-radius: 50%;
    pointer-events: none;
}

.welcome-card::before {
    width: 360px;
    height: 360px;
    right: 80px;
    top: -210px;
}

.welcome-card::after {
    width: 280px;
    height: 280px;
    right: -90px;
    bottom: -170px;
}

.welcome-content {
    position: relative;
    z-index: 2;
    max-width: 700px;
}

.welcome-top {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 18px;
    margin-bottom: 23px;
}

.welcome-label {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    border: 1px solid rgba(255,255,255,.25);
    border-radius: 30px;
    background: rgba(255,255,255,.10);
    color: #fff;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.1px;
}

.system-status {
    display: flex;
    align-items: center;
    gap: 8px;
    color: rgba(255,255,255,.85);
    font-size: 11px;
}

.status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #72e2a1;
    box-shadow: 0 0 0 4px rgba(114,226,161,.15);
}

.welcome-card h1 {
    margin: 0 0 13px;
    color: white;
    font-size: clamp(25px, 3vw, 34px);
    font-weight: 750;
    letter-spacing: -.8px;
}

.wave {
    display: inline-block;
    animation: wave 2s ease-in-out infinite;
    transform-origin: 70% 70%;
}

@keyframes wave {
    0%, 100% { transform: rotate(0deg); }
    20% { transform: rotate(15deg); }
    40% { transform: rotate(-8deg); }
    60% { transform: rotate(12deg); }
    80% { transform: rotate(-4deg); }
}

.welcome-card p {
    max-width: 600px;
    margin: 0;
    color: rgba(255,255,255,.82);
    font-size: 14px;
    line-height: 1.8;
}

.welcome-card p strong {
    color: white;
}

.welcome-bottom {
    display: flex;
    flex-wrap: wrap;
    gap: 23px;
    margin-top: 25px;
    color: rgba(255,255,255,.85);
    font-size: 12px;
}

.welcome-bottom span {
    display: flex;
    align-items: center;
    gap: 8px;
}

.welcome-bottom i {
    color: #a9c6ff;
}

.welcome-illustration {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 220px;
    height: 170px;
    margin-right: 30px;
}

.illustration-circle {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 125px;
    height: 125px;
    border: 1px solid rgba(255,255,255,.25);
    border-radius: 35px;
    background: rgba(255,255,255,.13);
    color: white;
    font-size: 53px;
    transform: rotate(-8deg);
    backdrop-filter: blur(8px);
}

.illustration-small {
    position: absolute;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 48px;
    height: 48px;
    border: 1px solid rgba(255,255,255,.25);
    border-radius: 14px;
    background: rgba(255,255,255,.18);
    color: white;
    font-size: 18px;
}

.illustration-small.one {
    top: 5px;
    right: 10px;
}

.illustration-small.two {
    bottom: 0;
    left: 5px;
}

/* ==================== TITRES DE SECTION ==================== */

.section-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    margin-bottom: 21px;
}

.section-eyebrow,
.panel-eyebrow {
    display: block;
    margin-bottom: 7px;
    color: #8a99ad;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.2px;
}

.section-heading h2 {
    margin: 0 0 7px;
    color: #253247;
    font-size: 21px;
    font-weight: 750;
}

.section-heading p {
    margin: 0;
    color: #8793a3;
    font-size: 12px;
}

.refresh-button {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    padding: 11px 17px;
    border: 1px solid #e3e9f1;
    border-radius: 9px;
    background: white;
    color: #3b5998;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: .2s ease;
}

.refresh-button:hover {
    border-color: #3b5998;
    background: #f1f5ff;
}

.refresh-button:disabled {
    opacity: .6;
    cursor: not-allowed;
}

/* ==================== STATISTIQUES ==================== */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 18px;
    margin-bottom: 25px;
}

.stat-card {
    position: relative;
    min-width: 0;
    padding: 21px;
    overflow: hidden;
    border: 1px solid #edf0f5;
    border-radius: 15px;
    background: white;
    box-shadow: 0 4px 15px rgba(32, 52, 84, .035);
    transition: transform .25s ease, box-shadow .25s ease;
}

.stat-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 25px rgba(32, 52, 84, .09);
}

.stat-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
}

.stat-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 46px;
    height: 46px;
    border-radius: 13px;
    font-size: 19px;
}

.stat-caption {
    color: #a1abba;
    font-size: 9px;
    font-weight: 800;
    letter-spacing: 1px;
}

.stat-card h3 {
    margin: 19px 0 5px;
    color: #253247;
    font-size: 31px;
    font-weight: 750;
    letter-spacing: -.8px;
}

.stat-card > p {
    margin: 0;
    color: #8995a5;
    font-size: 11px;
}

.stat-footer {
    display: flex;
    align-items: center;
    gap: 7px;
    margin-top: 19px;
    padding-top: 13px;
    border-top: 1px solid #f0f2f6;
    color: #8995a5;
    font-size: 10px;
}

.stat-footer i {
    font-size: 11px;
}

.stat-icon.blue {
    background: #edf2ff;
    color: #3b5998;
}

.stat-icon.green {
    background: #eaf7ef;
    color: #2e7d32;
}

.stat-icon.orange {
    background: #fff4e7;
    color: #e69a2c;
}

.stat-icon.purple {
    background: #f2edff;
    color: #7953c7;
}

/* ==================== PANNEAUX ==================== */

.main-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.7fr) minmax(300px, 1fr);
    gap: 20px;
}

.panel {
    min-width: 0;
    padding: 25px;
    border: 1px solid #edf0f5;
    border-radius: 15px;
    background: white;
    box-shadow: 0 4px 15px rgba(32, 52, 84, .035);
}

.panel-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 15px;
    padding-bottom: 20px;
    border-bottom: 1px solid #f0f2f6;
}

.panel-header h3 {
    margin: 0 0 7px;
    color: #253247;
    font-size: 16px;
    font-weight: 750;
}

.panel-header p {
    margin: 0;
    color: #929eae;
    font-size: 11px;
}

.panel-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 39px;
    height: 39px;
    border-radius: 11px;
    background: #f0f4fc;
    color: #3b5998;
    font-size: 16px;
}

/* ==================== ACTIVITÉS ==================== */

.activity-list {
    padding-top: 8px;
}

.activity-item {
    position: relative;
    display: flex;
    align-items: flex-start;
    gap: 13px;
    padding: 17px 0;
    border-bottom: 1px solid #f1f3f6;
}

.activity-item:last-child {
    border-bottom: none;
}

.activity-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 38px;
    height: 38px;
    border-radius: 11px;
    font-size: 14px;
}

.activity-icon.blue {
    background: #edf2ff;
    color: #3b5998;
}

.activity-icon.green {
    background: #eaf7ef;
    color: #2e7d32;
}

.activity-icon.orange {
    background: #fff4e7;
    color: #e69a2c;
}

.activity-icon.purple {
    background: #f2edff;
    color: #7953c7;
}

.activity-content {
    flex: 1;
    min-width: 0;
}

.activity-content strong {
    display: block;
    margin-bottom: 5px;
    color: #344257;
    font-size: 12px;
}

.activity-content p {
    margin: 0 0 7px;
    color: #8793a3;
    font-size: 11px;
    overflow-wrap: anywhere;
}

.activity-date {
    color: #a2adba;
    font-size: 10px;
}

.activity-date i {
    margin-right: 4px;
}

.activity-type {
    padding: 5px 8px;
    border-radius: 6px;
    background: #f4f6f9;
    color: #718096;
    font-size: 9px;
    white-space: nowrap;
}

.empty-activities {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 230px;
    text-align: center;
}

.empty-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 58px;
    height: 58px;
    margin-bottom: 13px;
    border-radius: 18px;
    background: #f0f4fc;
    color: #3b5998;
    font-size: 23px;
}

.empty-activities strong {
    color: #344257;
    font-size: 13px;
}

.empty-activities p {
    max-width: 260px;
    color: #929eae;
    font-size: 11px;
    line-height: 1.7;
}

/* ==================== INFORMATIONS ==================== */

.profile-box {
    display: flex;
    align-items: center;
    gap: 13px;
    margin: 22px 0;
    padding: 15px;
    border-radius: 12px;
    background: #f7f9fc;
}

.profile-avatar {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 49px;
    height: 49px;
    overflow: hidden;
    border-radius: 14px;
    background: #e8efff;
    color: #3b5998;
    font-size: 20px;
}

.profile-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.profile-box strong {
    display: block;
    margin-bottom: 5px;
    color: #344257;
    font-size: 13px;
}

.profile-box span {
    color: #929eae;
    font-size: 11px;
}

.info-list {
    display: flex;
    flex-direction: column;
    gap: 18px;
}

.info-row {
    display: flex;
    flex-direction: column;
    gap: 7px;
}

.info-label {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #929eae;
    font-size: 11px;
}

.info-label i {
    width: 15px;
    color: #3b5998;
}

.info-row strong {
    color: #344257;
    font-size: 12px;
    overflow-wrap: anywhere;
}

.email-value {
    font-size: 11px !important;
}

.system-box {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    margin-top: 24px;
    padding: 14px;
    border: 1px solid #dff0e5;
    border-radius: 11px;
    background: #f0faf3;
}

.system-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 29px;
    height: 29px;
    border-radius: 9px;
    background: #d8f1df;
    color: #2e7d32;
    font-size: 12px;
}

.system-box strong {
    display: block;
    margin: 2px 0 5px;
    color: #2e7d32;
    font-size: 11px;
}

.system-box p {
    margin: 0;
    color: #789383;
    font-size: 10px;
    line-height: 1.6;
}

/* ==================== ÉTATS ET PIED DE PAGE ==================== */

.loading-card {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 18px;
    margin-bottom: 20px;
    border: 1px solid #e5ebf5;
    border-radius: 12px;
    background: white;
    color: #3b5998;
    font-size: 12px;
}

.warning-message {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 20px;
    padding: 13px 16px;
    border: 1px solid #f3dfb9;
    border-radius: 9px;
    background: #fff9ed;
    color: #9c6b1b;
    font-size: 11px;
}

.dashboard-footer {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 25px;
    padding-top: 17px;
    border-top: 1px solid #e8edf3;
    color: #9aa5b3;
    font-size: 10px;
}

.dashboard-footer span {
    display: flex;
    align-items: center;
    gap: 7px;
}

.dashboard-footer i {
    color: #3b5998;
}

/* ==================== RESPONSIVE ==================== */

@media (max-width: 1100px) {
    .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .main-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 750px) {
    .dashboard-page {
        padding: 17px;
    }

    .welcome-card {
        padding: 27px;
    }

    .welcome-illustration {
        width: 140px;
        margin-right: 0;
    }

    .illustration-circle {
        width: 95px;
        height: 95px;
        font-size: 38px;
    }

    .section-heading {
        align-items: flex-start;
        flex-direction: column;
    }
}

@media (max-width: 550px) {
    .welcome-card {
        min-height: auto;
        padding: 23px;
    }

    .welcome-illustration {
        display: none;
    }

    .welcome-top {
        gap: 12px;
    }

    .welcome-card h1 {
        font-size: 25px;
    }

    .stats-grid {
        grid-template-columns: 1fr;
        gap: 13px;
    }

    .stat-card {
        padding: 18px;
    }

    .panel {
        padding: 18px;
    }

    .activity-type {
        display: none;
    }

    .dashboard-footer {
        flex-direction: column;
    }
}
</style>
